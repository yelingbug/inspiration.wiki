* volumns配置的问题

>>>

通过stack deploy基于配置文件部署服务栈的时,volumns映射的类型是`bind mount`时,对其中的源路径,要保证每个swarm node中都存在,以一个例子说明:

```yaml
version: "3"
services:
  web:
    # replace username/repo:tag with your name and image details
    image: username/repo:tag
    deploy:
      replicas: 5
      restart_policy:
        condition: on-failure
      resources:
        limits:
          cpus: "0.1"
          memory: 50M
    ports:
      - "80:80"
    networks:
      - webnet
  visualizer:
    image: dockersamples/visualizer:stable
    ports:
      - "8080:8080"
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock"
    deploy:
      placement:
        constraints: [node.role == manager]
    networks:
      - webnet
  redis:
    image: redis
    ports:
      - "6379:6379"
    volumes:
      - "/home/docker/data:/data"#假设有myvm1和myvm2两个虚拟机,在type是bind时,在每个虚拟机上要保证/home/docker/data目录是存在的,否则会报错.如果type是volumns,不存在会自动创建,见下面的官方文档描述.
    deploy:
      placement:
        constraints: [node.role == manager]
    command: redis-server --appendonly yes
    networks:
      - webnet
networks:
  webnet:
```

[官网对使用bind mount的重要说明](https://docs.docker.com/engine/swarm/services/#bind-mounts):
> If you bind mount a host path into your service’s containers, _**the path must exist on every swarm node**_. The Docker swarm mode scheduler can schedule containers on any machine that meets resource availability requirements and satisfies all constraints and placement preferences you specify.

>>>