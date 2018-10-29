
* **Recycler轻量级对象缓存机制**

>>>

---

**_先看使用方式_**：

&nbsp;

Recycler是个抽象类，针对待缓存的对象创建一个Recycler对象并实现其抽象方法newObject()，传入了一个Handle接口实例(缺省实现类是DefaultHandle)，并且在具体缓存的对象里要持有这个Handle实例，因为最终是要通过调用Handle.recycle(this)来进行回收的．
```java
private static final Recycler<Entry> RECYCLER = new Recycler<Entry>() {
            @SuppressWarnings("unchecked")
            @Override
            protected Entry newObject(Handle<Entry> handle) {
                return new Entry(handle);
            }
};
```

从缓存中获取一个对象：
```java
Entry entry = RECYCLER.get();
```

&nbsp;

当用完了，要回收：
```java
entry.回收方法();
```
回收方法的实现：
```java
static final class Entry<T> {
            final Handle<Entry<?>> recyclerHandle;
            PoolChunk<T> chunk;
            long handle = -1;

            Entry(Handle<Entry<?>> recyclerHandle) {
                this.recyclerHandle = recyclerHandle;
            }

            void 回收方法() {
                chunk = null;
                handle = -1;
                recyclerHandle.recycle(this);//这里就是通过构造对象时持有的Handle实例来回收，传入自己(this)作为参数．
            }
}
```

---


**_下面分析源码_**：

&nbsp;

<em>Recycler关联了4个核心类</em>：


* `DefaultHandle`:对象的包装类，在`Recycler`中缓存的对象都会包装成`DefaultHandle`类。
* `Stack`:存储本线程回收的对象。对象的获取和回收对应Stack的pop和push，即获取对象时从Stack中pop出1个`DefaultHandle`，回收对象时将对象包装成 `DefaultHandle`实例`push`到`Stack`中。Stack会与线程绑定(`Stack<T> stack = threadLocal.get();//threadLocal是FashThreadLocal实例，见doc目录中Netty类图的分析`)，即每个用到Recycler的线程都会拥有1个Stack，在该线程中获取对象都是在该线程的Stack中pop出一个可用对象。
* `WeakOrderQueue`:存储其它线程回收到本线程`stack`的对象，当某个线程从Stack中获取不到对象时会从`WeakOrderQueue`中获取对象。每个线程的Stack拥有1个`WeakOrderQueue`链表，链表每个节点对应1个其它线程的`WeakOrderQueue`，其它线程回收到该`Stack`的对象就存储在这个`WeakOrderQueue`里。
* `Link`: `WeakOrderQueue`中包含1个`Link`链表，回收对象存储在链表某个`Link`节点里，当`Link`节点存储的回收对象满了时会新建1个`Link`放在`Link`链表尾。

&nbsp;

上面的解释是不是还有点不明白？上图：

![netty-recycler-1](/uploads/7825f55e4c897e1f88b1d22a25a89cb6/netty-recycler-1.png)

`Stack`类中持有一个`WeakOrderQueue`类型的变量`head`，这个`head`和`WeakOrderQueue#next`这两个变量共同维护一个链表，并且链表中的每个节点对应的都是不同于`Stack`类所在的线程，也就是说，当`Stack`类所在的线程要回收一个对象时，直接将回收对象放入`Stack`类的`DefaultHandle[] elements`数组中，<em>但如果非`Stack`类所在的线程要利用`Stack`类所在的线程回收一个对象时</em>，会放入`WeakOrderQueue`中，并附加在`head`变量所持有的链表当中，上图的`Stack`下面的三个`WeakOrderQueue`节点所对应的线程都不同于`Stack`对象创建所在的线程，并且三个节点都是通过`Stack#head`和`WeakOrderQueue#next`两个变量维护在一个链表中．

&nbsp;

当创建一个`WeakOrderQueue`对象时，对象内部也持有一个`Link`对象链表，以`head`和`tail`指针来维护，而每个`Link`对象持有一个固定大小的`DefaultHandle[]`数组，待缓存的对象就放置在这个数组里，一旦数组满了，创建一个新的`Link`对象，并移动`tail`指针，以及在上一个`Link`对象和这个`Link`对象之间建立关系，简单点说就是维护一个链表(见上面的图)．

&nbsp;

<em>`DefaultHandle.recycle()`方法源码：</em>
```java
@Override
        public void recycle(Object object) {
            if (object != value) {
                throw new IllegalArgumentException("object does not belong to handle");
            }
            stack.push(this);
}
```

