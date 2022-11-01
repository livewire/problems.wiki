To understand this family of problems, you must first understand how PHP and JavaScript handle arrays:

In PHP, arrays can have numeric or string keys. In JS, arrays can only have numeric keys, and instead, you would use an object for string keys.

Let's take a look at what happens if we convert different PHP arrays to JSON and parse them into JavaScript:

### Numeric Ordered Array

<table>
<tr>
<th>PHP</th>
<th>JS</th>
</tr>
<tr><td>

```php
[
  0 => 'foo',
  1 => 'bar',
  2 => 'baz',
]
```
  
</td><td>

```js
[
  0: 'foo',
  1: 'bar',
  2: 'baz',
]
```

</td></tr></table>

### Numeric Ordered Array

<table>
<tr>
<th>PHP</th>
<th>JS</th>
</tr>
<tr><td>

```php
[
  0 => 'foo',
  1 => 'bar',
  2 => 'baz',
]
```
  
</td><td>

```js
[
  0: 'foo',
  1: 'bar',
  2: 'baz',
]
```

</td></tr></table>

