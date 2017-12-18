InfiniteGrid 3.0.0 rewrote 2.0.0 to provide various layouts.
this new version of InfiniteGrid had following features:

1. provides various layouts  
 : [GridLayout](https://naver.github.io/egjs-infinitegrid/release/latest/doc/eg.InfiniteGrid.GridLayout.html), [JustifiedLayout](https://naver.github.io/egjs-infinitegrid/release/latest/doc/eg.InfiniteGrid.JustifiedLayout.html), [FrameLayout](https://naver.github.io/egjs-infinitegrid/release/latest/doc/eg.InfiniteGrid.FrameLayout.html), [SquareLayout](https://naver.github.io/egjs-infinitegrid/release/latest/doc/eg.InfiniteGrid.SquareLayout.html), [PackingLayout](https://naver.github.io/egjs-infinitegrid/release/latest/doc/eg.InfiniteGrid.PackingLayout.html), ...
2. provides horizontal and vertical directions.
   - provides `horizontal` option.
3. improves usability.
   - No more requests. It is caching previous added items.
   - No more `count` option is required. It is automatically adjusted internally according to the size of the screen.

### New Feature
#### [Options](https://naver.github.io/egjs-infinitegrid/release/latest/doc/eg.InfiniteGrid.html)
- useRecycle
- horizontal

#### Method
- [setLayout](https://naver.github.io/egjs-infinitegrid/release/latest/doc/eg.InfiniteGrid.html#setLayout): After creating the instance of InfiniteGrid, `You should set the layout before using InfiniteGrid.`
- [getItems](https://naver.github.io/egjs-infinitegrid/release/latest/doc/eg.InfiniteGrid.html#getItems)
- [setLoadingBar](https://naver.github.io/egjs-infinitegrid/release/latest/doc/eg.InfiniteGrid.html#setLoadingBar)
- [getLoadingBar](https://naver.github.io/egjs-infinitegrid/release/latest/doc/eg.InfiniteGrid.html#getLoadingBar)
- [startLoading](https://naver.github.io/egjs-infinitegrid/release/latest/doc/eg.InfiniteGrid.html#startLoading)
- [endLoading](https://naver.github.io/egjs-infinitegrid/release/latest/doc/eg.InfiniteGrid.html#endLoading)

#### Event
- added [change](https://naver.github.io/egjs-infinitegrid/release/latest/doc/eg.InfiniteGrid.html#event:change) event
- added scrollPos, orgScrollPos, isScroll properties on [layoutComplete](https://naver.github.io/egjs-infinitegrid/release/latest/doc/eg.InfiniteGrid.html#event:layoutComplete) event.


### BREAKING CHANGES
#### 1. Removed
##### Options
- count

##### Method
- isRecycling
- getTopElement
- getBottomElement

##### Event property
- croppedCount and distance properties on layoutComplete event.
- scrollTop on append and prepend events.

#### 2. Changed
- The return value of the `getGroupKeys` method returns the group key of the card instead of returning the key value of all cards.
```js
// infiniteGrid 2.x
instance.getGroupKeys(); // [1, 1, 1, 1, 1, 2, 2, 2, 2, 3, 3, 3, 3]

// infiniteGrid 3.x
instance.getGroupKeys(); // [1, 2, 3]
instance.getGroupKeys(true); // [0, 1, 2, 3]
```
- The return value of the `append` method has changed from number to this.
- The return value of the `prepend` method has changed from number to this.
