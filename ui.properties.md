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


***

# How to add an undefined macro
- Undefined macros fetch values from other `*.properties` files. When the `ui.properties` file is read, any macro enclosed in `${}` will be replaced by the value fetched from the corresponding `*.properties` file.

### Template
```
@MACRO MACRO_NAME = (NAME_OF_PROPERTY FROM /path/to/*.properties)
```

### Example
```
@MACRO BMS_PORT = (BMSDataService.data.port FROM /opt/config/BMSServer.properties)
```
- This macro, defined as `BMS_PORT`, fetches the value of the `BMSDataService.data.port` property from `/opt/config/BMSServer.properties`
