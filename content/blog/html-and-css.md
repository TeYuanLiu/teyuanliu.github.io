+++
title = "HTML and CSS"
date = 2025-05-01
updated = 2026-12-15
+++

## HyperText Markup Language (HTML)

We use kebab-case for HTML file names because Linux is case-sensitive and URLs use hyphens as the delimiter.

Servers often look for a file named `index.html` as the default starting page for any folder.

We use kebab-case for HTML tag attribute values to be consistent with CSS property naming.

## Cascading Style Sheets (CSS)

CSS properties often use hyphens, but the input tag name attribute value is often written in snake_case because of compatibility with backend relational databases.

### Sass

[Sass](https://sass-lang.com/) is a CSS extension language that makes CSS property management easier.

#### Variable

A variable is meant to store a CSS property value that will be reused like color or font stack. A variable can be declared using the `$` symbol. When a Sass file is being processed, its variables are substituted with their values to output a normal CSS.

#### Nesting

Nesting CSS selectors lets us mimic the hierarchy of a HyperText Markup Language (HTML) Document Object Model (DOM) tree. Note that overly-nested rules often introduce over-qualified CSS and are hard to debug so be cautious when using nesting.

#### Mixin

A mixin defines the template of a set of CSS declarations. We can pass in values to a mixin to make it even more flexible.

#### Inheritance

Inheritance lets us share a fixed set of CSS properties, so it's less flexible compared with mixins. A class that holds the CSS properties is called the placeholder class. A CSS selector can include the placeholder class's CSS properties by inheriting/extending it. A placeholder class only prints when it is inherited/extended.

## References
