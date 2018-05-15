# What is isEqaulSize, isConstantSize?

||Normal|   isEqualSize | isConstantSize |
|:---:|:-------:|:-------:|:-------:|
||![normal](https://user-images.githubusercontent.com/3433062/40041387-b98fc9e8-5858-11e8-979a-736126d15310.gif)|![isEqualSize](https://user-images.githubusercontent.com/3433062/40041386-b96580f2-5858-11e8-98a5-7c0383a872dc.gif)|![isConstantSize](https://user-images.githubusercontent.com/3433062/40041385-b93d2094-5858-11e8-9d18-77f95704a214.gif)
|Performance boost| X | O | O
|Variable Size| O | O | X
|Block Error| Error | X | X

|Layouts|   isEqualSize | isConstantSize |
|---|-------|-------|
|GridLayout|  ? | ?|
|JustifiedLayout| ? | O |
|FrameLayout|  X | X |
|SquareLayout|  O | ? |
|PackingLayout|  ? | O |