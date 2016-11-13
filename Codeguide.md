<br>

## Table of Contents  
- [Responsive top navigation](#responsive-top-navigation)
- [Headers](#fixed-cover-image)
- [Image hover](#fixed-cover-image)

<br>

### Introduction
intro 

<br>

### BEM
**B**lock, **E**lement, **M**odifier

Is a smart way of naming your CSS classes to give them more transparency and meaning to other developers. They are far more strict and informative, which makes the BEM naming convention ideal for teams of developers on larger projects that might last a while.

The point of BEM is to tell other developers more about what a piece of markup is doing from its name alone

* block represents the higher level of an abstraction or component.
* block__element represents a descendent of .block that helps form .block as a whole.
* block--modifier represents a different state or version of .block.

<br>

**Examples**
```css
.site-search {} /* Block */
.site-search__field {} /* Element */
.site-search--full {} /* Modifier */
```

```css
.btn /* Block */
.btn--primary /* Modifier */
```

```css
.nav /* Block */
.nav__item /* Modifier */
```

<br>
The reason for double rather than single hyphens and underscores is so that your block itself can be hyphen delimited.

<br>

If you want to learn more about BEM there is a really useful article written by .[Harry Roberts](http://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/)


<br>

### Rem’s / em's
In Axis font-size are set with rem’s because the are scaleable and therefore it is easier to make a responsive website. There is 1 problem though and that is that it’s hard to tell how small or big a text will get if you will give it certain amount of rem’s. For example how big will a h1 get if you will give it a font size of 4rem?

Rem is a relative measurement and relies on the root element. If you would give the html tag 18px, than 1 rem = 18px.

There is way to make this easier, by giving the html 62.5%, 1rem will = 10px, 1.8rem = 18px.
This way you don’t have to calculate every time you want to set a font-size but get the benefits of a scaleable font-size.

```css
html { font-size: 62.5%; }
body { font-size: 1.4rem; } /* =14px */
h1   { font-size: 2.4rem; } /* =24px */
```

<br>

**But what are the benefits of using rem?**
The root has font-size of 62.5% and the font-sizes are all relative, what this means is if you want so the text for mobile to be a bit smaller you give the body a media querie which sets the font-size to 60%. This way you don’t have give every element a different font-size on mobile.

<br>

**So what’s the deal with em’s?**
Em’s are used for the margins and paddings of elements which have a font-size, these are headers, buttons , paragraphs and list-items. A em is not equal to the root element but to the font-size of an element.


```css
.btn{
     font-size: 2rem (20px);
}
```

<br>
In this case, 1em on this element, or on its child elements (assuming no other font-size definitions), would be equal to 20px. So if we added a line:
```css
.example {
 font-size: 20px;
 border-radius: .5em;
}
```

<br>
This border-radius value of .5em computes to 10px (i.e. 20*.5). Similarly:
```css
.example {
 font-size: 20px;
 border-radius: .5em;
 padding: 2em;
}
```

<br>
If you want to know more about rem’s and em’s watch this video from [DevTips](https://www.youtube.com/watch?v=UHf3aQz50jQ).

<br>

### Editor
* 2 tabs of indentation
* 80 character wide columns;


<br>

### Comments
```css
/*------------------------------------*\
  #A-SECTION
\*------------------------------------*/
```

"#" is to search easily on section
if styles are divided in multiple files use comment on top of every page
If file exist of multiple sections use 5 enters between them

<br>

The // comment is used for every component
```css
// component
```

<br>

### Returns
One (1) empty line between closely related rulesets.
Two (2) empty lines between loosely related rulesets.
Five (5) empty lines between entirely new sections.

<br>
<br>
<br>