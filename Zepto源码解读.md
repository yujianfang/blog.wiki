# Zepto源码解读
$全局定义,指向zepto实例,若调用 $('something'),则调用zepto.init()
``` javsscript
 // `$` will be the base `Zepto` object. When calling this 
  // function just call `$.zepto.init, which makes the implementation
  // details of selecting nodes and creating Zepto collections
  // patchable in plugins.
  //`$` 基于 'Zepto'实例,当调用 这个函数是则会调用 zepto.init
  $ = function(selector, context){
    return zepto.init(selector, context)
  }

```
zepto.init 函数与JQuery中的 $.fn.init 类似,接收参数为一个css选择器和一个可选的上下文
