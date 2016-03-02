java中的volatile用来使变量的保证可见性和顺序性，但是无法保证原子性。
对于volatile的使用场景，主要是对变量的写操作不依赖于变量当前的值。
比如：

`private volatile boolean flag = false;

public void start(){
   while(!flag)
       doSomething();
}

public void stop(){
   flag = true;
}`
