Components are extensions for Axis, they range from navigations, image hovers, to grid systems.

## Table of Contents  
- [Responsive top navigation](#responsive-top-navigation)
- [Headers](#fixed-cover-image)
- [Image hover](#fixed-cover-image)
  

## Fixed cover image
![Fixed cover image](https://drive.google.com/uc?id=0B0s7OorG7axJRVM3VDNiblVKQTg)

<a href="https://raw.githubusercontent.com/MartijnKeesmaat/Project-Axis/components/app/assets/css/4.components/_cover-image-fixed.scss" target="_blank">SCSS code</a> / <a href="https://raw.githubusercontent.com/MartijnKeesmaat/Project-Axis/components/app/assets/css/4.components/css/_cover-image-fixed.css" target="_blank">CSS code</a>


``` html
<div class="fixed-image">
 <div class="wrapper">
  <h1>Cover image</h1>
  <div class="fixed-image__buttons">
   <a href="#" class="btn btn--rounded">Click here</a>
   <a href="#" class="btn btn--rounded btn--ghost btn--white">Or here</a>
  </div>
 </div>
</div>
```

<br>
<br>

## Responsive top navigation
![Responsive nav](https://drive.google.com/uc?id=0B0s7OorG7axJTmxTNFI4NjRNMGc)

<a href="https://raw.githubusercontent.com/MartijnKeesmaat/Project-Axis/components/app/assets/css/4.components/_cover-image-fixed.scss" target="_blank">SCSS code</a> / <a href="https://raw.githubusercontent.com/MartijnKeesmaat/Project-Axis/components/app/assets/css/4.components/css/_cover-image-fixed.css" target="_blank">CSS code</a>

``` html
<!-- Top nav -->
<header class="top-nav">
 <a href="#content">
  <div class="logo">
   <img src="assets/img/logo.png" alt="logo">
  </div>
 </a>

 <!-- header nav -->
 <nav class="header-nav">
  <a class="nav__item header-nav__item is-active" href="#content" class="active">Home</a>
  <a class="nav__item header-nav__item" href="#">About</a>
  <a class="nav__item header-nav__item" href="#">Contact</a>
 </nav>

 <!-- hambuger menu -->
 <a class="hamburger-menu">
  <div class="hamburger-icon">
   <div class="hamburger-icon__stripe hamburger-icon__stripe-top"></div>
   <div class="hamburger-icon__stripe hamburger-icon__stripe-middle"></div>
   <div class="hamburger-icon__stripe hamburger-icon__stripe-bottom"></div>
  </div>
 </a>
</header>

<!-- mobile nav -->
<aside class="mobile-nav">
 <nav>
  <a class="nav__item mobile-nav__item is-active" href="#content" class="active">Home</a>
  <a class="nav__item mobile-nav__item" href="#">About</a>
  <a class="nav__item mobile-nav__item" href="#">Contact</a>
 </nav>
</aside>

<!-- menu overlay -->
<div id="menu-overlay"></div>
```
