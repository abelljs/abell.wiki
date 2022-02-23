## Background

When I started Abell, the idea was to create a static-site-generator where you don't have to go through the documentation or learn new things. Something that you can figure out from your intuition.

For example, you don't have to know anything about the Abell to figure out what the following syntax is doing-
```vue
{{
  const a = 3;
  const b = 2;
}}

<body>{{ a + b }}</body>
```

This is of course an easy example. Lets see something complicated-
```vue
{{
  const fs = require('fs');
  const renderMarkdown = require('markdown-to-html-lib');
}}

<body>{{ renderMarkdown(fs.readFileSync('./content.md', 'utf-8')) }}</body>
```

This is again something that we can understand without knowing anything about abell.


## So where did things go wrong?

**New Features!!**

After the initial setup, I decided to add some features to abell. Features like components, scoped css, way to execute client-side JavaScript  felt necessary (and I guess they actually are!)

With every new feature, came a new syntax-

E.g. Components in Abell v0 -
```vue
// Importing component
{{
  const Navbar = require('./components/Navbar.abell');
}}
<body>
  <Navbar props={hello: 'hi'} />
</body>
```

```vue
// Component
<AbellComponent>
<template>
  <nav>hello</nav>
</template>

<style scoped>
nav { color: red }
</style>

<script>
scopedSelector('nav').innerHTML = 'hieee';
</script>
</AbellComponent>
```

This breaks the earlier philosophy of figuring out things intuitively. What is `scopedSelector`, what is `scoped` attribute in style, why `props={}` attribute in component, which all attribute does the `style` tag supports? 

It didn't end here. To make that `<script>` work properly, I have to handle bundling of that script, transforms of any custom syntax, minification, handling it in dev-server, and simply making it work with edge-cases has been a big deal in itself (Check [The issues with Abell Component](https://github.com/abelljs/abell/discussions/126) for details) 

New syntax brings new questions that need to be answered in the documentation. So more documentation and a larger learning curve! 

It also brings new code that needs to be maintained so you have to spend more time into open-source which isn't possible because... life??


