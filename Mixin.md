**scss**
```
/*圓角*/
@mixin borderRound($radius: 5px){
          border-radius: $radius;
     -moz-border-radius: $radius;
  -webkit-border-radius: $radius;
}
/*rgba背景色*/
@mixin rgba-bg-color($color, $opacity) {
    background: rgba($color, $opacity);
}

/*clearfix*/
@mixin clearfix{
  &:before, &:after{
    content:"";
    display:block;
  }
  &:after{
    clear:both;  /* For IE 6/7 */
  }
  &{
    zoom:1;
  }
}

/*調用*/
.button{
  @include borderRound(10px);
  @include rgba-bg-color(black, 0.5);
}
```
**css**
```
.button{
  border-radius: 10px;
  -moz-border-radius: 10px;
  -webkit-border-radius: 10px;
  background: rgba(0, 0, 0, 0.5);
}
```