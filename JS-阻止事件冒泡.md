為了讓JS 的事件不進行 往下傳遞的行為, 所以要寫下阻止事件冒泡行為來避免它的事件繼續往下傳遞而造成問題
```
function stopBubble(e){
    if (e && e.stopPropagation){
        e.stopPropagation()
    }else{
        window.event.cancelBubble = true
    }
}
```

以上為, 兼容性的寫法.
舊版IE並不支援, 所以跑else 條件內的code.