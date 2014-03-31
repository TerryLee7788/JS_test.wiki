### 模式1
- 寫在window onload 裡面
```
function initTerryTest(){
    var Terry = Terry || {};
    Terry.test = (function(){
        var input_tar = document.getElementById('txt1'),
            div1 = document.getElementById('div1'),
        showTxt = function(){
            var _this = this,
                val = _this.value;
            div1.innerText = val;
        },
        init = function(){
            input_tar.addEventListener('change', showTxt, false);
        }
        return {
            init: init
        };
    })();
    Terry.test.init();
}

window.addEventListener('load', initTerryTest, false);

```

### 模式2
- 要寫在body tag的結束標籤前面
```
var Terry = Terry || {};
Terry.test = (function(){
    var input_tar = document.getElementById('txt1'),
        div1 = document.getElementById('div1'),
    showTxt = function(){
        var _this = this,
            val = _this.value;
        div1.innerText = val;
    },
    init = function(){
        input_tar.addEventListener('change', showTxt, false);
    }
    return {
        init: init
    };
})();

window.addEventListener('load', Terry.test.init, false);

```