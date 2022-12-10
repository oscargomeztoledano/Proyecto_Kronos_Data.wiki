<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>sidebar Ui dashboard</title>
    <link rel="stylesheet" href="style.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.3/css/all.min.css" integrity="sha512-iBBXm8fW90+nuLcSKlbmrPcLa0OT92xO1BIsZ+ywDWZCvqsWgccV3gFoRBv0z+8dLJgyAHIhR35VZc2oM/gI1w==" crossorigin="anonymous" />
</head>
<body>
    <input type="checkbox" id="check">
    <!-- header starts from here -->
<header>
    <label for="check">
        <i class="fas fa-bars" id="sidebar-btn"></i>
    </label>
    <div class="left-area">
        <h3>Coding <span>Thunder</span></h3>
    </div>
    <div class="right-area">
        <a href="#" class="logout-btn">Logout</a>
    </div>
</header>

    <!-- header ends from here -->

    <!-- sidebar starts  -->

    <div class="div">
        <center>
            <img class="profile-img" src="img-6.jpg" alt="a girls image">
            <h4>Sam </h4>
        </center>
        <a href="#"><i class="fas fa-desktop"></i><span>Dashboard</span></a>
        <a href="#"><i class="fas fa-cog"></i><span>components</span></a>
        <a href="#"><i class="fas fa-table"></i><span>tables</span></a>
        <a href="#"><i class="fas fa-th"></i><span>forms</span></a>
        <a href="#"><i class="fas fa-info-circle"></i><span>about</span></a>
        <a href="#"><i class="fas fa-sliders-h"></i><span>settings</span></a>

    </div>

    <!-- sidebar ends  -->
    <div class="content"></div>


</body>
</html>