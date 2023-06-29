# Brick

The core concept of the library: brick is everything. Everything is brick.

All of the components of the system will be objects with bunch of functionality. For now I can see the following logic: 

A brick knows everything about itself and possible children. A brick knows about values that it can receive. Also brick can identify itself in custom HTML to allow us copy/paste logic and parse this HTML.
It can define allowed bricks that can be rendered inside or it can use parents' bricks.

Brick knows how to render itself. So, it means that it defines the Component.

## Examples of bricks

In my head it looks smth like this: we have Editor brick, the brick knows about Paragraph, List, Table, Columns, Grid, Image. They're bricks too!
Paragraph knows about child bricks: Strong (B), Em (I), Link, etc.

## Problems

### Inline render and composition

Let's start from the core brick: Paragraph/Text. The main problem is the content rendering. I think it will be bad idea to have the following structure:

```ts
const value = [
  { brick: 'strong', children: 'lorem' },
  ' ipsum dolar ',
  { brick: 'em', children: 'amet' },
];
```

It's hard to use/store and render on the client side. It's better to use something like html code:

```ts
const value = '<strong>lorem</strong> ipsum dolar <em>amet</em>';
```

In this case we have to prepare our own renderer of children if we want to use the Brick logic for inline items. Or maybe we can ignore it and use native browser logic for this.

### Formatting

So, for the text formatting we have 2 approaches: 

* Using document.execCommand
* Using custom formatted.

document.execCommand is deprecated and no longer recommended. I made a research and found nothing about such kind of stuff. I guess we need to implement smth by our own and make a good gift for the community.

### Recursive components

We have e.g. lists that contains inline items + block items. How it will look like in the html code:

```html
<ul>
  <li>
    Lorem ipsum
    <ul>
      <li>Dolar sit amet</li>
    </ul>
  </li>
</ul>
```