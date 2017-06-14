I am trying to dispatch an action onSelect of a <Select /> component to populate another dropdown. I have used onSelect event-handler to achieve that instead of onFieldsChange, since I need to use a local variable that will not be available in the onFieldsChange callback scope.  

But the result is - after dispatch is called and component gets re-rendered, the dropdown element gets cleared of its selected value, and gets reset to its initialValue. I am not able to retain the selection. Below is the code snippet -

    `<FormItem {...formItemLayout} label={item.label}>`
    `{getFieldDecorator(item.id, {`
        `rules: [`
        `{ required: required, message: errorText },`
        `],`
        `initialValue: initVal,`
        `trigger: 'onSelect',`
    `})(`
        `<Select style={{ width: '100%' }} onSelect={self.handleChange.bind(self,item)}>`
            `{ options }`
        `</Select>`
    `)}`
    `</FormItem>`
.
.
.

Here is the handleChange callback onSelect -  

    `public handleChange(item, val) {`
        `console.log(item);`
        `console.log('Current Value: ' + val);`
        `let url = item.hasOwnProperty('urlOnSelect') ? item.urlOnSelect : null;`
        `if (!url) {`
            `return;`
        `}`

        `let params = item.hasOwnProperty('queryParams_S') ? item.queryParams_S : null;`
        `let value;`

        `if (params) {`
            `url = url + '?';`
            `params.map(function(param) {`
                `value = val;`
                `if (url.indexOf('?') !== (url.length - 1)) {`
                    `url = url + '&';`
                `}`
                `url = url + param.paramName + '=' + value;`
            `});`
        `}`
        `let fieldsToPopulateOnSelect = item.hasOwnProperty('fieldsToPopulateOnSelect') ? item.fieldsToPopulateOnSelect : null;`
        `this.props.dispatch(fetchUrlOnSelect(this.profileKey, url, fieldsToPopulateOnSelect));`
        `this.props.form.setFields({`
            `[item.id]: {`
            `value: val,`
            `},`
        `});`
    `}`


Note: I have even tried to use setFields property also just after dispatch! But still the dropdown component gets cleared on re-render!


Please help!!!! :|