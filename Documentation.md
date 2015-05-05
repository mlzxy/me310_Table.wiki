### Global Context Object

*in the config.init.js*

```js
var Util = {};                  // utility
var Node = {};                  // Node Modules
var Class = {};                 // Classes
var Constant = {};              // Constant
var Settings = {};
var Functions = {
    Debug: {}
};

var Library = {
    Galleria: Galleria,
    QrCode: QRCode,
    Jquery: $
};


```


### Main Function

```js
main   //main function for the whole program
```

### User Configuration

In the `config.init.js`


```js
/**
 User Configuration
 */

Constant.PasteasyDirectory = '';  // the absolute file path of the pasteasy dir

```

