Follows TypeScript's type style.

## Lowercase type names：

* `boolean` for boolean values;
* `string` for string values;
* `string[]` or `Array<string>` for array values;
* `number` for number values;
* `any` for any value;
* `object` for plain objects;

## Function

```
(selectedRowKeys: string[], selectedRows: <T>[]) => any
```

## Array

```
string[]

// element has multiple types
Array<string|number>
```

## Using `|` for multiple types：

Markdown requires `\` to escape `|` in table.

```
boolean\|number
```

## If a prop accepts any kind of React node：

```
string|ReactNode
```

## If a prop only accepts string or a single React element:

```
string|ReactElement
```

## If a prop only accepts specific element：

```
Menu.Item

// for array
Menu.Item[]
```

## If a prop only accepts specific element with specific props:

```
ReactElement<InputProps>
```
