# Ex.06 Book Front Cover Page Design
## Date: 05-12-2026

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
```

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MAHI - The Legend</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background: #222;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    padding: 20px;
    font-family: Arial, sans-serif;
}

.cover {
    width: 210mm;
    height: 297mm;
    position: relative;
    overflow: hidden;
    background: #101820;
    color: white;
    box-shadow: 0 10px 40px #000;
}

/* MS DHONI IMAGE */
.dhoni {
    position: absolute;
    width: 100%;
    height: 75%;
    top: 0;
    left: 0;
    object-fit: cover;
    object-position: center 20%;
}

/* DARK GRADIENT */
.overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(
        to bottom,
        rgba(0,0,0,0.1) 15%,
        rgba(0,0,0,0.1) 40%,
        rgba(0,0,0,0.85) 75%,
        #101820 100%
    );
}

.top {
    position: absolute;
    top: 35px;
    width: 100%;
    text-align: center;
    color: #e8c27c;
    font-size: 13px;
    letter-spacing: 5px;
    font-weight: bold;
    z-index: 2;
}

.content {
    position: absolute;
    bottom: 0;
    width: 100%;
    padding: 45px 30px;
    text-align: center;
    z-index: 3;
}

.line {
    width: 75px;
    height: 3px;
    background: #d9ad62;
    margin: 20px auto;
}

.title {
    font-family: Georgia, serif;
    font-size: 85px;
    color: #e8c27c;
    letter-spacing: 8px;
}

.subtitle {
    font-family: Georgia, serif;
    font-size: 21px;
    letter-spacing: 3px;
    margin-top: 15px;
}

.description {
    font-size: 14px;
    line-height: 2;
    letter-spacing: 2px;
    color: #ddd;
    margin-top: 25px;
}

.author {
    margin-top: 45px;
    font-size: 16px;
    letter-spacing: 3px;
}

.author span {
    color: #e8c27c;
}

.bottom-line {
    height: 1px;
    background: #b18b50;
    margin-top: 30px;
}

/* MOBILE */
@media screen and (max-width: 600px) {
    .cover {
        width: 100%;
        height: 140vw;
    }

    .title {
        font-size: 55px;
    }

    .subtitle {
        font-size: 14px;
    }
}

/* A4 PRINT */
@media print {
    @page {
        size: A4;
        margin: 0;
    }

    body {
        padding: 0;
    }

    .cover {
        width: 210mm;
        height: 297mm;
        box-shadow: none;
        print-color-adjust: exact;
        -webkit-print-color-adjust: exact;
    }
}
</style>
</head>

<body>

<div class="cover">

    <img
        class="dhoni"
        src="https://commons.wikimedia.org/wiki/Special:FilePath/MS%20Dhoni.jpg"
        alt="MS Dhoni"
    >

    <div class="overlay"></div>

    <div class="top">
        THE LEGEND • THE LEADER • THE FINISHER
    </div>

    <div class="content">

        <div class="line"></div>

        <h1 class="title">MAHI</h1>

        <h2 class="subtitle">
            THE MAN BEHIND THE LEGEND
        </h2>

        <p class="description">
            A JOURNEY OF COURAGE, LEADERSHIP<br>
            DREAMS AND UNBREAKABLE DETERMINATION
        </p>

        <div class="line"></div>

        <div class="author">
            WRITTEN BY<br><br>
            <span>KEERTHIVASAN C.</span>
        </div>

        <div class="bottom-line"></div>

    </div>

</div>

</body>
</html>

```

## OUTPUT:

<img width="492" height="697" alt="image" src="https://github.com/user-attachments/assets/8d3a5d16-f8f1-47cc-bc8e-9bc3902e12b8" />

## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
