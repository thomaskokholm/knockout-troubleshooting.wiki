You are most likely stating a `data-bind="click: doThis()"`

Which means that you are invoking the `doThis` function (because writing `functionName` means referring to the function, writing `functionName()` means calling it).

So use `data-bind="click: doThis"` and all is good.

If your need to pass params to your function i.e: `data-bind="click: doThis('some param')"` then wrap then you will need to use the knockout `.bind` like so: `data-bind="click: doThis.bind('some param')"`