<em>`Stack.push()`方法源码：</em>
```java
void push(DefaultHandle<?> item) {
            Thread currentThread = Thread.currentThread();
            if (threadRef.get() == currentThread) {
                // 如果该stack就是本线程的stack，那么直接把DefaultHandle放到该stack的数组里
                pushNow(item);
            } else {
                // 如果该stack不是本线程的stack，那么把该DefaultHandle放到该stack的WeakOrderQueue中
                pushLater(item, currentThread);
            }
}
```

<em>`pushNow()`方法源码(当stack是当前线程对应的stack时，执行pushNow(item)方法，直接把对象放到该stack的DefaultHandle数组中)：</em>
```java
private void pushNow(DefaultHandle<?> item) {
            if ((item.recycleId | item.lastRecycledId) != 0) {
                throw new IllegalStateException("recycled already");
            }
            item.recycleId = item.lastRecycledId = OWN_THREAD_ID;

            int size = this.size;
            if (size >= maxCapacity || dropHandle(item)) {
                // Hit the maximum capacity or should drop - drop the possibly youngest object.
                return;
            }
            if (size == elements.length) {
                elements = Arrays.copyOf(elements, min(size << 1, maxCapacity));
            }

            elements[size] = item;
            this.size = size + 1;
}
```

&nbsp;

<em>`pushLater()`方法源码(当stack是其它线程的stack时，执行pushLater(item, currentThread)方法，将对象放到WeakOrderQueue中)：</em>
```java
private void pushLater(DefaultHandle<?> item, Thread thread) {
            /** 
             * 每个线程都持有一个stack->WeakOrderQueue映射Map<Stack,WeakOrderQueue>表，每个stack会映射到1个WeakOrderQueue，这个
             * WeakOrderQueue是该stack关联的其它线程WeakOrderQueue链表的head头结点WeakOrderQueue。当其它线程回收对象到该stack时会
             * 创建1个WeakOrderQueue中并加到stack的WeakOrderQueue链表中。 
             */
            Map<Stack<?>, WeakOrderQueue> delayedRecycled = DELAYED_RECYCLED.get();
            WeakOrderQueue queue = delayedRecycled.get(this);
            if (queue == null) {
                //如果delayedRecycled满了(这里可以通过maxDelayedQueues参数控制，这个参数值可以通过属性配置)，那么将1个伪造的WeakOrderQueue（DUMMY）放到delayedRecycled中，并丢弃该对象（DefaultHandle）
                if (delayedRecycled.size() >= maxDelayedQueues) {
                    // Add a dummy queue so we know we should drop the object
                    delayedRecycled.put(this, WeakOrderQueue.DUMMY);
                    return;
                }
                // 如果能从Stack.availableSharedCapacity(初始化传入，可以通过参数配置)中分配到合适的空间，创建一个WeakOrderQueue.
                if ((queue = WeakOrderQueue.allocate(this, thread)) == null) {
                    // drop object
                    return;
                }
                delayedRecycled.put(this, queue);
            } else if (queue == WeakOrderQueue.DUMMY) {
                // drop object
                return;
            }

            queue.add(item);//这里要分析一下
}
```
&nbsp;

<em>WeakOrderQueue.add()方法源码：</em>
```java
/**
 * 每个Link在创建的时候，其中的elements默认是LINK_CAPACITY(这个值可以通过属性配置)大小的DH(DefaultHandle)数组，往WOQ(WeakOrderQueue)里增加DH(DefaultHandle)时，实际上是把DH是保存在某个Link数组中．一个WOQ创建的时候，默认创建一个head Link和tail Link，并且head=tail，当往WOQ里添加DH时，从tail节点开始判断(初始时head=tail)tail节点中的DH数组写满了没有,如果没写满(如果Link本身的值不等于INK_CAPACITY),直接存在当前节点的DH数组中,并更新Link本身的值(Link本身是个集成AtomicInteger的原子类)为当前DH所在的索引值加1;如果写满了(如果Link本身的值等于INK_CAPACITY),则重新创建一个新的Link,把DH写到新创建的Link的数组中,并同时把tail指针指向新创建的Link对象,上一个节点的next指针指向新创建的Link节点,类似于这样建立一个链表.
另外需要注意的是Link本身是个集成AtomicInteger的原子类,本身的值保存的是每次往里增加DH时的索引加1.
 */
void add(DefaultHandle<?> handle) {
            handle.lastRecycledId = id;

            Link tail = this.tail;
            int writeIndex;
            if ((writeIndex = tail.get()) == LINK_CAPACITY) {
                if (!reserveSpace(availableSharedCapacity, LINK_CAPACITY)) {
                    // Drop it.
                    return;
                }
                // We allocate a Link so reserve the space
                this.tail = tail = tail.next = new Link();

                writeIndex = tail.get();
            }
            tail.elements[writeIndex] = handle;
            handle.stack = null;
            // we lazy set to ensure that setting stack to null appears before we unnull it in the owning thread;
            // this also means we guarantee visibility of an element in the queue if we see the index updated
            tail.lazySet(writeIndex + 1);
}
```


