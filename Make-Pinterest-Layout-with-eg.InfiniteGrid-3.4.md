# Make Pinterest Layout with eg.InfiniteGrid 3.4

**InfiniteGrid**는 레이아웃 유형에 따라 무한개의 카드를 정렬하는 모듈입니다. 이 모듈을 사용하면 크기가 다른 카드들을 다양한 레이아웃으로 배치할 수 있습니다. 어떠한 경우에도 모듈이 처리하는 DOM의 수를 유지함으로써 성능을 보장할 수 있습니다.

**InfiniteGrid** is A module used to arrange card elements including content infinitely according to layout type. With this module, you can implement various layouts composed of different card elements whose sizes vary. It guarantees performance by maintaining the number of DOMs the module is handling under any circumstance.

* [More Description for InfiniteGrid](https://medium.com/@sculove/card-based-design-and-eg-infinitegrid-3-0-a84616496671)
---

## What's New
### Pinterest Layout(GridLayout with isConstantSize)
 [**GridLayout**](https://naver.github.io/egjs-infinitegrid/#GridLayout)은 벽돌를 쌓는 것처럼 너비가 같은 아이템들을 정렬하는 레이아웃입니다. 대표적인 예로 Pinterest를 많이 떠오르게 됩니다.

[**isConstantSize**](https://naver.github.io/egjs-infinitegrid/#isconstantsize-defaultfalse) option은 [**DOM Recycle**](https://naver.github.io/egjs-infinitegrid/#userecycle-defaulttrue)을 사용하면서도 화면의 크기 변화와 상관 없이 아이템의 크기는 고정되며 기존의 배치 순서를 유지할 수 있어 **GridLayout**와 같이 사용하면 성능이 강화된 Pinterest Layout을 만들 수 있습니다.

아 옵션은 GridLayout이 아닌 다른 레이아웃을 사용하는 경우라도 아이템 사이즈의 크기가 변하지 않는다면 사용하실 수 있습니다.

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
InfiniteGrid는 2가지 버전의 react 컴퍼넌트를 지원합니다.
* [**react-infinitegrid**](https://github.com/naver/egjs-infinitegrid/tree/master/packages/react-infinitegrid)는 InfiniteGrid를 그대로 react에서 쓸 수 있고 모든 옵션을 공유하는 컴퍼넌트입니다.
* [**react-layout**](https://github.com/naver/egjs-infinitegrid/tree/master/packages/react-layout)는 간단하게 InfiniteGrid의 5가지 레이아웃을 이용해 레이아웃만 표현하고 싶을 때 사용하는 컴퍼넌트입니다.


## What's Next
앞으로 나올 새로운 기능들은 향상된 편의성을 제공할 예정입니다.

다음 릴리즈를 위해 우리의 계획은:


* size와 position의 퍼센트화
* 리액트 컴퍼넌트 아이템같은 Template
* FrameLayout 향상



* Percentage with size or position
* Template like React Component Item
* Improve FrameLayout

and more.

우리 팀은 지속적으로 유지보수를 하고 있으며 앞으로 더 나은 모습으로 찾아뵙겠습니다.

## 이미지 레이아웃 라이브러리 관련 글
## Series of “Layout Libraries for Images”

* [Introducing eg.InfiniteGrid, a new library for implementing a card layout](https://github.com/naver/egjs-infinitegrid/wiki/Introducing-eg.InfiniteGrid,-a-new-library-for-implementing-a-card-layout)
* [Card-based design and eg.InfiniteGrid 3.0](https://medium.com/@sculove/card-based-design-and-eg-infinitegrid-3-0-a84616496671)