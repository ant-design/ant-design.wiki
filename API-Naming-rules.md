Basically, antd naming requires **FULL NAME** instead of Abbreviation.

## Props
* Initialize prop: `default` + `PropName`
* Force render: `forceRender`
  * Force render sub component: `force` + `Sub Component Name` + `Render`
* Sub render: `Sub Component Name`+ `Render`
* Data Source: `dataSource`
* Panel open: popup & dropdown `open`, additional popup `popupName` + `Open` like `tooltipOpen`
  * Do not use `visible` to make sure all the visible api align
* `children`:
  * Mainly display content. To avoid additional prop name.
  * Option list like `Select.Option` or `Tree.TreeNode`.
  * Customize wrapped component can consider use `component` prop if `children` may have other usage in future.
* Display related naming: `show` + `PropName`
* Functional: `PropName` + `able`
* Disable: `disabled`
  * sub component: `disabled` + `Sub Component Name`
* mainly icon: `icon`
  * Merge with function first: `functionName: { icon }`. e.g. `expandable: { icon: <Smile /> }`
  * Multiple icons: `FunctionName` + `Icon`
* Trigger: `trigger`
  * Sub function trigger: `Sub Function` + `Trigger`
  * Trigger on the time point: `xxx` + `On` + `EventName` (e.g. `destroyOnClose`)
* Component use other component config. Naming as component.(e.g. `<Table pagination={{...}} />`)
* ClassName: `className`
  * Additional classes should be merged into `classes` (e.g. `<Button classes={{ inner: 'custom-inner' }} />`)

## Event
* Trigger event: `on` + `EventName`
  * Trigger sub component event: `on` + `SubComponentName` + `EventName` (e.g.`onSearchChange`)
  * Trigger prop event: `on` + `PropName` + `EventName` (e.g.`onDragStart`)
* Before trigger event: `before` + `EventName`
* After trigger event: `after` + `EventName`

## Component Token
`variant (optional)` + `semantic part` + `semantic part variant (optional)` + `css property` + `size (optional)`

All component tokens should follow the structure above, and should not conflict with Global Token.
* `variant` means this token only works in certain variant, like `horizontal` `borderless`.  
* `semantic part` means the typical element of component, like `item` `header`, and use `component` by default.
* `semantic part status` means the variant of the semantic part before it, like `hover` `selected`.
* `css property` means the exact property where the token is used, like `fontSize` `width`.  

For example:
| v4 | v5 | Note |
| --- | --- | --- |
| `@button-font-weight` | `componentFontWeight` | use `component` as default semantic part |
| `@menu-item-color` | `itemColor` | Remove the component prefix | 
| `@select-item-selected-bg` | `itemSelectedBg` | `selected` is variant of item |
| `@select-single-item-height-lg` | `itemHeightLG` | `single` is variant of Select (by default), `LG` is size of Select |

Note: Usually we use abbreviation for some words, such as `bg` for `background`, `btn` for `button`. But if there's only one word in variables, we should use full word instead of abbreviation.
```
// good
itemBg

// bad
bg

// should be
background
```

## Current listing api & Chinese version
ref: [#16048](https://github.com/ant-design/ant-design/issues/16048)

## API standard in the document

### Examples

| Property      | Description                   | Type                           | Default |
| --------- | ---------------------- | ------------------------------ | ------ |
| htmlType | xxx        | string                               | `button `      |
| type          | xxx           | `horizontal ` \| `vertical `  | `horizontal` | 
| disabled  | xxx           | boolean                            | false  |
| minLength      | xxx                         | number                           | 0      |
|  style      | xxx                    | CSSProperties                  | -   |
| character | xxx | (props) => ReactNode | - |
| offset | xxx| \[number, number] | \[0, 0] |
| value     | xxx         | string \| number | `small`      | 

### Promise
- When string type, the **Default** use ` `` `.
- Can also list string optional values ​​in **Type**.
- When boolean type, the **Default** value is true or false.
- When number type, the **Default** value use numbers directly.
- When function type, use an arrow function expression in **Type**.
- No default value use - .
- Capitalize the first letter in **Description** apart from `someProp`.
- No period at the end of the **Description**.
- API order is arranged in alphabetical order, and can be put together under special circumstances (such as: xs sm md).

ref: [#25066](https://github.com/ant-design/ant-design/issues/25066)