# Renderer

How will we render all the bricks? There should be a renderer that knows how to render each brick. I think a **hook** fits our case.

## Problems

### Caching

What we should keep in mind? First of all we **don't want to run a lot of different renders**. We need to cache old items and use them on re-render. 

### Possible values / Patterns

There are could be brick-based values that are objects with `brick` property:

```ts
const value = [
  // brick-base structure
  { brick: 'paragraph', children: 'dolar sit amet' },
];
```

Also we need to add default items in cases when we don't have brick-based objects. 

```ts
const value = [
  // default value
  'Lorem ipsum',
  // brick-base structure
  { brick: 'paragraph', children: 'dolar sit amet' },
];
```

It means that we need to define default items. It's better to **use patterns**. We have additional case:

```ts
const value = [
  'Lorem',
  ['ipsum', ['dolar', ['sit', 'amet']]],
];
```

This case should build the following html:

```html
<div>Lorem</div>
<ul>
  <li>ipsum</li>
  <li>
    dolar
    <ul>
      <li>sit</li>
      <li>amet</li>
    </ul>
  </li>
<ul>
```

As you can see it's just a paragraph and a list but the types are not brick-based. So, a brick should define somehow how the children can look like in value.

### Child bricks

All the bricks can render child bricks if they want but what defines them? I think it's better to add inheritance to that case. E.g. you define some bricks that you can use in `Editor`, and child brick (e.g. `Container`) will allow you to use all the bricks from `Editor`.

Also some of the bricks could override child bricks. In this case I think it's better to ignore parent's bricks.

But sometimes we want to extend some usage: e.g. multi-level `List`. We want to use `List` recursively inside `ListItem` brick. It means that `ListItem` should know somehow about this.

### Inline bricks

We have [Inline renderer and composition problem](https://github.com/jsbrick/brick/wiki/Brick#inline-render-and-composition). You can see here that inline  items will have string view. So, we can ignore this fact and pass the items as it e.g. to the `Paragraph` brick and define there an `InlineRenderer`.