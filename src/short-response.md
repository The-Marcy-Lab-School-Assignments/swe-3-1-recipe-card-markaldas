# Short Response Questions

Answer the following questions in your own words. Each response should be 2-4 sentences.

## Question 1: HTML Structure

What is the difference between the `<head>` and `<body>` sections of an HTML document? What kind of content goes in each?

**Your Answer:**
The difference between a `<head>` and a `<body>` is that a head element holds all the information about the webpage, like the  meta data, and the page title, and a body element holds all the content of the webpage that people can see.

## Question 2: Semantic HTML

Why should we use semantic elements like `<header>`, `<main>`, and `<footer>` instead of using `<div>` tags for everything?

**Your Answer:**
We use semantic elements like `<header>`, `<main>`, and `<footer>` instead of using `<div>` tags for everything because they describe their intended use, and the `<div>` element is just used to create boundaries for the content, and is non-descriptive.


## Question 3: CSS Selectors

Given the following HTML:

```html
<ul>
  <li class="vegetable">Carrots</li>
  <li class="vegetable">Broccoli</li>
  <li class="fruit" id="favorite">Mango</li>
</ul>
```

Write THREE different CSS rules:
1. One that makes ALL list items have a `yellow` background
**Your Answer:**
```css
li {
  background-color: yellow;
}
```
2. One that makes only the vegetables have `green` text color
**Your Answer:**
```css
.vegetable {
  color: green;
}
```
3. One that makes only the Mango `bold`
**Your Answer:**
```css
#favorite {
font-style: bold;
} 
```




## Question 4: The Box Model

In your own words, explain the four parts of the CSS box model (content, padding, border, margin). What is the purpose of each part?

**Your Answer:**
The **Content** is what the user is going to see and might be the reason the user is there. It is the main thing. The **Padding** is what is in between the borders the the content.The **Border** is the border of the content and in between the padding and margin of the content. **Margin** is what is outside of the border around the content.


## Question 5: Box-Sizing

What problem does `box-sizing: border-box` solve? Why do we include it in a CSS reset at the top of our CSS files?

**Your Answer:**
`box-sizing: border-box` solves the problem of how elements are placed in the webpage, by making it more accurate on how the width and height behave.The width and height include the content, padding, and border, making layout calculations easier. We include it in a css reset at the top of our CSS files because we want all elements behave consistently across the page and browsers.

## Question 6: Display Property

What is the difference between `display: block`, `display: inline`, and `display: inline-block`? Give an example of when you might use `inline-block`.

**Your Answer:**
In `display: block` elements will stack on top of each other, regardless of their width. In `display: inline` the elements will sit next to each other and are not affected by the width or height properties. In `display: inline-block` elements will sit next to each other and are affected by width and height properties. A example of when you might use inline-block are on navigation links. You might want the navigation links to sit next to each other but also might want to edit their padding, or width etc.
