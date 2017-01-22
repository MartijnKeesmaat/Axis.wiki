<br>

## Section comment
For every section I use a title comment to quickly see what the section is about. <br>
Between every section use (5) breaks.

```css
/*------------------------------------*\
  #A-SECTION
\*------------------------------------*/
```

<br>

## Component comment
This comment is used to document the smaller sections.

``` css
// Description
```

Here is an example from the header component used in Axis. <br>
Variables is the section and Measurements is the smaller title.

```css
/*------------------------------------*\
  #VARIABLES
\*------------------------------------*/

// Measurements
$st-header-height         : 70px;
$st-sub-header-height     : 40px;
```

<br>


## High-level

For large comments that document entire sections or components, <br>
it's useful to use a DocBlock-esque multi-line comment.

Here is an example from the header component used in Axis.

```
/**
 * This file contains the standard header.
 * With various variations, these are prefixed with "st-header--":
 *
 * 1) Dark
 * 2) Fixed
 * 2) No background
 * 2) Scroll
 * 2) Fixed
 *
 * This file also contains the content of the header:
 *
 * 1) Nav item
 * 2) Logo
 * 3) Dropdown
 * 4) Sub header
 * 5) Big nav
 *
 */
```

<br>

### Returns
Use One (1) empty line between closely related rulesets. <br>
Use Two (2) empty lines between loosely related rulesets. <br>
Use Five (5) empty lines between entirely new sections. <br>

<br>
<br>
