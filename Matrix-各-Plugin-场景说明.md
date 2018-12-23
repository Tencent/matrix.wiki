# FileIO

主要包括以下几种场景：

* IO Leak

  打开的资源包括文件、Cursor 等忘记 close，引起泄露

* Main IO

  在主线程读写文件且耗时超过一定的阈值(目前阈值: 单次操作超过13ms 或者所有操作共耗时超过500ms)

* Small Buffer

  Buffer 过小会导致 read/write 次数增多，影响性能。当 Buffer 小于4KB 且操作次数大于20次且短时间连续操作时间总和大于13ms

* Duplicate Read

  重复读。同一线程同样的调用栈重复读次数超过5次且短时间连续操作时间总和大于13ms

## FPS

### FPS （掉帧数区间）

* Best 
[0,3)

* Normal
[3, 9)

* Middle
[9:24)

* High
 [24:42)

* Frozen
[42, ∞)

### Evil Method

* NORMAL

  主线程函数耗时超过1s

* ENTER

  进入 Activity 耗时超过8s

* ANR

  发生了 ANR(阈值 5s)

* FULL

  监测用的 buff 满了的场景(用于 sdk 自监测)

* STARTUP

  启动时进入 Acitvity 耗时超过8s

