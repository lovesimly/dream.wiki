#  1.引用类型
1.强引用
  StringBuffer sb = new StringBuffer("dream"); 所指向的对象任何时候不会被系统回收，jvm宁可跑出OOM异常。
2. 软引用
  SoftReference<Object> ;不会立马回收，jvm根据当前堆情况。
3. 弱引用
  WeakReference<Object>; 遇到Gc就回收，不管堆情况。
4. 虚引用
  PhantomReference<obj> ;垃圾回收后销毁对象，将这个虚引用加入引用队列。
# 集合
1. HashMap 数组+链表，扩展为原来1倍，默认16，加载因子0.75；
   ConcurrentHashMap 分片，默认16片，互斥锁，内部重入锁？，get不需要锁。
2. list:Arraylist 0.5倍， Vector 1倍
3. set:其中Hashset内部是HashMap