&nbsp;

<em>WeakOrderQueue的构造函数(WeakOrderQueue实现了多线程环境下回收对象的机制，当由其它线程回收对象到stack时会为该stack创建1个WeakOrderQueue，这些由其它线程创建的WeakOrderQueue会在该stack中按链表形式串联起来，每次创建1个WeakOrderQueue会把该WeakOrderQueue作为该stack的head WeakOrderQueue)：</em>
```java
//WeakOrderQueue.java
private WeakOrderQueue(Stack<?> stack, Thread thread) {
            head = tail = new Link();
            owner = new WeakReference<Thread>(thread);

            // Its important that we not store the Stack itself in the WeakOrderQueue as the Stack also is used in
            // the WeakHashMap as key. So just store the enclosed AtomicInteger which should allow to have the
            // Stack itself GCed.
            availableSharedCapacity = stack.availableSharedCapacity;
        }

        static WeakOrderQueue newQueue(Stack<?> stack, Thread thread) {
            WeakOrderQueue queue = new WeakOrderQueue(stack, thread);
            // Done outside of the constructor to ensure WeakOrderQueue.this does not escape the constructor and so
            // may be accessed while its still constructed.
            stack.setHead(queue);
            return queue;
        }
//Stack.java
// Marked as synchronized to ensure this is serialized.
        synchronized void setHead(WeakOrderQueue queue) {
            queue.setNext(head);
            head = queue;
        }
```

&nbsp;

<em>Recycler.get()方法源码：</em>
```java
public final T get() {
        if (maxCapacityPerThread == 0) {
            return newObject((Handle<T>) NOOP_HANDLE);
        }
        Stack<T> stack = threadLocal.get();
        DefaultHandle<T> handle = stack.pop();
        if (handle == null) {
            handle = stack.newHandle();
            handle.value = newObject(handle);
        }
        return (T) handle.value;
    }
```

&nbsp;

<em>Stack.pop()方法源码：</em>
```java
DefaultHandle<T> pop() {
//如果该stack的DefaultHandle数组中还有对象可用，那么从该DefaultHandle数组中取出1个可用对象返回，如果该DefaultHandle数组没有可用的对象了，那么执行scavenge()方法，将head WeakOrderQueue中的head Link中的DefaultHandle数组转移到stack的DefaultHandle数组.
            int size = this.size;
            if (size == 0) {
                if (!scavenge()) {//如果Stack本身没有DefaultHandle对象了，从WeakOrderQueue的Link中转移，从头节点开始．
                    return null;
                }
                size = this.size;//转移成功了，this.size会被更新的．
            }
            size --;
            DefaultHandle ret = elements[size];
            elements[size] = null;
            if (ret.lastRecycledId != ret.recycleId) {
                throw new IllegalStateException("recycled multiple times");
            }
            ret.recycleId = 0;
            ret.lastRecycledId = 0;
            this.size = size;
            return ret;
        }
boolean scavenge() {
            // continue an existing scavenge, if any
            if (scavengeSome()) {
                return true;
            }

            // reset our scavenge cursor
            prev = null;
            cursor = head;
            return false;
        }

        boolean scavengeSome() {
            WeakOrderQueue prev;
            //从头结点开始
            WeakOrderQueue cursor = this.cursor;
            if (cursor == null) {
                prev = null;
                cursor = head;
                if (cursor == null) {
                    return false;
                }
            } else {
                prev = this.prev;
            }

            boolean success = false;
            do {
                if (cursor.transfer(this)) {//将当前WeakOrderQueue的head Link的DefaultHandle数组转移到stack的DefaultHandle数组中，如果转移失败，继续下一次转移直到转移成功(链表中一个Link一个Link的来)．
                    success = true;
                    break;
                }
                WeakOrderQueue next = cursor.next;
                if (cursor.owner.get() == null) {
                    // If the thread associated with the queue is gone, unlink it, after
                    // performing a volatile read to confirm there is no data left to collect.
                    // We never unlink the first queue, as we don't want to synchronize on updating the head.
                    if (cursor.hasFinalData()) {
                        for (;;) {
                            if (cursor.transfer(this)) {
                                success = true;
                            } else {
                                break;
                            }
                        }
                    }

                    if (prev != null) {
                        prev.setNext(next);
                    }
                } else {
                    prev = cursor;
                }

                cursor = next;

            } while (cursor != null && !success);

            this.prev = prev;
            this.cursor = cursor;
            return success;
        }
```

