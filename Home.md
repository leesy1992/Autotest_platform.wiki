                                          **UI自动化页面性能分析与实践**
1.背景

基于我们的POM平台的UI测试已经基本完成，平台构建主要是对页面进行常规操作，对于页面的加载性能的获取还很缺失，所以为了之后对页面进行分析和优化，我们需要在进行页面操作的同时，获取到页面的加载情况



2.方案1（Web Performance API）

Web Performance API允许网页访问某些函数来测量网页和Web应用程序的性能



2.1 performance.timing

是一个PerformanceTiming 对象,包含延迟相关的性能信息。PerformanceTiming 接口是为保持向后兼容性而保留的传统接口，并且提供了在加载和使用当前页面期间发生的各种事件的性能计时信息。

可以通过只读属性window.performance.timing 获得实现该接口的一个对象



2.2 PerformanceTiming 获取属性解析



navigationStart：当前浏览器窗口的前一个网页关闭，发生unload事件时的Unix毫秒时间戳。如果没有前一个网页，则等于fetchStart属性。

unloadEventStart：如果前一个网页与当前网页属于同一个域名，则返回前一个网页的unload事件发生时的Unix毫秒时间戳。如果没有前一个网页，或者之前的网页跳转不是在同一个域名内，则返回值为0。

unloadEventEnd：如果前一个网页与当前网页属于同一个域名，则返回前一个网页unload事件的回调函数结束时的Unix毫秒时间戳。如果没有前一个网页，或者之前的网页跳转不是在同一个域名内，则返回值为0。

redirectStart：返回第一个HTTP跳转开始时的Unix毫秒时间戳。如果没有跳转，或者不是同一个域名内部的跳转，则返回值为0。

redirectEnd：返回最后一个HTTP跳转结束时（即跳转回应的最后一个字节接受完成时）的Unix毫秒时间戳。如果没有跳转，或者不是同一个域名内部的跳转，则返回值为0。

fetchStart：返回浏览器准备使用HTTP请求读取文档时的Unix毫秒时间戳。该事件在网页查询本地缓存之前发生。

domainLookupStart：返回域名查询开始时的Unix毫秒时间戳。如果使用持久连接，或者信息是从本地缓存获取的，则返回值等同于fetchStart属性的值。

domainLookupEnd：返回域名查询结束时的Unix毫秒时间戳。如果使用持久连接，或者信息是从本地缓存获取的，则返回值等同于fetchStart属性的值。

connectStart：返回HTTP请求开始向服务器发送时的Unix毫秒时间戳。如果使用持久连接（persistent connection），则返回值等同于fetchStart属性的值。

connectEnd：返回浏览器与服务器之间的连接建立时的Unix毫秒时间戳。如果建立的是持久连接，则返回值等同于fetchStart属性的值。连接建立指的是所有握手和认证过程全部结束。

secureConnectionStart：返回浏览器与服务器开始安全链接的握手时的Unix毫秒时间戳。如果当前网页不要求安全连接，则返回0。

requestStart：返回浏览器向服务器发出HTTP请求时（或开始读取本地缓存时）的Unix毫秒时间戳。

responseStart：返回浏览器从服务器收到（或从本地缓存读取）第一个字节时的Unix毫秒时间戳。

responseEnd：返回浏览器从服务器收到（或从本地缓存读取）最后一个字节时（如果在此之前HTTP连接已经关闭，则返回关闭时）的Unix毫秒时间戳。

domLoading：返回当前网页DOM结构开始解析时（即Document.readyState属性变为“loading”、相应的readystatechange事件触发时）的Unix毫秒时间戳。

domInteractive：返回当前网页DOM结构结束解析、开始加载内嵌资源时（即Document.readyState属性变为“interactive”、相应的readystatechange事件触发时）的Unix毫秒时间戳。

domContentLoadedEventStart：返回当前网页DOMContentLoaded事件发生时（即DOM结构解析完毕、所有脚本开始运行时）的Unix毫秒时间戳。

domContentLoadedEventEnd：返回当前网页所有需要执行的脚本执行完成时的Unix毫秒时间戳。

