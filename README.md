# Ex08 Event Registration Web Application
## Date:8-12-2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
index.html

  <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-medium" ><div class="rectangle" ></div>
<div class="text-wrapper" >Login</div>
<div class="div" ></div>
<div class="text-wrapper-2" >Username :</div>
<div class="text-wrapper-3" >password :</div>
<div class="rectangle-2" ></div>
<div class="text-wrapper-4" >Enter password</div>
<img class="img" src="img/rectangle-4.svg" />
<div class="text-wrapper-5" >Cancel</div>
<div class="text-wrapper-6" >Enter Username</div>
<div class="rectangle-3" ></div>
<div class="text-wrapper-7" >SPORTS REGISTRATION FORM</div></div>
</body>
</html>

globals.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}

style.css

.android-medium {
  background-color: #b1c51812;
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  position: relative;
}

.android-medium .rectangle {
  position: absolute;
  top: 535px;
  left: 205px;
  width: 74px;
  height: 27px;
  background-color: #a5b0f0;
}

.android-medium .text-wrapper {
  position: absolute;
  top: 540px;
  left: 219px;
  width: 38px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 12px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .div {
  position: absolute;
  top: 397px;
  left: 197px;
  width: 255px;
  height: 36px;
  background-color: #d9d9d9;
}

.android-medium .text-wrapper-2 {
  position: absolute;
  top: 405px;
  left: 107px;
  width: 78px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 12px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .text-wrapper-3 {
  position: absolute;
  top: 479px;
  left: 111px;
  width: 74px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 12px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .rectangle-2 {
  position: absolute;
  top: 475px;
  left: 197px;
  width: 255px;
  height: 34px;
  background-color: #d9d9d9;
}

.android-medium .text-wrapper-4 {
  top: 484px;
  left: 251px;
  width: 106px;
  position: absolute;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 12px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .img {
  position: absolute;
  top: 536px;
  left: 331px;
  width: 79px;
  height: 27px;
}

.android-medium .text-wrapper-5 {
  position: absolute;
  top: 540px;
  left: 350px;
  width: 48px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 12px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .text-wrapper-6 {
  top: 405px;
  left: 250px;
  width: 109px;
  position: absolute;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 12px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .rectangle-3 {
  position: absolute;
  top: 224px;
  left: 0;
  width: 700px;
  height: 66px;
  background-color: #1cc1be;
}

.android-medium .text-wrapper-7 {
  position: absolute;
  top: 236px;
  left: 72px;
  width: 555px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}
```


## OUTPUT:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0ba9add2-e64c-49ce-8869-51c6aed91826" />



## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
