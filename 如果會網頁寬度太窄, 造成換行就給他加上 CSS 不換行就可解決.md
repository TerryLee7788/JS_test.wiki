## My example:
### html code:
```
<div class="data-img">
  <img src="your-image.jpg" />
</div>
```

### css code
```
.data-img{
    width: 500px;
    height: 500px;
}
/* 重點在這裡 */
.data-img:before {
    content: '';
    display: inline-block;
    width: 0;
    height: 100%;
    vertical-align: middle;
}
.data-img img {
    vertical-align: middle;
}
```