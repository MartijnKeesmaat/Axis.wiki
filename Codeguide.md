#--WORK IN PROGRESS--
<br>

## Table of Contents  
- [BEM](#ben)
- [Rem’s / em's](#rem’s / em's)
- [Comments](#comments)

<br>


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

