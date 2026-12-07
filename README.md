# Ex09 Event Registration Web Application
# Date:
# AIM:
To design, develop and deploy a web application for event registration.git checkout --ours README.md

# DESIGN STEPS:
## Step 1:
Create a new frame.

## Step 2:
Select any one preset size of your choice.

## Step 3:
Select the shapes you need.

## Step 4:
Import images as needed.

## Step 5:
Create pages based on your need and link them.

## Step 6:
Validate the HTML and CSS code.

## Step 6:
Publish the website in the given URL.

# DESIGN TOOL:
Figma

# CODE:
```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Experiment 09 - Figma Design</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            padding: 25px;
            background: #eeeeee;
            font-family: Inter, Arial, sans-serif;
        }

        h1 {
            text-align: center;
        }

        .screens {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 25px;
        }

        .screen {
            width: 360px;
            height: 640px;
            position: relative;
            overflow: hidden;
            background: white;
            border: 2px solid black;
            background-image: url("https://via.placeholder.com/360x640");
            background-size: cover;
        }

        .screen-title {
            text-align: center;
            font-weight: bold;
            margin: 12px;
        }

        .screen1 {
            transform: rotate(180deg);
            transform-origin: center;
        }

        .events-heading {
            position: absolute;
            left: 27px;
            top: 99px;
            width: 138px;
            font-family: cursive;
            font-size: 18px;
        }

        .events-box {
            position: absolute;
            left: 71px;
            top: 186px;
            width: 188px;
            height: 236px;
            padding: 10px 27px;
            background: #D681DD;
            font-size: 14px;
            font-style: italic;
            line-height: 1.8;
        }

        .pink-box {
            position: absolute;
            left: 35px;
            top: 93px;
            width: 90px;
            height: 33px;
            background: #FB6E6E;
            border: 1px solid black;
        }

        .form-heading {
            position: absolute;
            left: 24px;
            top: 41px;
            font-size: 20px;
            font-style: italic;
        }

        .form-field {
            position: absolute;
            left: 84px;
            width: 140px;
            height: 38px;
            padding: 7px;
            font-size: 16px;
            font-style: italic;
        }

        .field1 { top: 184px; background: #A53030; }
        .field2 { top: 254px; background: #3C10B7; }
        .field3 { top: 316px; background: #DE0DB0; }
        .field4 { top: 388px; background: #D0EF0E; }
        .field5 { top: 457px; background: #D9D9D9; }

        .register {
            position: absolute;
            left: 164px;
            top: 566px;
            width: 125px;
            height: 41px;
            background: #0047FF;
            border: none;
            font-size: 16px;
            font-weight: bold;
        }

        .thank-you {
            position: absolute;
            left: 62px;
            top: 54px;
            color: #FA00FF;
            font-size: 48px;
            font-style: italic;
            font-weight: 300;
        }

        .contact-heading {
            position: absolute;
            left: 17px;
            top: 209px;
            color: #DE0DB0;
            font-size: 30px;
            font-weight: 600;
        }

        .contact-details {
            position: absolute;
            left: 71px;
            top: 267px;
            font-size: 20px;
            font-weight: 900;
            line-height: 1.8;
        }

        @media (max-width: 400px) {
            body {
                padding: 10px;
            }
            .screen {
                max-width: 100%;
            }
        }
    </style>
</head>

<body>

    <h1>Experiment 09 - Figma Design</h1>

    <div class="screens">

        <!-- SCREEN 1 -->
        <section>
            <h3 class="screen-title">Screen 1</h3>
            <div class="screen screen1"></div>
        </section>

        <!-- SCREEN 2 -->
        <section>
            <h3 class="screen-title">Screen 2</h3>
            <div class="screen">
                <div class="pink-box"></div>
                <div class="events-heading">EVENTS</div>

                <div class="events-box">
                    SOLO SINGING<br><br>
                    DANCING<br><br>
                    FASHION WALK<br><br>
                    HERO &amp; HEROINE DAY<br><br>
                    RETRO DAY<br><br>
                    SPORTS EVENTS<br><br>
                    TRACK EVENTS
                </div>
            </div>
        </section>

        <!-- SCREEN 3 -->
        <section>
            <h3 class="screen-title">Screen 3</h3>
            <div class="screen">
                <div class="form-heading">
                    EVENT REGISTRATION<br><br>
                    FORM :
                </div>

                <div class="form-field field1">NAME</div>
                <div class="form-field field2">GENDER</div>
                <div class="form-field field3">REGISTER NO</div>
                <div class="form-field field4">PHONE NO</div>
                <div class="form-field field5">DEPARTMENT</div>

                <button class="register">REGISTER</button>
            </div>
        </section>

        <!-- SCREEN 4 -->
        <section>
            <h3 class="screen-title">Screen 4</h3>
            <div class="screen">
                <div class="thank-you">
                    THANK<br>
                    YOU!
                </div>

                <div class="contact-heading">CONTACT:</div>

                <div class="contact-details">
                    Hariharan.A<br>
                    hariharana59@gmail.com<br>
                    9360167882
                </div>
            </div>
        </section>

    </div>

</body>
</html>
```
# OUTPUT:

![Experiment 09 Output](Exp9.png)
# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
