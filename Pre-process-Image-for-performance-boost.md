이미지를 불러오기 전까지 이미지의 사이즈를 알 수 없다. 그러므로 이미지의 사이즈를 알기 전까지 아이템의 사이즈도 알 수 없기 때문에 layout할 수 없다.

image의 width와 height를 미리 지정해놓으면 이미지가 로드되기 전에 배치함으로써 사용자에게 더 빠른 화면을 보여줄 수 있다.

사용 방법은 매우 간단하다!!

```html
<img src="..." alt="img" data-width="100" data-height="200"/>
```

오직 **data-width**와 **data-height** 속성만 추가하면 된다.

[AutoSizer](https://github.com/naver/egjs-infinitegrid/blob/master/src/AutoSizer.js)가 이미지의 크기를 자동 조절해준다.