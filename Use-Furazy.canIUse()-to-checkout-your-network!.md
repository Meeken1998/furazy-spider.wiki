## v0.1.9 Update instructions

Thanks for using Furazy to search pictures.

Some Chinese friends said they cant access to e621 since the GFW in mainland China was strengthened yesterday. 

Now update Furazy to v0.1.9,

```bash
$ npm update furazy
```

and use ```canIUse()``` to checkout the network.

```js
const Furry = require("furazy")
const canIUse = async () => {
  let checkResult = await Furry.canIUse([
    "e621",
    "e926",
    "myreadingmanga",
    "furaffinity",
  ])
  console.log(checkResult)
}
canIUse()
```

The result sample: 

```js
[
  { e621: 200 },
  { e926: 200 },
  { myreadingmanga: 500 },
  { furaffinity: 200 }
]
```

------

If you are in China, maybe you should _climb over the wall_ to view these furry site. 

Furazy love u!