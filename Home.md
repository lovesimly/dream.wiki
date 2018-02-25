# 1.引用类型### ## 
### ### 1. ###  强引用
###  StringBuffer sb = new StringBuffer("dream"); 所指向的对象任何时候不会被系统回收，jvm宁可跑出OOM异常。
2. 软引用
  SoftReference<Object> ;不会立马回收，jvm根据当前堆情况。
3. 弱引用
  WeakReference<Object>; 遇到Gc就回收，不管堆情况。
4. 虚引用
  PhantomReference<obj> ;垃圾回收后销毁对象，将这个虚引用加入引用队列。