domComplete：返回当前网页DOM结构生成时（即Document.readyState属性变为“complete”，以及相应的readystatechange事件发生时）的Unix毫秒时间戳。

loadEventStart：返回当前网页load事件的回调函数开始时的Unix毫秒时间戳。如果该事件还没有发生，返回0。

loadEventEnd：返回当前网页load事件的回调函数运行结束时的Unix毫秒时间戳。如果该事件还没有发生，返回0。通过while循环持续判断直到loadEventEnd>0则表示完全加载完毕了！网络不再有任何数据请求、dom也渲染完毕了！！！



2.3 通过PerformanceTiming解析出主要性能分析指标



DOMready时间 =domContentLoadedEventEnd   - navigationStart
onload页面加载时间=loadEventEnd - navigationStart
白屏时间=responseStart - navigationStart
TCP链接耗时 = connectEnd - connectStart
request请求耗时 = responseEnd - responseStart


3.方案2（获取页面固定元素来计算页面加载时间）

对于页面加载完成的定义可以说是，当页面的所有元素都加载完成后，我们就可以说这个页面已经加载完成了，基于这个定义，我们可以设计一个计时器，计算页面上一个操作开始到我们设定的元素出现为止，之间的耗时就是当前页面的加载时间

计时函数设计


#新建一个计时装饰器

import time

from Autotest_platform.PageObject.logger import Logger

log=Logger("计时").logger



def get_time(fn):

    """计时装饰器"""

    def swapper(*args,**kwargs):

        start_time=int(round(time.time() * 1000))

        res=fn(*args,**kwargs)

        stop_time=int(round(time.time() * 1000))

        during=stop_time-start_time

        log.info(str(during) +"ms")



        return res

    return swapper  



此装饰器的返回值设置为log形式；我们把这个装饰器放置在获取页面元素的函数前，获取到每次查找页面元素的时间，并以log形式显示出来。我们只需要分析获取到的log的耗时，找到对应的查找元素的耗时。

4.方案3（使用selenium的隐式等待来计算页面性能）

Selenium显示等待和隐式等待的区别



4.1selenium的显示等待

原理：显示等待，就是明确的要等到某个元素的出现或者是某个元素的可点击等条件，等不到，就一直等，除非在规定的时间之内都没找到，那么久跳出Exception

(简而言之，就是直到元素出现才去操作，如果超时则报异常)



4.2selenium的隐式等待

 原理：隐式等待，就是在创建driver时，为浏览器对象创建一个等待时间，这个方法是得不到某个元素就等待一段时间，直到拿到某个元素位置。

注意：在使用隐式等待的时候，实际上浏览器会在你自己设定的时间内部断的刷新页面去寻找我们需要的元素



4.3利用selenium的隐式等待来计算页面性能

  一旦设置，这个隐式等待会在WebDriver对象实例的整个生命周期起作用，它不针对某一个元素，是全局元素等待，即在定位元素时，需要等待页面全部元素加载完成，才会执行下一个语句。如果超出了设置时间的则抛出异常。

可以理解为，页面不完成加载，他就等待或者超时报异常。

正是隐式等待的这个特性，我们可以对查找元素函数设置隐式等待，并获取该函数执行时长，这个时长就约等于页面加载完毕的时间



5.三种方案的综合分析

     

方案

Web Performance API

获取页面固定元素来计算页面加载时间

使用selenium的隐式等待来计算页面性能

优点

PerformanceTiming的接口，能精确的获取到单个页面的性能数据

获取页面固定元素，我们就有了一个非常准确的参考目标，即找到该元素，页面就算加载完成，通过计时器获取到的时间就是页面加载完成的时间

selenium自带的等待方式，通过计时器可以较为准确的获取到页面加载完成的时间

缺点

我们的双框架的修改后，页面跳转不会有页面刷新，这样我们通过api获取的性能就不会有变化，只能获取到第一个页面的加载数据

页面加载完成的标志元素一般不固定，会存在一定的误差

UI自动化的页面操作的性能会比显示等待差

 

通过综合三种方案的分析与实践，最终决定使用第三种方案--使用selenium的隐式等待来计算页面性能

ps:  但是在获取的性能数据中，还是增加了Web Performance API的一部分数据进行对照分析





