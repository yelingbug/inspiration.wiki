_在阅读理解AQS源码之后,想把自己理解源码的过程和思路写下来,但这个时候正好从网上看到一篇文章,描述的思路比较清晰,也契合我对源码理解的思路,所以就摘抄了一部分,主要目的是整理出笔记,供大家参考. (by Yelin.G)_

---

##### AQS是什么?

AbstractQueuedSynchronizer=AQS,JDK类库提供的一个基于FIFO,可以用于构建锁和其他同步装置的基础框架.

该同步器（以下简称同步器）利用了一个int来表示状态，期望它能够成为实现大部分同步需求的基础。使用的方法是继承，子类通过继承同步器并需要实现它的方法来管理其状态，管理的方式就是通过类似acquire和release的方式来操纵状态。然而多线程环境中对状态的操纵必须确保原子性，因此子类对于状态的把握，需要使用这个同步器提供的以下三个方法对状态进行操作：

```java
java.util.concurrent.locks.AbstractQueuedSynchronizer.getState()
java.util.concurrent.locks.AbstractQueuedSynchronizer.setState(int)
java.util.concurrent.locks.AbstractQueuedSynchronizer.compareAndSetState(int, int)
```

子类推荐被定义为自定义同步装置的内部类，同步器自身没有实现任何同步接口，它仅仅是定义了若干acquire之类的方法来供使用。该同步器即可以作为排他模式也可以作为共享模式，当它被定义为一个排他模式时，其他线程对其的获取就被阻止，而共享模式对于多个线程获取都可以成功。

##### 先从ReentrantLock这个类的实现来看一看

在深入分析AQS之前，我想先从AQS的功能上说明下AQS，站在使用者的角度，AQS的功能可以分为两类：独占功能和共享功能，它的所有子类中，要么实现并使用了它独占功能的API，要么使用了共享锁的功能，而不会同时使用两套API，即便是它最有名的子类ReentrantReadWriteLock，也是通过两个内部类：读锁和写锁，分别实现的两套API来实现的，为什么这么做，后面我们再分析，到目前为止，我们只需要明白AQS在功能上有独占控制和共享控制两种功能即可。

* 独占锁

> 在真正对解读AQS之前，我想先从使用了它独占控制功能的子类ReentrantLock说起，分析ReentrantLock的同时看一看AQS的实现，再推理出AQS独特的设计思路和实现方式。最后，在看其共享控制功能的实现。

> 对于ReentrantLock，使用过的同学应该都知道，通常是这么用它的：

> 
```java
reentrantLock.lock()
//do something
reentrantLock.unlock()
```

> ReentrantLock会保证 do something在同一时间只有一个线程在执行这段代码，或者说，同一时刻只有一个线程的lock方法会返回。其余线程会被挂起，直到获取锁。从这里可以看出，其实ReentrantLock实现的就是一个独占锁的功能：有且只有一个线程获取到锁，其余线程全部挂起，直到该拥有锁的线程释放锁，被挂起的线程被唤醒重新开始竞争锁。没错，ReentrantLock使用的就是AQS的独占API实现的。

> ------

> 那现在我们就从ReentrantLock的实现开始一起看看重入锁是怎么实现的。首先看lock方法：

> ![aqs-1](/uploads/024bdcdfa0a65c29efd52763dbf487a7/aqs-1.png)

> 如FutureTask（JDK1.6）一样，ReentrantLock内部有代理类完成具体操作，ReentrantLock只是封装了统一的一套API而已。值得注意的是，使用过ReentrantLock的同学应该知道，ReentrantLock又分为公平锁和非公平锁之分，所以，ReentrantLock内部只有有两个sync的实现：

> ![aqs-2](/uploads/a5323ce3974fb8cba6ef528800c442a0/aqs-2.png)

> 公平锁：每个线程抢占锁的顺序为先后调用lock方法的顺序依次获取锁，类似于排队吃饭。非公平锁：每个线程抢占锁的顺序不定，谁运气好，谁就获取到锁，和调用lock方法的先后顺序无关，类似于堵车时，加塞的那些XXXX。

> 到这里，通过ReentrantLock的功能和锁的所谓排不排队的方式，我们是否可以这么猜测ReentrantLock或者AQS的实现（现在不清楚谁去实现这些功能）：有那么一个被volatile修饰的标志位叫做key，用来表示有没有线程拿走了锁，或者说，锁还存不存在，还需要一个线程安全的队列，维护一堆被挂起的线程，以至于当锁被归还时，能通知到这些被挂起的线程，可以来竞争获取锁了。

