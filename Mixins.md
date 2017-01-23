<br>
## Media querries

| Name | Description | How to use |
| ------------- |-------------| ------------|
| Mobile | below 468px | ```@include mq-mobile{content...}``` |
| Mobile up | above 468px | ```@include mq-mobile-up{content...}``` |
| Tablet | below 768px | ```@include mq-tablet{content...}``` |
| Tablet up | below 768px | ```@include mq-tablet-up{content...}``` |
| Desktop | below 1024px | ```@include mq-desktop{content...}``` |
| Desktop up | below 1024px | ```@include mq-desktop-up{content...}``` |

<br>

### Boostrap/Foundation breakpoints
| Name | Description | How to use |
| ------------- |-------------| ------------|
| Extra small | below 320px | ```@include mq-xs{content...}``` |
| Small | below 480px | ```@include mq-sm{content...}``` |
| Medium | below 767px | ```@include mq-md{content...}``` |
| Large | below 979px | ```@include mq-lg{content...}``` |
| Extra large | below 1200px | ```@include mq-xl{content...}``` |

<br>

## Aspect ratio
This is a mixin for giving a element a certain ratio. <br>
Just give the element a ```width```, call the mixin and give a ratio in the parameters. <br>
For example 4 by 3;

```css
.element{
  @include aspect-ratio(4, 3);
  width: 350px;
}
```

<br>