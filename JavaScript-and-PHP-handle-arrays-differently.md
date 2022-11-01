To understand this family of problems, you must first understand how PHP and JavaScript handle arrays:

In PHP, arrays can have numeric or string keys. In JS, arrays can only have numeric keys, and instead, you would use an object for string keys.

Let's take a look at what happens if we convert different PHP arrays to JSON and parse them into JavaScript using a PHP script like:

```php
let jsArray = JSON.parse('<?php echo json_encode($phpArray); ?>');
```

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
  'foo',
  'bar',
  'baz',
]
```

</td></tr></table>

Standard numeric/ordered arrays come to JavaScript as numeric/ordered arrays. Good so far.

### Associative Array

<table>
<tr>
<th>PHP</th>
<th>JS</th>
</tr>
<tr><td>

```php
[
  'foo' => 'bob',
  'bar' => 'lob',
  'baz' => 'law',
]
```
  
</td><td>

```js
{
  'foo': 'bob',
  'bar': 'lob',
  'baz': 'law',
}
```

</td></tr></table>

Standard PHP associative arrays come to JavaScript as standard key-value objects. Still expected.

### Numeric Un-Ordered Array

<table>
<tr>
<th>PHP</th>
<th>JS</th>
</tr>
<tr><td>

```php
[
  0 => 'foo',
  2 => 'baz',
  1 => 'bar',
]
```
  
</td><td>

```js
{
  '0': 'foo',
  '1': 'bar',
  '2': 'baz',
}
```

</td></tr></table>

Notice that if the array comes to JavaScript out of order, it will re-order the numeric keys and create an object instead of an array.

### Mixed Numeric/Associative Array

<table>
<tr>
<th>PHP</th>
<th>JS</th>
</tr>
<tr><td>

```php
[
  'foo' => 'bob',
  3     => 'lob',
  '2'  => 'law',
]
```
  
</td><td>

```js
{
  '2': 'lob',
  '3': 'bar',
  'foo': 'baz',
}
```

</td></tr></table>

There are a few things going on here:
* JavaScript treats integer keys and numeric string keys the same. Both as numbers
* JavaScript re-orders numeric keys and places them before string keys

# Problems

Now that we understand how the PHP/JS machinery behaves, we can understand the problems it poses to Livewire.

## Problem A: Checksum integrity violations
Consider a Livewire component like:

```php
```
