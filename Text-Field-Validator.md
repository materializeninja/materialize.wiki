Validators process and validate the value of a field. To apply a validator add the data-validator attribute to the material tag supplying the validation method you would like to apply.

```html
<material text data-validator="integer">
    <label for="text-field"><span>Integer Validator</span></label>
    <input type="text" id="text-field" value="" tabindex="30">
</material>
```

## Validator Options ##
* [[Integer|Text-Field-Validator-Integer]]