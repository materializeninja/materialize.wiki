To initialize the script Materialize Form

1. Include ninja.js helper file
2. Include materialize.js file
3. New Materialize().Form()
4. Provide ID of form when newing
5. Make sure all elements you want Materialized have `tabindex` attribute on them. Without this they will be skipped over and not included in your new Materialize Form

```javascript
<script src="/Materialize/ninja.js"></script>
<script src="/Materialize/materialize.js"></script>

<script>
    const NinjaForm = new Materialize()
        .Form({
            form: 'NinjaForm',
        });
</script>

<div id="NinjaForm">
    <div class="material text">
        <label for="default-text-field"><span>Default Text Field</span></label>
        <input type="text" id="default-text-field" name="default-text-field" value="" tabindex="1">
    </div>
</div>
```

**Field References**
1.  [[Text Fields|Text Fields]]
2.  [[Select Fields|Select Fields]]