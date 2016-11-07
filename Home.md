# Destiny Manifest

## Commands
- `node getManifest.js` Download and unzips the current manifest.

### Manifest IDs and Hashes
itemHash appears to be an unsigned 32bit integer, but SQLite is interpreting the value as a signed int. If you're using a C-like language with casts, just make your itemHash an unsigned 32 bit int, cast it to a signed int, and then use that value as the id. If you're using a weakly-typed language like PHP, or if your language doesn't allow you to specify 32-bit ints, you can just convert it manually:
- `SELECT * FROM DestinyInventoryItemDefinition WHERE id + 4294967296 = <ItemHash> OR id = <itemHash>`

### SQLite
- `db.all()` Runs the SQL query with the specified parameters and calls the callback with the first result row afterwards. The function returns the Database object to allow for function chaining.

> Note that it first retrieves all result rows and stores them in memory. For queries that have potentially large result sets, use the `Database#each` function to retrieve all rows or `Database#prepare` followed by multiple `Statement#get` calls to retrieve a previously unknown amount of rows.

```
db.serialize(function () {
    db.all("select name from sqlite_master where type='table'", function (err, tables) {
        console.log(tables);
    });
});
```

- `db.each()` the callback is called once for every retrieved row.

```
db.serialize(function () {
    db.each("select name from sqlite_master where type='table'", function (err, table) {
        console.log(table);
    });
});
```

```
git update-index --assume-unchanged apiKey.js
git update-index --no-assume-unchanged apiKey.js
```

#### References
- [How to Read the Manifest (Reference)](https://www.bungie.net/en-US/Clan/Post/39966/105901734/0/0)
- [Global Variables in Node.js](http://www.hacksparrow.com/global-variables-in-node-js.html)
