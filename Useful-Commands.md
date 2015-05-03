```shell
npm run-script build ## build css & js files
```

which means concat **your custom css and js file**, so in the `index.html`, you only have to add `app.js` and `app.css`.  

```shell
npm run-script watch ## watch your custom css & js files' changes, and build on the fly

```


I use [gulp](http://gulpjs.com/) tool to build, for the details please see my [gulpfile.js](https://github.com/BenBBear/me310_Table/blob/version2-master/gulpfile.js)


> only watch your custom files, not library. For library, you have to include them in the html manually.
