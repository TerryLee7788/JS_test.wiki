`npm` 每當你安裝一次的時候他就會`cache` 你的`package` 了,

所以當你又重新跑了一次 `npm install [[package]] ` 的時候,

它其實並不會真正的去下載

`npm` 做這個機制的用意其實是避免你 **重複download** 很多次

[附上npm 官方網站 `cache` 的網址](https://docs.npmjs.com/misc/config#cache)