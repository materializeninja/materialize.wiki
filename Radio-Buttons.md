To Materialize Radio Buttons the following format is required

```html
<material radio>
    <input type="radio" id="Radio-1" name="Radio-BTN" value="Value-1" tabindex="10">
    <label for="Radio-1">Radio-1</label>
</material>

<material radio>
    <input type="radio" id="Radio-2" name="Radio-BTN" value="Value-2" tabindex="20">
    <label for="Radio-2">Radio-2</label>
</material>
```

### Important ###
1. Wrap the element in a "material" element providing a "radio" attribute
2. Place the label tag after the input tag