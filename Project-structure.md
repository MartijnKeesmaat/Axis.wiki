#--WORK IN PROGRESS--
```
/**
 * STYLES CONTENTS
 *
 *-- Main.scss............Main index file
 *-- Main.css.............Main css file
 *
 *
 * 1. Utilities
 *-- Index Utilities......Indexes the Utility files.
 *-- Load fonts...........Loads external fonts
 *-- Normalize........Reset
 *
 * 2. Settings
 *-- Index settings.......Indexes the setting files.
 *-- Variables............Global variables.
 *-- Mixins...............Useful mixins.
 *
 * 3. Core
 *-- index-core...........Indexes the core files.
 *-- Globals..............Global styling.
 *-- Typography...........Headings, body, links, lists.
 *-- Form.................Form styling.
 *-- Buttons..............Button styling
 *-- Helpers..............Helper classes.
 *
 * 4. Components
 *-- Index Components.....Indexes the components files
 **/
```

<br>

```
/**
 * SCRIPTS CONTENTS
 *
 * Dist
 *-- Main................Combined scripts 
 *
 * jQuery...............Latest jQuery file
 *
 **/
```

<br>

```
/**
 * ASSETS CONTENTS
 *
 * Fonts
 *-- Brandon Grotesque....Default font
 *
 * Images
 *
 * Svg
 *-- Logo
 *
 * Videos
 *
 **/
```


##App 
In the root of the app folder are the html files located as well the favicon.
<br>
Furthermore there are three subfolders: styles, scripts and assets.


<br>

### Styles
In this folder are all the css files, these are organized in a SMACSS inspired structure.
<br>
Every folder has it's own index file and those are imported by the main.scss file. 
<br>
So if you create an new .scss/.css file it needs to be linked in the relevant index file.

<br>

#### 1. Utilities
This folder is for all the external files like normalize and animate css.

<br>

#### 2. Settings
Here are the variables and mixins located. There are a lot of useful variables in these files. 
<br>
Color, fonts, shadows and transitions for example. 
<br>
There are mixins to write media queries faster and easier.

<br>

#### 3. Core
This is where all the basic elements are styled these are text, buttons, forms and containers.

<br>

#### 4. Components 
Every component gets a file, for example header, image hover, media-object.

<br>
---
<br>


### Scripts
The javascript file are compressed and combined into a single file. 
<br>
This is done by alfabetical order, so if a file needs priority you can give it a number.


<br>
---
<br>

### Assets
This is the media folder, so all the images, icons and videos go here.