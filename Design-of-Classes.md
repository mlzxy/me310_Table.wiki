## Class

- **GestureDetector**

```js
var gd = new GestureDetector(parent_element); 
gd.gestureName('query', cb);
```


- **Sketch**

```js
var skt = new Sketch([photo_gallery] ,[image_element], [opt]);
skt.discard(cb);
skt.saved(cb);
skt.commit();
```

- **Theme**

```js
var theme = new Theme([image_element]);
$scope.app.settings.theme = theme;
```


- **PhotoGallery**

```js
var photo_gallery = new PhotoGallery([place]);
```

## Global Singleton

```js
$scope.app = {
     devices, settings:{theme}, storage, services, name, version
}
```