> 至于公平锁和非公平锁，唯一的区别是在获取锁的时候是直接去获取锁，还是进入队列排队的问题了。为了验证我们的猜想，我们继续看一下ReentrantLock中公平锁的实现、

> ReentrantLock的lock方法会调用到公平锁（FairSync）的lock方法中，FairSync的lock方法时这样的：

> ![aqs-3](/uploads/f0634485fce7bd861155e00eaa628283/aqs-3.png)

> 调用到了AQS的acquire方法：

> ![aqs-4](/uploads/a9c6b4abca0b69aaece84db0c890cc54/aqs-4.png)

> 从方法名字上看，语义是，尝试获取一把，获取不到尝试将waiter放到队列中，这和我们猜测的好像很类似。先看下tryAcquire方法:

> ![aqs-5](/uploads/0f26bf956d2d6f270805636ea7914f2c/aqs-5.png)

> 留空了，是想留给子类去实现（既然要给子类实现，应该用抽象方法，但是Doug Lea没有这么做，原因是AQS有两种功能，面向两种使用场景，需要给子类定义的方法都是抽象方法了，会导致子类无论如何都需要实现另外一种场景的抽象方法，显然，这对子类来说是不友好的。）看下FairSync的tryAcquire方法：

> ![aqs-6](/uploads/e93272150073b2662916ad7c1a8a5415/aqs-6.png)

> getState方法是AQS的方法，因为在AQS里面有个叫statede的标志位 :

> ![aqs-7](/uploads/2b619af5e34611dc2293bd8f6f32afac/aqs-7.png)

> 事实上，这个state就是前面我们猜想的那个“key”！回到tryAcquire方法：

> 
```java
protected final boolean tryAcquire(int acquires) {
    final Thread current = Thread.currentThread();//获取当前线程
    int c = getState();  //获取父类AQS中的标志位
    if (c == 0) {
        if (!hasQueuedPredecessors() &amp;&amp; //如果队列中没有其他线程  说明没有线程正在占有锁！
            compareAndSetState(0, acquires)) { //修改一下状态位，注意：这里的acquires是在lock的时候传递来的，从上面的图中可以知道，这个值是写死的1
            setExclusiveOwnerThread(current);//如果通过CAS操作将状态为更新成功则代表当前线程获取锁，因此，将当前线程设置到AQS的一个变量中，说明这个线程拿走了锁。
            return true;
        }
    }
    else if (current == getExclusiveOwnerThread()) {//如果不为0 意味着，锁已经被拿走了，但是，因为ReentrantLock是重入锁，
                         //是可以重复lock,unlock的，只要成对出现行。一次。这里还要再判断一次 获取锁的线程是不是当前请求锁的线程。
        int nextc = c + acquires;//如果是的，累加在state字段上就可以了。
        if (nextc < 0)
            throw new Error("Maximum lock count exceeded");
        setState(nextc);
        return true;
    }
    return false;
}
```

> 到此，如果如果获取锁，tryAcquire返回true，反之，返回false。回到AQS的acquire方法.如果没有获取到锁，按照我们的描述，应该讲当前线程放到队列中区，只不过，在放之前，需要做些包装。

> 如果没有获取到锁，按照我们的描述，应该讲当前线程放到队列中区，只不过，在放之前，需要做些包装。先看addWaiter方法：

> ![aqs-9_](/uploads/a720bd06811169802371e0b04c86b2e3/aqs-9_.png)

> 用当前线程去构造一个Node对象，mode是一个表示Node类型的字段，仅仅表示这个节点是独占的，还是共享的，或者说，AQS的这个队列中，哪些节点是独占的，哪些是共享的。

> 这里lock调用的是AQS独占的API，当然，可以写死是独占状态的节点。

> 创建好节点后，将节点加入到队列尾部，此处，在队列不为空的时候，先尝试通过cas方式修改尾节点为最新的节点，如果修改失败，意味着有并发，这个时候才会进入enq中死循环，“自旋”方式修改。

> 将线程的节点接入到队里中后，当让还需要做一件事:将当前线程挂起！这个事，由acquireQueued来做。

