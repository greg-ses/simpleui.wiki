# How to add a predefined macro
- Go to `simpleui-server/props-file-reader.ts`
- Find the method `loadUiPropsFile()`
- Scroll down to the `Add predefined macros` section
- Use this template to add another:

```javascript
        props['macro'][macroIndex] = {};
        props['macro'][macroIndex]['index'] = macroIndex.toString();
        props['macro'][macroIndex]['id'] = `macro-${macroIndex}`;
        props['macro'][macroIndex]['token'] = 'NEW_PREDEFINED_MACRO';  // What you call the macro in ui.properties
        props['macro'][macroIndex]['source'] = 'PREDEFINED';
        props['macro'][macroIndex]['replacement'] = 'VALUE';           // the value of the macro
        PropsFileReader.processMacroPart(props, macroIndex);
```