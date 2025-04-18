These are my drafts and thoughts directed into layout engine specification.

Layout engine is to arrange elements by some logic in an intuitive and handy way, i.e., it shouldn't be complex but still give users ways to express themselves. Layout structure is a tree where nodes are 2D objects with two "lengths": width and height, both can be either `Fixed`, `Shrink`, some parent length division `Div(N)` or special `InfiniteWindow(Length)` (this one is for a different talk) and point of their position.
If all nodes consisted of only fixed lengths and fixed positions, we didn't need a layout engine. However, it would be absurdly hard to use such a UI framework where each node needs to be moved by hand when any other node's size or position changed. I'll capture different position strategies later, and now concentrate on automatic positioning and responsive sizing. 
rsact layout tree is separated from elements, each widget instance holds its `Signal<Layout>` but laying out nodes is not handled by widgets. 

Btw, these aren't docs but my notes, so I'm going to do quick highlighting cases I'm interested in not depicting the whole picture.

## Block model

Named so to avoid conflicts with `Box` type in rust, but actually similar to CSS box model.

## Layout kinds

`Zero` - the size is zero, the position is undefined and should not affect layout of other elements.
`Edge` - childless layout node
`Content` - node specialized in content sizing: text, icons, ...
`Container` - single-child node with block model (padding, border) and content alignment
`Flex` - multi-children node inheriting `Container` properties while adding wrapping and gap between children.
`Scrollable` - layout supporting `InfiniteWindow` size, allowing content to be scrolled inside its viewport.

## Base Rules

Let's specify base rules for layouts and correct behavior of auto-sizing cases.

- Rule #1: Having `Zero` layout wherever in tree should not influence sizes and positions of other nodes.
- Rule #2: Fixed-size nodes always have higher sizing precedence when auto-sized nodes, latter must never overlap Fixed-size nodes
- Rule #3: Users should get what they set: sizes (including gaps, padding, spaces) must not shrink until user set it to shrink.

## Auto-sizing

### `Length`

It's easier not to think in 2D when we first can think in 1D. There're two non-fixed lengths: `Shrink` and `Div`.
__The term "fill" is used in some cases, but under the hood it means `Div(1)` and should be used for filling parent with single children.__
By the name you can get that `Shrink` fits the length to the smallest possible, while `Div` is a bit more complex. In parent where children with `Div` length present, the non-fixed amount of parent length is divided by the sum of all `Div`s then the result is meant to be `Div(1)`.
So, imagine 1D element with length 480px and 5 children of sizes: `Div(1)`, `Div(2)`, `Div(3)`, `Div(4)` and `Div(5)`. The sum of children divs is 15, 480 / 15 = 32, so 1 div is 32px, thus elements have absolute sizes of `32`, `64`, `96`, `128` and `160` pixels respectively.
But if our parent element would contain a child with fixed length of 240px, all our division children would spread in remaining 240px and have sizes `16`, `32`, `48`, `64`, `80`.
