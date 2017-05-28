# RequireJS

> 要暸解 `RequireJS` 建議可以先暸解 `CommonJS` & `AMD` 兩大有關 `JavaScript` 模組化的規範，RequireJS 實作了 `AMD` 的規範，使用`RequireJs` 可以方便我們進行模組化的開發，解決 `JavaScript`使用上套件的相依性管理，使用 `define`方法來定義一個模組，避免使用暴露大量的全域變數，使 `JavaScript` 的開發更為模組化。


## Configuration options

`requirejs` 提供 `require.config()`方法，可以對模組加載行為進行一些自定義的配置，詳細的配置內容可以看[官網](https://requirejs.org/docs/api.html#config)，這裡介紹幾個常用的配置

``` javascript
require.config({
    baseUrl: "/another/path",
    paths: {
        "jquery": "jquery.min",
　　　　　"underscore": "underscore.min",
　　　　　"backbone": "backbone.min"
    }
  });
```

> `baseUrl`是用來設定載入lib時的路徑，讓我們在配置時可以少打幾個字
`paths`這是用來配置載入js的別名，設定完之後使用`require`語法時只有打上別名就可以了就像下面範例

``` javascript
require(["jquery"], function( $ ) {
    //do something
});
```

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
> 第一個參數型別為`Array`，裡面放的是要引入的`js`檔案，可以是路徑或是在`config.js`設定的別名，第二個參數型別為`function`，是個`callback function`，當第一個參數的`js`載入完成後便會執行，`function`的參數依序為第一個`array`參數所載入js的順序，如果載入的`js`有實作`AMD`便可以透過參數使用該JS模組，如範例中的`cart`, `inventory`，該`callback function`回傳一個`object`，其它js在引用此模組時可以取得`object`定義的內容。

## Require

>經過`define`定義好模組後就可以透過`require`語法使用了，[官網](http://requirejs.org/docs/api.html)上有詳細介紹的`require`使用方式，相對於`define`比較簡單

``` javascript
require(['foo'], function(foo) {
    //do something
});
```

>`require`的第一個參數型別為`Array`，同`define`語法一樣是定義將要載入的`js`，第二個參數也和`define`語法一樣定義`callback function`，不同的是這個`callback function`不用回傳物件。








## Reference
[RequireJs 官網](http://requirejs.org/)


