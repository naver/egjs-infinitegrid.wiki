[**InfiniteGrid**](https://naver.github.io/egjs-infinitegrid/) is A module used to arrange card elements including content infinitely according to layout type. With this module, you can implement various layouts composed of different card elements whose sizes vary. It guarantees performance by maintaining the number of DOMs the module is handling under any circumstance.

* [More Description for InfiniteGrid](https://medium.com/@sculove/card-based-design-and-eg-infinitegrid-3-0-a84616496671)
---

## What's New
### Pinterest Layout(GridLayout with isConstantSize)
 [**GridLayout**](https://naver.github.io/egjs-infinitegrid/#GridLayout) is a layout that aligns items that have the same width. A typical example is Pinterest's Card UI.

The newly added [**isConstantSize**](https://naver.github.io/egjs-infinitegrid/#isconstantsize-defaultfalse) option can maintain the size of the item, regardless of the screen size changes.

You can use [**DOM Recycle**](https://naver.github.io/egjs-infinitegrid/#userecycle-defaulttrue) to create a performance-enhanced Pinterest layout by specifying the **isConstantSize** option to **true** with **GridLayout**.


The **isConstantSize** option can be used if the size of the item does not change even if you use a layout other than GridLayout.

<p align="center"><img src="https://user-images.githubusercontent.com/3433062/44641902-75ef2c80-aa04-11e8-8ae8-fda780db25f3.png"/></p>

```js
const ig = new eg.InfiniteGrid(".viewer", {
  isConstantSize: true,
});
ig.setLayout(eg.InfiniteGrid.GridLayout);
ig.layout(true);
```

### Support Animation
The [**transitionDuration**](https://naver.github.io/egjs-infinitegrid/#transitionduration-default0) option animates the position and size of the item when you change the size of the screen.
<p align="center"><img src="https://user-images.githubusercontent.com/3433062/43044085-85d76a0e-8dda-11e8-80c2-0e42687ca3cb.gif"/></p>

```js
const ig = new eg.InfiniteGrid(".viewer", {
  transitionDuration: 0.2,
});
ig.setLayout(eg.InfiniteGrid.GridLayout);
ig.layout(true);
```

## Support React Component

InfiniteGrid supports two versions of React components.

* [**react-infinitegrid**](https://github.com/naver/egjs-infinitegrid/tree/master/packages/react-infinitegrid): React Component for InfiniteGrid
* [**react-layout**](https://github.com/naver/egjs-infinitegrid/tree/master/packages/react-layout): React Component that provides 5 layouts of InfiniteGrid


## What's Next
We are working on the following tasks in order to provide always-on convenience.

* Support percentage of size and position.
* Support Template, such as React Component Item.
* Support various size of FrameLayout

Please look forward to the next release to come back with a better look.

## Series of “Layout Libraries for Images”

* [Introducing eg.InfiniteGrid, a new library for implementing a card layout](https://github.com/naver/egjs-infinitegrid/wiki/Introducing-eg.InfiniteGrid,-a-new-library-for-implementing-a-card-layout)
* [Card-based design and eg.InfiniteGrid 3.0](https://medium.com/@sculove/card-based-design-and-eg-infinitegrid-3-0-a84616496671)