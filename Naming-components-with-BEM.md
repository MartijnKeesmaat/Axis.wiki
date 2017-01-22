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

If you want to learn more about BEM there is a really useful article written by.
<br>
[Harry Roberts](http://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/)

