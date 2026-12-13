# Ex09 Event Registration Web Application
## Date: 13-12-2026
## Reference no: 26014761

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:
```
Home Page 


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro" ><div class="ellipse" ></div>
<div class="div" ></div>
<div class="rectangle" ></div>
<img class="logo" src="img/logo-1.png" />
<div class="text-wrapper" >TECH SYMPOSIUM 2026</div>
<div class="rectangle-2" ></div>
<p class="p" >Annual Inter-College Technical Fest | Venue: Main Auditorium</p>
<div class="rectangle-3" ></div>
<div class="text-wrapper-2" >Register Now</div></div>
</body>
</html>

.iphone-pro {
  background-color: #0f172a;
  overflow: hidden;
  width: 100%;
  min-width: 399px;
  min-height: 787px;
  position: relative;
}

.iphone-pro .ellipse {
  position: absolute;
  top: 620px;
  left: -90px;
  width: 260px;
  height: 260px;
  background-color: #f59e0b;
  border-radius: 130px;
  opacity: 0.15;
}

.iphone-pro .div {
  position: absolute;
  top: -90px;
  left: 220px;
  width: 280px;
  height: 280px;
  background-color: #4f46e5;
  border-radius: 140px;
  opacity: 0.25;
}

.iphone-pro .rectangle {
  position: absolute;
  top: 58px;
  left: 24px;
  width: 351px;
  height: 80px;
  background-color: #ffffff;
  border-radius: 16px;
  box-shadow: 0px 4px 4px #00000040;
}

.iphone-pro .logo {
  position: absolute;
  top: 73px;
  left: calc(50.00% - 162px);
  width: 326px;
  height: 49px;
  aspect-ratio: 6.65;
  object-fit: cover;
}

.iphone-pro .text-wrapper {
  position: absolute;
  top: 230px;
  left: calc(50.00% - 146px);
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 24px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .rectangle-2 {
  position: absolute;
  top: 310px;
  left: 24px;
  width: 351px;
  height: 130px;
  background-color: #ffffff;
  border-radius: 16px;
}

.iphone-pro .p {
  position: absolute;
  top: 356px;
  left: 44px;
  width: 311px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #1e1b4b;
  font-size: 16px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .rectangle-3 {
  position: absolute;
  top: 580px;
  left: 40px;
  width: 319px;
  height: 56px;
  background-color: #f59e0b;
  border-radius: 12px;
}

.iphone-pro .text-wrapper-2 {
  position: absolute;
  top: 597px;
  left: calc(50.00% - 58px);
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #0f172a;
  font-size: 18px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

Page 2


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro" ><div class="ellipse" ></div>
<div class="div" ></div>
<div class="text-wrapper" >Event Registration</div>
<div class="rectangle" ></div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="rectangle-4" ></div>
<div class="rectangle-5" ></div>
<div class="rectangle-6" ></div>
<div class="text-wrapper-2" >Submit</div>
<div class="text-wrapper-3" >Full Name</div>
<div class="text-wrapper-4" >Register Number</div>
<div class="text-wrapper-5" >Department</div>
<div class="text-wrapper-6" >Email ID</div>
<div class="text-wrapper-7" >Phone Number</div></div>
</body>
</html>

.iphone-pro {
  background-color: #0f172a;
  overflow: hidden;
  width: 100%;
  min-width: 399px;
  min-height: 787px;
  position: relative;
}

.iphone-pro .ellipse {
  position: absolute;
  top: 620px;
  left: -90px;
  width: 260px;
  height: 260px;
  background-color: #f59e0b;
  border-radius: 130px;
  opacity: 0.15;
}

.iphone-pro .div {
  position: absolute;
  top: 21px;
  left: 200px;
  width: 280px;
  height: 103px;
  background-color: #4f46e5;
  border-radius: 140px / 51.5px;
}

.iphone-pro .text-wrapper {
  position: absolute;
  top: 45px;
  left: calc(50.00% - 108px);
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 24px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .rectangle {
  position: absolute;
  top: 135px;
  left: 32px;
  width: 335px;
  height: 48px;
  background-color: #ffffff;
  border-radius: 10px;
}

.iphone-pro .rectangle-2 {
  position: absolute;
  top: 230px;
  left: 32px;
  width: 335px;
  height: 48px;
  background-color: #ffffff;
  border-radius: 10px;
}

.iphone-pro .rectangle-3 {
  position: absolute;
  top: 325px;
  left: 32px;
  width: 335px;
  height: 48px;
  background-color: #ffffff;
  border-radius: 10px;
}

.iphone-pro .rectangle-4 {
  position: absolute;
  top: 420px;
  left: 32px;
  width: 335px;
  height: 48px;
  background-color: #ffffff;
  border-radius: 10px;
}

.iphone-pro .rectangle-5 {
  position: absolute;
  top: 515px;
  left: 32px;
  width: 335px;
  height: 48px;
  background-color: #ffffff;
  border-radius: 10px;
}

.iphone-pro .rectangle-6 {
  position: absolute;
  top: 607px;
  left: calc(50.00% - 164px);
  width: 327px;
  height: 65px;
  background-color: #f59e0b;
  border-radius: 16px;
}

.iphone-pro .text-wrapper-2 {
  position: absolute;
  top: 624px;
  left: calc(50.00% - 40px);
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #0f172a;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .text-wrapper-3 {
  position: absolute;
  top: 101px;
  left: 28px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 24px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .text-wrapper-4 {
  position: absolute;
  top: 198px;
  left: 27px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .text-wrapper-5 {
  position: absolute;
  top: 294px;
  left: 27px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .text-wrapper-6 {
  position: absolute;
  top: 389px;
  left: 32px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .text-wrapper-7 {
  position: absolute;
  top: 481px;
  left: 32px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

Page 3


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro" ><div class="ellipse" ></div>
<div class="div" ></div>
<div class="text-wrapper" >Registration Successful!</div>
<div class="rectangle" ></div>
<p class="p" >Thank you for registering for Tech Symposium 2026. Your pass has been generated.</p>
<div class="rectangle-2" ></div>
<div class="text-wrapper-2" >Back to Home</div></div>
</body>
</html>

.iphone-pro {
background-color: #0f172a;
overflow: hidden;
width: 100%;
min-width: 399px;
min-height: 787px;
position: relative;
}
.iphone-pro .ellipse {
position: absolute;
top: 620px;
left: -90px;
width: 260px;
height: 260px;
background-color: #f59e0b;
border-radius: 130px;
opacity: 0.15;
}
.iphone-pro .div {
position: absolute;
top: -90px;
left: 220px;
width: 280px;
height: 280px;
background-color: #4f46e5;
border-radius: 140px;
opacity: 0.25;
}

.iphone-pro .text-wrapper {
position: absolute;
top: 189px;
left: calc(50.00% - 136px);
font-family: "Inter-Bold", Helvetica;
font-weight: 700;
color: #ffffff;
font-size: 24px;
letter-spacing: 0;
line-height: normal;
}
.iphone-pro .rectangle {
top: 285px;
left: calc(50.00% - 150px);
width: 302px;
height: 206px;
background-color: #ffffff;
position: absolute;
border-radius: 16px;
}
.iphone-pro .p {
position: absolute;
top: 326px;
left: calc(50.00% - 114px);
width: 230px;
font-family: "Inter-Regular", Helvetica;
font-weight: 400;
color: #000000;
font-size: 24px;
text-align: center;
letter-spacing: 0;
line-height: normal;
}
.iphone-pro .rectangle-2 {
top: 600px;
left: calc(50.00% - 160px);
width: 319px;
height: 69px;
background-color: #f59e0b;
position: absolute;
border-radius: 16px;
}
.iphone-pro .text-wrapper-2 {
position: absolute;
top: 618px;
left: calc(50.00% - 82px);
font-family: "Inter-Bold", Helvetica;
font-weight: 700;
color: #0f172a;
font-size: 24px;
text-align: center;
letter-spacing: 0;
line-height: normal;
}
```

## OUTPUT:
<img width="1600" height="854" alt="image" src="https://github.com/user-attachments/assets/e9d62fdb-0c86-46da-b37b-2f012d32c00c" />


## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
