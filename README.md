# Ex.03 Book Front Cover Page Design
## Date:06-11-2026
## Ref no:26018193
## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:
~~~
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Book Cover</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: #e6e0eb;
            font-family: Georgia, serif;
            padding: 20px;
        }

        /* Book Cover */
        .book {
            width: 350px;
            height: 500px;
            position: relative;
            overflow: hidden;
            border: 7px solid #302044;
            border-radius: 4px;
            box-shadow: 12px 15px 30px rgba(0,0,0,0.4);
        }

        /* Background Image */
        .book img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            position: absolute;
            inset: 0;
        }

        /* Dark Overlay */
        .overlay {
            position: absolute;
            inset: 0;
            background: linear-gradient(
                to bottom,
                rgba(20, 5, 40, 0.25),
                rgba(15, 5, 30, 0.85)
            );
        }

        /* Inner Border */
        .frame {
            position: absolute;
            inset: 15px;
            border: 2px solid #e8c879;
            z-index: 2;
        }

        /* Cover Content */
        .content {
            position: absolute;
            inset: 0;
            z-index: 3;
            text-align: center;
            color: white;
            padding: 55px 25px;
        }

        .top-text {
            font-size: 12px;
            letter-spacing: 4px;
            color: #f5d78d;
        }

        h1 {
            font-size: 42px;
            line-height: 1.2;
            margin-top: 65px;
            color: #ffe5a5;
            text-shadow: 2px 3px 8px black;
            text-transform: uppercase;
        }

        .line {
            width: 80px;
            height: 2px;
            background: #e8c879;
            margin: 22px auto;
        }

        .description {
            font-size: 14px;
            line-height: 1.6;
            color: #f5e9d0;
            letter-spacing: 1px;
        }

        .star {
            font-size: 55px;
            color: #f5d78d;
            margin-top: 25px;
        }

        .author {
            position: absolute;
            bottom: 55px;
            left: 0;
            width: 100%;
            font-size: 17px;
            letter-spacing: 4px;
            color: #ffe5a5;
        }

    </style>
</head>

<body>

    <div class="book">

        <!-- Background Image -->
        <img
            src="https://images.unsplash.com/photo-1518709268805-4e9042af9f23?w=900"
            alt="Fantasy forest background"
        >

        <!-- Overlay -->
        <div class="overlay"></div>

        <!-- Decorative Border -->
        <div class="frame"></div>

        <!-- Book Cover Text -->
        <div class="content">

            <p class="top-text">
                A STORY BEYOND IMAGINATION
            </p>

            <h1>
                THE<br>
                MAGIC<br>
                WORLD
            </h1>

            <div class="line"></div>

            <p class="description">
                Discover the beauty<br>
                of dreams and imagination.
            </p>

            <div class="star">✦</div>

            <p class="author">
                BY Sabarathinam S
            </p>

        </div>

    </div>

</body>
</html>
~~~
## OUTPUT:
![alt text](<Screenshot 2026-12-09 214118.png>)
## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
