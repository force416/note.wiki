# RequireJS

> 要暸解 `RequireJS` 建議可以先暸解 `CommonJS` & `AMD` 兩大有關 `JavaScript` 模組化的規範，RequireJS 實作了 `AMD` 的規範，使用`RequireJs` 可以方便我們進行模組化的開發，解決 `JavaScript`使用上套件的相依性管理，使用 `define`方法來定義一個模組，避免使用暴露大量的全域變數，使 `JavaScript` 的開發更為模組化。


## Define

> `Define`使用上很多方式，[官網](http://requirejs.org/docs/api.html#define)上有詳細列出每種使用方式，這裡說明常用的使用方式

``` javascript
define(["./cart", "./inventory"], function(cart, inventory) {
        //return an object to define the "my/shirt" module.
        return {
            color: "blue",
            size: "large",
            addToCart: function() {
                inventory.decrement(this);
                cart.add(this);
            }
        }
    }
);
```











## Reference
[RequireJs 官網](http://requirejs.org/)


