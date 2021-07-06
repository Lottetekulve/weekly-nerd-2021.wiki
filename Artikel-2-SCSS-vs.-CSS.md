# SCSS vs. CSS

## What is CSS
CSS is a coding language with the function of styling websites, apps and games. CSS stands for Cascading Style Sheets. CSS styles are stored in separate files using the .css file extension. Because of this separation from the markup, you can reuse them across multiple pages on a website or application. Web developers can update a style site-wide from just one file. CSS solved a big problem with designing web pages. Before CSS, designing web pages was limited and ensuring responsiveness also had it's limitations. The use of CSS has ensured more flexible web designs. 

### Pro's
- Usability: CSS is really easy to learn and use,
- Extendability: You can create as many .css's as you want, one for each webpage for example,
- Performance: Fast loading pages, small file size,
- Clarity: CSS allows you to get rid of a lot of extraneous html code,
- Eliminate javascript because you can often achieve the same affect with CSS, for example with navigation.

### Cons
- Confusing: Comes in different levels, CSS, CSS 1 up to CSS3,
- Differentiation-complications: With CSS, what works with one browser may not always work with another,
- Security: Because it is an open text-based system, CSS doesn’t have the built-in security that will protect it from being overridden.

## What is SCSS
SCSS stands for Sassy Cascading Style Sheets or Sassy CSS. It is a superset of the CSS language that adds additional functionality to CSS and gives web developers more flexibility and power when creating web designs. It uses the same syntax as CSS requiring brackets and semicolons to designate blocks and line endings. Another language with features similar to SCSS, called SASS, uses white space to designate blocks and line endings, similar to the Python programming language. Most browsers aren’t able to understand SCSS or SASS and must be compiled into CSS before you can use them in a browser. The extension used for an SCSS style sheet is .scss.
![](https://github.com/Lottetekulve/weekly-nerd-2021/blob/master/docs/img/Screenshot%202021-07-06%20at%2013.40.32.png)
 
### Pro's
- Maintainability: SCSS is a preprocessor which lets you use features that aren’t a part of the wider CSS standard yet, and provides better workflows for maintaining your stylesheets,
- Efficiency: SCSS can be separated by a semicolon and run on the same line,
- Efficiency/Maintainability: With SCSS preprocessor and nesting, you can reduce the amount of times you repeat yourself and ensure you’re writing clean, maintainable code for the future,
- Accessibility: CSCSS is fully compatible with the syntax of CSS, while still supporting the full power of Sass.

### Cons
- Efficiency: SCSS still compiles down to CSS, and deeper nesting results in more lines.

## SCSS vs. CSS
Personally, I think that CSS is easier for beginners, especially when you're making a simple website under 4 different pages. You can often use a lot of the css code from one html for another page, so you can just link the same css file. But if this is not the case, you can create multiple css files. For example one for each page. However, when you're website get's really complicated with multiple stylings for different pages and a lot of code, it's wise to use SCCS. The reason behind this is the fact that CSS will enlarge the chance of repetition, leading to high complexity and unclear code, due to the many lines. With SCCS you can nest your code, like with HTML. To illustrate: BODY in the HTML tag, MAIN and FOOTER in the BODY tag etc. This will make the code a lot more clear, making it easier to find specific code in your file and change it.
![](https://github.com/Lottetekulve/weekly-nerd-2021/blob/master/docs/img/Screenshot%202021-07-06%20at%2013.30.42.png).

### Sources: 
https://blog.udemy.com/scss-vs-css/
https://connectusfund.org/6-advantages-and-disadvantages-of-cascading-style-sheets
https://techprimelab.com/scss-or-css-which-is-better-find-out-here/