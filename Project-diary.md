## Introduction

Happy Friday! I’ve decided to start a project diary 😅 

It's simply a collection of thoughts that arise while I write code and contemplate a project.

## 14.07.2023

I have been written some modules and currently I’m working with the main builder of the bricks. The current version of the code you can see [here](https://github.com/jsbrick/brick/tree/081db5411b17d60d1dc03e9a77c63f1a01238204).

So, I am facing a problem. I have written a cache to detect which bricks were rendered before and weren’t updated.

```ts
type Cache {
  add(key: object | string, value: unknown): void;
  get(get: object | string): BrickValue;
}
```

So, I save `ReactElement`, `BrickValue` and a `Brick` into 2 stores: `Map` and `WeakMap`.
`WeakMap` I use when I have an unchanged value. If a reference is the same I can use the old component because nothing is changed. `Map` I use for cases when I don’t have the same object. I use the previous path to an element. An example of the path: `-0-children-1`. In such case I can use the stored element and clone it with new props.

So, as you can see I have 2 stores:

```ts
type Cache1 = WeakMap<BrickValue, { element: ReactElement }>;
type Cache2 = Map<string, { element: ReactElement; Component: Brick; value: BrickValue }>;
```

I need `WeakMap` to make sure I don’t store a lot of values and unused values are removed from the memory. But I cannot use the same logic for the second cache. And the second cache stores a strong link to a value. It means that the `WeakMap` will not clean itself when I don’t use the value (e.g. the reference is updated. In this case we don’t have strong links in the codebase to the old value and `WeakMap` should remove the pair).

I think I need to implement my own unreachable island algorithm.