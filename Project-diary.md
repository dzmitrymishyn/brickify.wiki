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

## 29.07.2023
Current work: [link](https://github.com/jsbrick/brick/tree/d489076138b5241938c0b626d88412934abc2a31)

So, I’ve updated the logic that I tried to describe in the previous notes. Right now I use single WeakMap for `BrickValues`. I can use the following map: `WeakMap<BrickValue, ReactElement<Omit<BrickValue, ‘brick’ | ‘id’>>>`. Also I can store any object value here.

I thought that I cannot pass child values in components. It was smth like strong reference to a key and I thought that it disable garbage collection for these objects. But [the documentation of WeakMap](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakMap#why_weakmap) says:

> allows garbage collection of any values if their key objects are not referenced from somewhere other than a WeakMap

It means that I can use references to `BrickValue` like a value inside a WeakMap. So, it can simplify my life. Right now I pass to the components all the data I have in `BrickValue` and I can get rid of the second cache for `string` keys.
It’s good to read the documentation sometimes ;)

And yeah, I’ve added BrickValue. In any case we need to add some ID.

**My next plan**: implement an inheritance logic for slots... And, of course, write tests.

## 30.07.2023
Current work: [link](https://github.com/brickifyio/editor/tree/498b784eff8d4fd3785da7daba9cb3b5f792e504)

It’s a really productive day. I implemented the logic with inheritance. You can see on the container component to understand it works or not. So, the logic is: 

> I can set `slots` to a brick and use some custom bricks for the children. But I can define only `slotName`. In that case I should use the parents bricks.

The implementation is in [the file](https://github.com/brickifyio/editor/blob/498b784eff8d4fd3785da7daba9cb3b5f792e504/src/shared/bricks/useBrickBuilder/useBrickBuilder.tsx)

## 04.08.2023
Current work: [link](https://github.com/brickifyio/editor/tree/0e94181cfdef4804450c6c71150fa3efd5ba77ad/src)

The tests were written. Not good ones. I need to upgrade them when I add context with id generator, logger, etc. Also I need to check caching. I need to make sure that everything works how it supposed to work.

Also the first pull request were merged: https://github.com/brickifyio/editor/pull/1. I’m happy that the first step taken!

The next steps should be: 

- check linter. I don’t really like how it works;
- add workflows for linter and tests;
- text formatting and paragraph/text component;

## 08.08.2023

The next stage of the project is `Paragraph`/`Text` component and surround logic. I want to implement my own format events from [execCommand](https://developer.mozilla.org/en-US/docs/Web/API/Document/execCommand). For now it’s deprecated. Also there is a [spec from W3C](https://w3c.github.io/editing/docs/execCommand/) that we can use in the implementation.

The goals is to create custom implementation for `execCommand` for react project (maybe not only for react). We need to wrap/unwrap html with new tags and it could be custom.

The following logic works for some cases but it’s bad for e.g. formatting to bold list items

```ts
const fragment = range.extractContents();
newElement.append(fragment);
range.insertNode(newElement);
```

## 01.11.2023

Well.... It's been a long time since my last entry. 
There have been almost no changes. I have prepared three major functions: `reshape`, which calls either `surround` or `expose` depending on the current state of the container. Their implementations you can see [here](https://github.com/brickifyio/editor/tree/123e28431ae5aa0cd5080a236a233a7eaff8e350/src/shared/browser/manipulations).

I tried to use several approaches for them and they’re not ideal solutions. 

For the `surround` logic I use “bubble-up” approach: I get the deepest node and surround all the levels up to my container.

For the `expose` logic, I do the opposite: I start with the container and expose all the nodes down to my `startContainer` and `endContainer`

All the functions return new `Range` object and we can use it to restore the range if we need.

Also I didn’t write tests for the these major functions. I need to add them in the future. I want to start working with next steps of the project.

## 03.11.2023

These 2 days was pretty good for the project. I implemented converter from html to react DOM. Also refactored `bricksToReact` method (`useBrickBuilder`). It works a bit worse but I think it’s fine for now.

Current results you can see on the attached screenshot: 

<img width="498" alt="image" src="https://github.com/brickifyio/editor/assets/14957019/8ee48f4f-dafb-437a-b83a-30908ac121c8">

As you can see each inline element is react element and we have full control. The `Paragraph` component receives html code like this: 

```html
1Lorem <strong><strong>i<em>ps</em>um</strong></strong> dolar sit <strong>amet</strong>
```

In the Elements tab you can see the following structure: 

<img width="220" alt="image" src="https://github.com/brickifyio/editor/assets/14957019/223c704a-315d-42a6-8f1c-332748623ca7">

Looks good, especially if we remember that everything on the screen is React :)

## 15.06.2024

Half of the year and no messages here... It was expected!
I spent little time on the project and I have no forgiveness...

So, I spent some time to create a monorepo from the project and split it to some packages. I hope it's a good idea. I killed linter since I don't really want to use airbnb codestyle without flat configuration in the monorepo.

I prepared pretty fine logic for the multiple updates! I can even remove a lot of paragraphs at once without any additional logic like everyone usually produce!

What's next? I want to work with selection and ranges. I need to restore the cursor on any update. I want to think about the best way of doing this but I think I have to calculate the cursor position starting probably from Editor... Maybe I'm wrong and I need to use only some specific bricks? I'm not sure about that

## 01.11.2024

Half of the year... Again!
I made a huge progress but there're several refactorings... So, today I'm going to make one more...

What the current status?

- The plugins system was introduced
- I split the system on the following modules
  - **Renderer**<br />It's a stupid module that can render a json, cache the results and allow to pass plugins
  - **Editor**<br />Here's a logic for mutations, changes, commands
  - **Components**<br />Addition to Editor. It allow you to inject into editor only needed for you components. It should potentially optimize bundle size.

But again I want to make refactoring to split the system on these modules. It's a pet project so it's legal to do such kind of stuff 
