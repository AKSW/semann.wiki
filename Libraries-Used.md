The following libraries were used in the implementation organised by milestones.

# Rangy API
A cross-browser JavaScript range, selection and highlighting library that the project uses for the following tasks:
* highlighting annotations
* text fragment identification

![highlight](https://cloud.githubusercontent.com/assets/5968369/2595346/b023ee18-ba99-11e3-92a5-f726ec26a80f.png) 

### Milestone 1
Version: [1.3alpha.804](https://code.google.com/p/rangy/downloads/detail?name=rangy-1.3alpha.804.zip) <br/>
Project path: `/libs`

| Module | Description |
|--------|--------|
|rangy-core.js | The following modules are dependent on this.|
| [rangy-serializer.js](https://code.google.com/p/rangy/wiki/SerializerModule) | Serializes and deserializes text fragment ranges and selections. Serialised formats of text selections can then be uploaded to a triple store and retrieved for later display. |
| [rangy-cssclassapplier.js](https://code.google.com/p/rangy/wiki/CSSClassApplierModule) | This module adds and removes CSS classes on all text nodes within a Range or Selection. The project uses this for applying CSS span classes to annotations for highlighting purposes. |
