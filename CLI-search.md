Search Europeana from the command-line, with pretty tables.

* Requires **[cli-table2](https://github.com/jamestalmage/cli-table2)**: `npm install cli-table2`

```js
var europeana = require ('europeana');
var Table = require('cli-table2');
var table = new Table({
  head: ['Type', 'Provider', 'Title']
});

europeana.apikey = 'key';

europeana.search (process.argv[2], function (err, data) {
  if (err) { return console.log (err); }
  try {
    data.items.forEach (function (itm) {
      table.push (
        [
          itm.type,
          itm.dataProvider[0],
          itm.title[0]
        ],
        [{
          colSpan: 3,
          content: itm.guid.split ('?', 2)[0]
        }]
      );
    });
    console.log (table.toString());
  }
  catch(e) {
    console.log ('no results');
  }
});
```

Then run like `nodejs script.js "arcadia"`