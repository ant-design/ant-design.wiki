# Document type name conversations

Follows TypeScript's type style.

## Lowercase basic types：

* `boolean`
* `string`
* `string[]`
* `number`

## Using `|` for multiple types：

Markdown requires `\` to escape `|` in table.

```
boolean\|number
```

## If a prop accepts any kind of react node：

```
string|ReactNode
```

## If a prop only accepts string or a single react element:

```
string|ReactElement
```

## If a `prop` only accepts specific element：

```
Menu.Item

# for array
Menu.Item[]
```

## If a prop only accepts specific element with specific props:

```
ReactElement<InputProps>
```
