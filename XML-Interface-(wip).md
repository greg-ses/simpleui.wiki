# Data_Summary
- **Note:** _every_ tag has a `u_id` attribute
```xml
<Data_Summary>
  <Title>Tab Title (below app name)</Title>
  <timeStamp>1687968972802</timeStamp>
  <dyn name="Version">???</dyn>
  <Section>
    <CmdSet></CmdSet>
    <DataSets></DataSets>
  </Section>
  <status>???</status>
</Data_Summary>
```

### Section
- Represents a section
```xml
<Section
         name="Title of the section"
         menuPos="??? position of section (left,top etc)"
         url="URL to hyperlink the title of the section">
</Section>
```

### CmdSet
- Represents buttons in a section
- `<command>` represents the actual button
- `_input` represents a input field (optional)
- `idnum` not found in the codebase (depreciated)
- `deviceId` not found in codebase (depreciated)
- `dest` only found in commented out code (depreciated)
```xml
<CmdSet>
  <command
           cmd="Title of popup"
           desc="body of popup"
           disabled="true|false"
           label="label of button"
           name="HTML element name"
           idnum="???"
           dest="??? Position in section" 
           deviceId="???">
    <_input
            _type="data type for input (int, float, etc)"
            desc="tooltip of the text input"
            max="maximum allowed value"
            min="minimum allowed value"
            value="default value/html element value"/>
    
  </command>
</CmdSet>
```


### DataSets
- Represents data tables in section
```xml
<DataSets>
  <Name_Of_Table>
    <dyn
         class="css class"
         desc="tooltip value"
         name="HTML element name"
         units="Units for the value (EX: kW)">
      value of row
    </dyn>
  </Name_Of_Table>
</DataSets>
```


# Overlay_Summary
- **Note:** _every_ tag has a `u_id` attribute
```xml
<Overlay_Summary>
   <Title>BMS</Title>
   <timeStamp></timeStamp>
   <group_one></group_one>
   <group_two></group_two>
   <status>???</status>
</Overlay_Summary>
```

### img
- represents an image
- `name` is the name of the asset to show, it also is used to build the image's HTML id
- The content of the tag is what is used to figure out what image to show. For example, `<img name='pipe' filetype='gif'>Closed</img>` will render the image `pipe.Closed.gif`
```xml
<img 
   class="css class of image" 
   desc="tooltip content" 
   fileType="filetype of image" 
   name="name of asset">see above</img>
```

### animation
- represents an animation
- `name` is used to create the HTML id and to create the asset filename
- `speed_rpm` is used to figure out how fast a image should spin
```xml
<animation 
   class="css class" 
   fileType="filetype of image" 
   name="" 
   speed_rpm="Speed of animation">running</animation>
```