> 在解释acquireQueued之前，我们需要先看下AQS中队列的内存结构，我们知道，队列由Node类型的节点组成，其中至少有两个变量，一个封装线程，一个封装节点类型。而实际上，它的内存结构是这样的（第一次节点插入时，第一个节点是一个空节点，代表有一个线程已经获取锁，事实上，队列的第一个节点就是代表持有锁的节点）：

> ![aqs-10](/uploads/157bcc04176e35847768b0c7baa79edb/aqs-10.png)

> 黄色节点为队列默认的头节点，每次有线程竞争失败，进入队列后其实都是插入到队列的尾节点（tail节点）后面。这个从enq方法可以看出来，上文中有提到enq方法为将节点插入队列的方法:

> ![aqs-11](/uploads/3e43beca5bd06685a0c8753cc3ca4cd0/aqs-11.png)

> 再回来看看
```java
final boolean acquireQueued(final Node node, int arg) {
    boolean failed = true;
    try {
        boolean interrupted = false;
        for (;;) {
        final Node p = node.predecessor();
        if (p == head && tryAcquire(arg)) {//如果当前的节点是head说明他是队列中第一个“有效的”节点，因此尝试获取，上文中有提到这个类是交给子类去扩展的。
            setHead(node);//成功后，将上图中的黄色节点移除，Node1变成头节点。
            p.next = null; // help GC
            failed = false;
            return interrupted;
        }
        if (shouldParkAfterFailedAcquire(p, node) && //否则，检查前一个节点的状态为，看当前获取锁失败的线程是否需要挂起。
            parkAndCheckInterrupt()) //如果需要，借助JUC包下的LockSopport类的静态方法Park挂起当前线程。直到被唤醒。
            interrupted = true;
        }
    } finally {
        if (failed) //如果有异常
        cancelAcquire(node);// 取消请求，对应到队列操作，就是将当前节点从队列中移除。
    }
}
```

> 这块代码有几点需要说明：

> 1.Node节点中，除了存储当前线程，节点类型，队列中前后元素的变量，还有一个叫waitStatus的变量，改变量用于描述节点的状态，为什么需要这个状态呢？
原因是：AQS的队列中，在有并发时，肯定会存取一定数量的节点，每个节点 代表了一个线程的状态，有的线程可能可能“等不及”获取锁了，需要放弃竞争，退出队列，有点线程在等待一些条件满足，满足后才恢复执行（这里的描述很像某个J.U.C包下的工具类，ReentrankLock的Condition，事实上，Condition同样也是AQS的子类）等等，总之，各个线程有各个线程的状态，但总需要一个变量买描述它，这个变量就叫waitStatus,它有四种状态：

> > ![aqs-12](/uploads/1bc5c2f7e3c7f8b25ab3a399445b6019/aqs-12.png)

> > 分别表示：1. 节点取消./ 2. 节点等待触发./ 3. 节点等待条件./4. 节点状态需要向后传播。

> > 只有当前节点的前一个节点为SIGNAL时，才能当前节点才能被挂起。

> 2.对线程的挂起及唤醒操作是通过使用UNSAFE类调用JNI方法实现的。当然，还提供了挂起指定时间后唤醒的API，在后面我们会讲到。

> 3.占锁的过程中如果发生例外，会取消占锁节点的尝试，这个就是cancelAcquire方法逻辑实现的地方，在finally块里，代码：
```java
private void cancelAcquire(Node node) {
        // Ignore if node doesn't exist
        if (node == null)
            return;
        node.thread = null;
        // Skip cancelled predecessors
        Node pred = node.prev;
        while (pred.waitStatus > 0)
            node.prev = pred = pred.prev;//除了取消节点本身之外，还会把当前节点之前处于取消状态的前驱节点也去除掉．
        // predNext is the apparent node to unsplice. CASes below will
        // fail if not, in which case, we lost race vs another cancel
        // or signal, so no further action is necessary.
        Node predNext = pred.next;//注释说的比较清楚了，ｐｒｅｄＮｅｘｔ很明显是从ｎｏｄｅ向前回溯的最后一个取消节点，这个保存下来的目的是在后面判断ｎｏｄｅ是否是尾节点的时候更新pred中的ｎｅｘｔ节点值.
        // Can use unconditional write instead of CAS here.
        // After this atomic step, other Nodes can skip past us.
        // Before, we are free of interference from other threads.
        node.waitStatus = Node.CANCELLED;
        // If we are the tail, remove ourselves.
        if (node == tail && compareAndSetTail(node, pred)) {
            compareAndSetNext(pred, predNext, null);//如果是尾节点，把ｐｒｅｄ的ｎｅｘｔ更新为空．
        } else {
            // If successor needs signal, try to set pred's next-link
            // so it will get one. Otherwise wake it up to propagate.
            int ws;
            if (pred != head &&
                ((ws = pred.waitStatus) == Node.SIGNAL ||
                 (ws <= 0 && compareAndSetWaitStatus(pred, ws, Node.SIGNAL))) &&
                pred.thread != null) {//如果不是尾节点，尝试把ｐｒｅｄ的ｗａｉｔＳｔａｔｕｓ更新为ＳＩＧＮＡＬ(或者如果已经为ＳＩＧＮＡＬ)，如果成功将ｐｒｅｄ的ｎｅｘｔ更新为ｎｏｄｅ的ｎｅｘｔ
                Node next = node.next;
                if (next != null && next.waitStatus <= 0)
                    compareAndSetNext(pred, predNext, next);
            } else {
                unparkSuccessor(node);
            }
            node.next = node; // help GC
        }
    }
```

