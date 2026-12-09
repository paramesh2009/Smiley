# Ex07 Smiley Drawing using HTML5 Canvas

## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM:
~~~
<!DOCTYPE html>
<html>
<head>
    <title>Smiley Face</title>

    <style>
        body {
            text-align: center;
            background-color: lightblue;
            font-family: Arial;
        }

        canvas {
            border: 2px solid black;
            background-color: white;
            margin-top: 20px;
        }
    </style>
</head>

<body>

    <h1>Smiley Face Using Canvas</h1>

    <canvas id="myCanvas" width="400" height="400">
    </canvas>

    <script>
        var canvas = document.getElementById("myCanvas");
        var ctx = canvas.getContext("2d");

        // Face
        ctx.beginPath();
        ctx.arc(200, 200, 100, 0, 2 * Math.PI);
        ctx.fillStyle = "yellow";
        ctx.fill();
        ctx.stroke();

        // Left Eye
        ctx.beginPath();
        ctx.arc(165, 170, 10, 0, 2 * Math.PI);
        ctx.fillStyle = "black";
        ctx.fill();

        // Right Eye
        ctx.beginPath();
        ctx.arc(235, 170, 10, 0, 2 * Math.PI);
        ctx.fill();


        // Smile
        ctx.beginPath();
        ctx.arc(200, 200, 60, 0.2 * Math.PI, 0.8 * Math.PI);
        ctx.strokeStyle = "red";
        ctx.lineWidth = 5;
        ctx.stroke();

    </script>

</body>
</html>
~~~
## OUTPUT

<img width="1797" height="811" alt="Screenshot 2026-12-09 160434" src="https://github.com/user-attachments/assets/80bfb3dc-fea5-4778-b7c3-ed447fcac400" />


## RESULT:
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