&nbsp;

<em>WeakOrderQueue.transfer()方法如下，将WeakOrderQueue的head Link中的DefaultHandle数组迁移到stack中：</em>
```java
//这个方法每次转移的是WOQ的一个Link节点,被外层方法scavengeSome()调用,在scavengeSome()方法中遍历每个节点.
boolean transfer(Stack<?> dst) {
            Link head = this.head;
            if (head == null) {
                return false;
            }

            //如果head Link的readIndex到达了Link的容量LINK_CAPACITY，说明该Link已经被scavengge完了。这时需要把下一个Link作为新的head Link。
            if (head.readIndex == LINK_CAPACITY) {//Link中的readIndex是上次转移后在链表中某个Link的截止位置.
                if (head.next == null) {
                    return false;
                }
                this.head = head = head.next;
            }

            final int srcStart = head.readIndex;
            int srcEnd = head.get();//这个其实就是每个Link中保存DH的最大索引,如果满了,就是LINK_CAPACITY.
            final int srcSize = srcEnd - srcStart;
            if (srcSize == 0) {
                return false;
            }

            final int dstSize = dst.size;//每次转移的时候,要以Stack中已经有的DH的索引为基准.
            final int expectedCapacity = dstSize + srcSize;//Stack中已经有的DH索引+(Link节点的本身值[DH的最大索引]-Link节点的起始索引)

            if (expectedCapacity > dst.elements.length) {//如果超过了Stack中DH数组的大小,扩容.
                final int actualCapacity = dst.increaseCapacity(expectedCapacity);//扩容的上限可以通过WOQ#availableSharedCapacity这个参数来控制,这个参数可以通过属性配置,扩容是减去availableSharedCapacity.
                srcEnd = min(srcStart + actualCapacity - dstSize, srcEnd);//保证srcEnd不能超过LINK_CAPACITY,要么一次转移一个Link的所有DH,要么一次转移小于一个Link数量的DH.
            }

            if (srcStart != srcEnd) {
                final DefaultHandle[] srcElems = head.elements;
                final DefaultHandle[] dstElems = dst.elements;
                int newDstSize = dstSize;
                for (int i = srcStart; i < srcEnd; i++) {//真正从WOQ链到Stack的转移
                    DefaultHandle element = srcElems[i];
                    if (element.recycleId == 0) {
                        element.recycleId = element.lastRecycledId;
                    } else if (element.recycleId != element.lastRecycledId) {
                        throw new IllegalStateException("recycled already");
                    }
                    srcElems[i] = null;

                    if (dst.dropHandle(element)) {//通过算法判断是否drop掉一些节点
                        // Drop the object.
                        continue;
                    }
                    element.stack = dst;//关联每个DH中的stack为当前stack
                    dstElems[newDstSize ++] = element;//转移到Stack中
                }

                if (srcEnd == LINK_CAPACITY && head.next != null) {//因为如果一个Link完成的话,srcEnd是等于LINK_CAPACITY,这个时候可以回收WOQ#availableSharedCapacity,回收是增加availableSharedCapacity
                    // Add capacity back as the Link is GCed.
                    reclaimSpace(LINK_CAPACITY);

                    this.head = head.next;
                }

                head.readIndex = srcEnd;//Link中的readIndex保存这次转移后在链表中某个Link的截止位置，以备下次转移使用．
                if (dst.size == newDstSize) {//如果元素一直被drop,那么可能这两个值就会相等,返回false,表明转移不成功.
                    return false;
                }
                dst.size = newDstSize;//转移完成要更新stack的size.
                return true;
            } else {//如果两个相等,说明上一次转移后的Link的起始索引=最大索引-1,说明上次转移已经使stack满了.
                // The destination stack is full already.
                return false;//注释说的比较清楚,stack已经满了.
            }
        }
```

>>>



---