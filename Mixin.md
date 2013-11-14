**scss**
```
@mixin borderRound($radius: 5px){
  border-radius: $radius;
}
**調用**
.button{
  @include borderRound(10px);
}
```
**css**
```
.button{
  border-radius: 10px;
}
```