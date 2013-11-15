**scss**
```
**圓角**
@mixin borderRound($radius: 5px){
  border-radius: $radius;
}
**透明背景**
@mixin rgba-bg-color($color, $opacity) {
    background: rgba($color, $opacity);
}
**調用**
.button{
  @include borderRound(10px);
  @include rgba-bg-color(black, 0.5);
}
```
**css**
```
.button{
  border-radius: 10px;
  background: rgba(0, 0, 0, 0.5);
}
```