> 到此为止，一个线程对于锁的一次竞争才告一段落，结果又两种，要么成功获取到锁（不用进入到AQS队列中，），要么，获取失败，被挂起，等待下次唤醒后继续循环尝试获取锁，值得注意的是，AQS的队列为FIFO队列，所以，每次及时被CPU假唤醒，且当前线程不是出在头节点的位置，也是会被挂起的。AQS通过这样的方式，实现了竞争的排队策略。

> 看完了获取锁，在看看释放锁，具体看代码之前，我们可以先继续猜下，释放操作需要做哪些事情：
> > 1. 因为获取锁的线程的节点，此时在AQS的头节点位置，所以，可能需要将头节点移除。
> > 2. 而应该是直接释放锁，然后找到AQS的头节点，通知它可以来竞争锁了。

> 是不是这样呢?我们继续来看下，同样我们用ReentrantLock的FairSync来说明：

> ![aqs-13](/uploads/c722e3b34b43f578cadac889ec74dff0/aqs-13.png)

> ![aqs-14](/uploads/53d354d0084fd842446beeb5c5527e4b/aqs-14.png)

> unlock方法调用了AQS的release方法，同样传入了参数1，和获取锁的相应对应，获取一个锁，标示为+1，释放一个锁，标志位-1

> 同样，release为空方法，子类自己实现逻辑：
```java
protected final boolean tryRelease(int releases) {
    int c = getState() - releases;
    if (Thread.currentThread() != getExclusiveOwnerThread()) //如果释放的线程和获取锁的线程不是同一个，抛出非法监视器状态异常。
        throw new IllegalMonitorStateException();
    boolean free = false;
    if (c == 0) {//因为是重入的关系，不是每次释放锁c都等于0，直到最后一次释放锁时，才通知AQS不需要再记录哪个线程正在获取锁。
        free = true;
        setExclusiveOwnerThread(null);
    }
    setState(c);
    return free;
}
```

> 释放锁，成功后，找到AQS的头节点，并唤醒它即可：

> ![aqs-15](/uploads/f2da1a0eaeec49fdbaf70f24fc26c2fd/aqs-15.png)

> 值得注意的是，寻找的顺序是从队列尾部开始往前去找的最前面的一个waitStatus小于0的节点。

> 到此，ReentrantLock的lock和unlock方法已经基本解析完毕了，唯独还剩下一个非公平锁NonfairSync没说，其实， 它和公平锁的唯一区别就是获取锁的方式不同，一个是按前后顺序一次获取锁，一个是抢占式的获取锁，那ReentrantLock是怎么实现的呢？再看两段代码：

> ![aqs-16](/uploads/e2632a0b00457c60e1e251114b362248/aqs-16.png)

> 非公平锁的lock方法的处理方式是: 在lock的时候先直接cas修改一次state变量（尝试获取锁），成功就返回，不成功再排队，从而达到不排队直接抢占的目的。

> ![aqs-17](/uploads/9061c4b45000cdeccb92478b45498955/aqs-17.png)

> 而对于公平锁：则是老老实实的开始就走AQS的流程排队获取锁。如果前面有人调用过其lock方法，则排在队列中前面，也就更有机会更早的获取锁，从而达到“公平”的目的。
