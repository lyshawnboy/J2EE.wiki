## Jquery是什么?
> Jquery是一个基于JavaScript封装的一个库，同属于JavaScript的服务器脚本语言，辅助JavaScript，可以更高效,简便的去使用。JavaScript能实现的Jquery不一定实现，但Jquery能实现的JavaScript一定能实现。

## Ajax是什么?
> Ajax由XmlHttpRequest，DOM，JavaScript组成的前后台请求与响应数据交互的中间容器。刷新局部页面而不会刷新整个页面的异步传输形式。

***
### 异步传输举例说明
> 我们写了两个函数，分别是function1(),function2()，同步传输是在执行function1()响应服务器以后，再会执行function2()函数;异步传输是在执行function1()函数相应服务器的过程中，可以执行function2()函数。

***

### Ajax的实现步骤是什么?
> 1.获取XmlhttpRequest对象，用来和服务器交换数据
  2.设置回调函数
  3.通过XmlhttpRequest对象的open()和send()方法发送资源请求服务器
  4.通过XmlhttpRequest对象的ResponseTest和ResponseXMl属性获取服务器的响应
  5.在回调函数中针对服务器不同响应的状态进行处理效验

***