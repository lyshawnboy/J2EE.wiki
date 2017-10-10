Welcome to the J2EE wiki!

## 第一种:速度
  * String < StringBuffer < StringBuilder

## 第二种:数值
  * String : 字符串常量
  * StringBuffer : 字符串变量
  * StringBuilder : 字符串变量
  > 简单地说 , String存储的是不可变更的字符串，如果我们要存储一般的数据，通常用String类进行存储。StringBuffer和StringBuilder是用来存储动态字符串，如果我们需要对字符串进行变更操作，考虑线程安全或执行速度问题，来选择适合的方法。

## 第三种:安全性
  * StringBuffer > StringBuilder 
  > 当我们字符串缓冲区被多线程使用时，虽然StringBuilder的执行速度要快，但Jvm不能保证其是否安全。相对的JVM可以保证StringBuffer的正确操作。大多数情况下我们使用的是单线程操作，所以论执行速度优先选择StringBuilder。
  