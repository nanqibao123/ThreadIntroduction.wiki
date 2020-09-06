## Java的加锁方式
ReentrantLock(Doug li提出的)，synchronized（1.6以前直接使用重量级锁即是总线锁，1.6以后优化为三段锁）。

## synchronized锁状态
分为无锁（000）、偏向锁（101）、轻量级锁（100）、重量级锁（110），对象默认为预偏向锁模式（锁状态位为偏向锁101，但是高32为没有指向任何一个线程对象id）.

## 锁的升级过程
没有加synchronized时为无锁（或预偏向锁），加了synchronized之后先转为轻量级锁（由于jvm在加载内部工具类时涉及到安全集合类，所以先默认开启轻量级锁）；大概4到5秒后虚拟机确认锁对象只被一个线程调用，就会转为偏向锁；如果由多个线程同时使用一个锁对象，那么就会转为轻量级锁；如果线程竞争相当激烈，例如，如果一个线程睡眠等待时间超过另一个线程执行时间，这两个线程共用的锁对象就会升级为重量级锁。
synchronized锁一旦升级便不可逆，因为既然升级说明多线程竞争激烈，如果再降级会增加锁升级的过程，而升级为重量级锁需要调用内核态的系统命令，很消耗cpu性能。

Java创建类的实例对象内部由一个指向类对象的指针，类对象内部由一个指向类元语对象的指针。

调用对象的hashcode会导致对象升级为轻量级锁。

打印系统内存对象的二进制数据工具包
<dependency>
    <!-- 打印jdk内存数据 -->
    <groupId>org.openjdk.jol</groupId>
    <artifactId>jol-core</artifactId>
    <version>0.10</version>
</dependency>
 查看编译后的字节码文件内容工具：javap,通过setting-tools-extendTools配置（idea）,右击-extendsTools使用该工具查看源码