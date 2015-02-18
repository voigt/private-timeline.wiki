Accessing the dayone journal can be done by using the 'dayone' node module. 

``` JavaScript
var DayOne = require('dayone').DayOne;

var opts = {'directory':'/Users/smielke/Library/Group Containers/5U8NS4GX82.dayoneapp/Data/Documents/Journal.dayone/'};

var dayone = new DayOne(opts);

dayone.list(function(error, entries) {
    console.log(entries);
});
```