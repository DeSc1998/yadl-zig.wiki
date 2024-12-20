
> NOTE: Work in progress

# Methodes

By default if a methode expects an iterator as a argument it will try to convert any non iterator construct into an iterator.

If that fails the program crashes.

## Filter

```
filter(it: iterator, predicate: fn(obj) -> bool) -> iterator
```

### Returns

An iterator for which all elements satisfy `predicate` in the order in which they are encountered in `it`.

## Map

```
map(it: iterator, mapper: fn(obj) -> obj) -> iterator
```

### Returns

An iterator with all elements mapped by `mapper` in the order of `it`.

## Load

```
load(file_path: string, file_format: string) -> Data
```

### Supported formats

#### Json

Returns a Dictionary with the same structure as the data that is read.

> TODO: returning of an iterator with key-value pairs 

#### CSV (Comma Seperated Values)

Returns an Array of Dictionaries or Arrays depending on if a header is present.

> TODO: it may not be clear if a given first entry of a data set is a header or not.
> For cases where the first entry can be interpreted both as a regular entry or as a
> header it would be helpful to specify which is the case.

> TODO: returning of an iterator with each row as an elemant

#### Comma

Like CSV but all entries are strings and are always seperated by comma.

#### Lines

Returns an Array of strings. Each element is a line of the original file content.
