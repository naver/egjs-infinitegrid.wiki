The size of the image can not be known until the image is loaded. Therefore, you can not layout items because you can not know the size of the item until you know the size of the image.

If you set the image's width and height in advance, you can layout faster before the image loads.

### How to use

```html
<img src="..." alt="img" data-width="100" data-height="200"/>
```

* You only need to add ** data-width ** and ** data-height ** attributes.

[AutoSizer](https://github.com/naver/egjs-infinitegrid/blob/master/src/AutoSizer.js) automatically resizes the image until it is fully loaded.