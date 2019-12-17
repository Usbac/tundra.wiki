Tundra has a standard library with some useful global functions that can be used in the views.

These functions can be called without referring to any object, just like they were native.

## Functions

### Sum

This functions takes any numbers of parameters and will return the sum of all of them treated as numbers.

```js
sum(1, "2.5", 3);
```

That will return `6.5`.

### Subtract

This functions takes any numbers of parameters and will return the subtraction of all of them treated as numbers.

```js
subtract("2.5", "0.5", 1);
```

That will return `1`.

### String remove

Returns a string without the specified substring.

The first parameter is the original string, the second is the substring that will cut it.

```js
remove('Lorem ipsum dolor sit amet', 'dolor');
```

That will return `Lorem ipsum  sit amet`.

### String after

Returns everything after the specified subtring.

```js
strAfter('Lorem ipsum dolor sit amet', 'dolor');
```

That will return ` sit amet`.

### String before

Returns everything before the specified subtring.

```js
strBefore('Lorem ipsum dolor sit amet', 'dolor');
```

That will return `Lorem ipsum `.

### Escape html

Returns the giving string with the html tags escaped.

```js
escape('<h2>Hello world</h2>');
```

That will return `&lt;h2&gt;Hello world&lt;/h2&gt;`;

### Url

Returns the giving string as a local url. Useful for redirections and links.

```js
url('user/info');
```

If running in localhost through the port 8080 that will return `http://localhost:8080/user/info`.
