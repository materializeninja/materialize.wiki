The **Integer** Validator will only allow whole numbers to be typed in the field.

To apply the integer validator add the data-validator attribute to the material tag with the value of **integer**.

```html
<material text data-validator="integer">
    <label for="integers-only"><span>Integer Validator</span></label>
    <input type="text" id="integers-only" value="" tabindex="30">
</material>
```