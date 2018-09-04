**InfiniteGrid** is A module used to arrange card elements including content infinitely according to layout type. With this module, you can implement various layouts composed of different card elements whose sizes vary. It guarantees performance by maintaining the number of DOMs the module is handling under any circumstance.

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
[**transitionDuration**](https://naver.github.io/egjs-infinitegrid/#transitionduration-default0) option을 지정하면 화면의 크기 변경시 아이템의 위치와 크기 변화가 애니메이션 되어 컨텐츠에 생동감을 줄 수 있습니다.
<p align="center"><img src="https://user-images.githubusercontent.com/3433062/43044085-85d76a0e-8dda-11e8-80c2-0e42687ca3cb.gif"/></p>

```js
const ig = new eg.InfiniteGrid(".viewer", {
  transitionDuration: 0.2,
});
ig.setLayout(eg.InfiniteGrid.GridLayout);
ig.layout(true);
```

## Support React Component
InfiniteGrid는 2가지 버전의 React 컴퍼넌트를 지원합니다.
* [**react-infinitegrid**](https://github.com/naver/egjs-infinitegrid/tree/master/packages/react-infinitegrid)는 InfiniteGrid의 React 컴퍼넌트
* [**react-layout**](https://github.com/naver/egjs-infinitegrid/tree/master/packages/react-layout)은 InfiniteGrid의 5가지 레이아웃 기능만 제공하는 React용 레이아웃 전용 컴퍼넌트


## What's Next
항상된 편의성을 제공하기 위해 다음과 같은 작업들을 진행 중입니다.


* size와 position의 퍼센트 단위 지원
* 리액트 컴퍼넌트 아이템같은 Template 지원
* FrameLayout의 다양한 사이즈 지원



* Percentage with size or position
* Template like React Component Item
* Improve FrameLayout


더 멋진 모습으로 돌아올 다음 릴리즈를 기대 해주세요.

## 이미지 레이아웃 라이브러리 관련 글
## Series of “Layout Libraries for Images”

* [Introducing eg.InfiniteGrid, a new library for implementing a card layout](https://github.com/naver/egjs-infinitegrid/wiki/Introducing-eg.InfiniteGrid,-a-new-library-for-implementing-a-card-layout)
* [Card-based design and eg.InfiniteGrid 3.0](https://medium.com/@sculove/card-based-design-and-eg-infinitegrid-3-0-a84616496671)