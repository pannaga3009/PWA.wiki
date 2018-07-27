```html
<!DOCTYPE html>
<html>

<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>FLASH NEWS PWA</title>

    <!-- favicon -->
    <link href="assets/img/favicon.png" rel=icon>

    <!-- web-fonts -->
    <link href='https://fonts.googleapis.com/css?family=Roboto:100,300,400,700,500' rel='stylesheet' type='text/css'>

    <!-- Bootstrap -->
    <link href="assets/css/bootstrap.min.css" rel="stylesheet">

    <!-- font-awesome -->
    <link href="assets/fonts/font-awesome/font-awesome.min.css" rel="stylesheet">
    <!-- Mobile Menu Style -->
    <link href="assets/css/mobile-menu.css" rel="stylesheet">

    <!-- Owl carousel -->
    <link href="assets/css/owl.carousel.css" rel="stylesheet">
    <link href="assets/css/owl.theme.default.min.css" rel="stylesheet">
    <!-- Theme Style -->
    <link href="assets/css/style.css" rel="stylesheet">
    <link rel="manifest" href="manifest.json">

    <script src="https://code.jquery.com/jquery-3.3.1.min.js" integrity="sha256-FgpCb/KJQlLNfOu91ta32o/NMZxltwRo8QtmkMRdAu8="
        crossorigin="anonymous">
    </script>

    <script src='https://www.google.com/recaptcha/api.js'></script>







</head>

<body id="page-top" data-spy="scroll" data-target=".navbar">



    <div id="main-wrapper">
        <!-- Page Preloader -->
        <div id="preloader">
            <div id="status">
                <div class="status-mes"></div>
            </div>
        </div>
        <!-- preloader -->

        <div class="uc-mobile-menu-pusher">
            <div class="content-wrapper">
                <section id="header_section_wrapper" class="header_section_wrapper">
                    <div class="container">
                        <div class="header-section">
                            <div class="row">
                                <div class="col-md-4">
                                    <div class="left_section">
                                        <span class="date">
                                            <script>
                                                document.write(new Date().toLocaleDateString());
                                            </script>
                                        </span>
                                        <div class="social">
                                            <a class="icons-sm fb-ic">
                                                <i class="fa fa-facebook"></i>
                                            </a>
                                            <!--Twitter-->
                                            <a class="icons-sm tw-ic">
                                                <i class="fa fa-twitter"></i>
                                            </a>
                                            <!--Google +-->
                                            <a class="icons-sm inst-ic">
                                                <i class="fa fa-instagram"> </i>
                                            </a>
                                            <!--Linkedin-->
                                            <a class="icons-sm tmb-ic">
                                                <i class="fa fa-tumblr"> </i>
                                            </a>
                                            <!--Pinterest-->
                                            <a class="icons-sm rss-ic">
                                                <i class="fa fa-rss"> </i>
                                            </a>


                                        </div>
                                        <!-- Top Social Section -->
                                    </div>
                                    <!-- Left Header Section -->
                                </div>
                                <div class="col-md-4">
                                    <div class="logo">
                                        <a href="index.html">
                                            <img src="assets/img/flashnewslogo.png" alt="Tech NewsLogo">
                                        </a>
                                    </div>
                                    <!-- Logo Section -->
                                </div>
                                <div class="col-md-4">
                                    <div class="right_section">
                                        <ul class="nav navbar-nav">
                                            <!--  <li><a href="#">Login</a></li>-->
                                            <!--    <link href="css/elements.css" rel="stylesheet"> -->
                                            <!--<script src="js/my_js.js"></script>
</head> -->
                                            <!-- Body Starts Here -->
                                            <div id="login">
                                                <button id="popup1">Login</button>
                                            </div>
                                            <div id="signup">
                                                <button id="popup2" onclick="">Sign Up</button>
                                            </div>






                                            <div id="abc">
                                                <!-- Contact Us Form -->
                                                <form action="" id="form2" method="post" name="form2">
                                                    <!--    <img id="close" src="images/3.png" onclick="div_hide()"> -->

                                                    <hr>
                                                    <input id="name" name="name" placeholder="Name" type="text" required>
                                                    <input id="email1" name="email1" placeholder="Email" type="text" required>
                                                    <input type="password" id="password1" name="password" minLength="8" required placeholder="8 characters minimum" />
                                                    <!--  <a href="javascript:%20check_empty()" id="submit">submit</a> -->
                                                    <button onclick="saveValues()" type="button">✓</button>

                                                    <!--<button onclick="loadValues()"  type="button">Load</button>-->
                                                    <p id="out"></p>
                                                    <div class="g-recaptcha" data-sitekey="6LeJUGMUAAAAAChGfNO4yP9D2AmXAR0cevVAQd1m"></div>
                                                </form>


                                            </div>
                                            <!-- Popup Div Ends Here -->

                                            <!-- Display Popup Button -->

                                            <div id="logout1">
                                                <button onclick="buttonToggleFun.defaultPhase()">Logout</button>
                                            </div>



                                            <div id="efg">
                                                <form action="" id="form1" method="post" name="form1">
                                                    <input id="fname" name="fname" placeholder="First Name" type="text" required>
                                                    <input id="lname" name="lname" placeholder="Last Name" type="text" required>
                                                    <input id="email2" name="email2" placeholder="Email" type="text" required>
                                                    <input type="password" id="password2" name="password" minLength="8" required placeholder="8 characters minimum" />
                                                    <a href="javascript:%20check_empty()" id="submit">submit</a>
                                                    <!-- <button onclick="saveValues()" type="button">✓</button> -->
                                                </form>
                                            </div>

                                        </ul>
                                        </li>
                                        </ul>
                                        <!-- Language Section -->

                                        <ul class="nav-cta hidden-xs">
                                            <li class="dropdown">
                                                <a href="#" data-toggle="dropdown" class="dropdown-toggle">
                                                    <i class="fa fa-search"></i>
                                                </a>
                                                <ul class="dropdown-menu">
                                                    <li>
                                                        <div class="head-search">
                                                            <form role="form">
                                                                <!-- Input Group -->
                                                                <div class="input-group">
                                                                    <input type="text" class="form-control" placeholder="Type Something">
                                                                    <span class="input-group-btn">
                                                                        <button type="submit" class="btn btn-primary">Search
                                                                        </button>
                                                                    </span>
                                                                </div>
                                                            </form>
                                                        </div>
                                                    </li>
                                                </ul>
                                            </li>
                                        </ul>
                                        <!-- Search Section -->
                                    </div>
                                    <!-- Right Header Section -->
                                </div>
                            </div>
                        </div>

                        <div class="navigation-section">
                            <nav class="navbar m-menu navbar-default">
                                <div class="container">
                                    <!-- Brand and toggle get grouped for better mobile display -->
                                    <div class="navbar-header">
                                        <button type="button" class="navbar-toggle collapsed" data-toggle="collapse" data-target="#navbar-collapse-1">
                                            <span class="sr-only">Toggle navigation</span>
                                            <span class="icon-bar"></span>
                                            <span class="icon-bar"></span>
                                            <span class="icon-bar"></span>
                                        </button>
                                    </div>
                                    <!-- Collect the nav links, forms, and other content for toggling -->
                                    <div class="collapse navbar-collapse" id="#navbar-collapse-1">
                                        <ul class="nav navbar-nav main-nav">
                                            <li class="active">
                                                <a href="index.html">HOME</a>
                                            </li>
                                            <li>
                                                <a href="popular_news.html ">POPULAR NEWS</a>
                                            </li>
                                            <li>
                                                <a href="user_news.html">USER NEWS</a>
                                            </li>



                                    </div>
                                    </li>
                                    </ul>
                                    </li>
                                    </ul>
                                </div>
                                <!-- .navbar-collapse -->
                        </div>
                        <!-- .container -->
                        </nav>
                        <!-- .nav -->
                    </div>
                    <!-- .navigation-section -->
            </div>

            </section>


            <main></main>
           


            <section id="feature_news_section" class="feature_news_section">
                <div class="container">



                    <div id="ajaxNews"></div>

                </div>


            </section>


                    
                        
                
                       <!--<li><a href=""></a></li> 
                           <li class="dropdown m-menu-fw"><a href="#" data-toggle="dropdown" class="dropdown-toggle">SOURCE
                                
                            <span><i class="fa fa-angle-down"></i></span></a>
                               
                             <ul class="dropdown-menu">
                                    <li>
                                        <div class="m-menu-content">
                                            <ul class="col-sm-3">
                                                <li class="dropdown-header">Widget Haeder</li>
                                                <li><a href="#">Awesome Features</a></li>
                                                <li><a href="#">Clean Interface</a></li>
                                                <li><a href="#">Available Possibilities</a></li>
                                                <li><a href="#">Responsive Design</a></li>
                                                <li><a href="#">Pixel Perfect Graphics</a></li>
                                            </ul>
                                            <ul class="col-sm-3">
                                                <li class="dropdown-header">Widget Haeder</li>
                                                <li><a href="#">Awesome Features</a></li>
                                                <li><a href="#">Clean Interface</a></li>
                                                <li><a href="#">Available Possibilities</a></li>
                                                <li><a href="#">Responsive Design</a></li>
                                                <li><a href="#">Pixel Perfect Graphics</a></li>
                                            </ul>
                                            <ul class="col-sm-3">
                                                <li class="dropdown-header">Widget Haeder</li>
                                                <li><a href="#">Awesome Features</a></li>
                                                <li><a href="#">Clean Interface</a></li>
                                                <li><a href="#">Available Possibilities</a></li>
                                                <li><a href="#">Responsive Design</a></li>
                                                <li><a href="#">Pixel Perfect Graphics</a></li>
                                            </ul>
                                            <ul class="col-sm-3">
                                                <li class="dropdown-header">Widget Haeder</li>
                                                <li><a href="#">Awesome Features</a></li>
                                                <li><a href="#">Clean Interface</a></li>
                                                <li><a href="#">Available Possibilities</a></li>
                                                <li><a href="#">Responsive Design</a></li>
                                                <li><a href="#">Pixel Perfect Graphics</a></li>
                                            </ul>-->
                                        </div>
                                    </li>
                                </ul>
                            </li>
                        </ul>
                   </div> 
                    <!-- .navbar-collapse -->
                </div> 
                <!-- .container -->
            </nav>
            <!-- .nav -->

        </div>
    </div>
    </div>


    </div>


    </div>


    </div>


    </div>


    </div>

    </div>


    </div>


    </div>

    </div>
    <!-- category_article_body -->
    </div>
    </div>
    <!-- row -->

    </div>


    </div>


    </div>


    </div>


    </div>


    </div>


    </div>
    </div>
    </div>

    </div>




    </div>


    </div>


    </div>

    </div>


    </div>
    <!-- category_article_body -->

    </div>


    </div>
    <!-- category_article_body -->

    </div>
    <!-- col-md-6 -->

    </div>
    <!-- row -->

    </div>


    </div>


    </div>


    </div>


    </div>
    <!-- top_article_img -->

    </div>
    <!-- top_article_img -->

    </div>
    <!-- top_article_img -->

    <!--   <p class="divider"><a href="#">More News&nbsp;&raquo;</a></p> -->
    </div>
    <!-- Design News Section -->
    </div>
    <!-- Left Section -->

    <div class="col-md-4">
        <div class="widget">
            <div class="widget_title widget_black">
                <h2>
                    <a href="#">Popular News</a>
                </h2>
            </div>
            <div class="media">
                <div class="media-left">
                    <a href="#">
                        <img class="media-object" src="assets/img/pop_right1.jpg" alt="Generic placeholder image">
                    </a>
                </div>
                <div class="media-body">
                    <h3 class="media-heading">
                        <a href="single.html" target="_blank">Canon launches photo centric 00214 Model supper shutter camera</a>
                    </h3>
                    <span class="media-date">
                        <a href="#">10Aug- 2015</a>, by:
                        <a href="#">Eric joan</a>
                    </span>

                    <div class="widget_article_social">
                        <span>
                            <a href="single.html" target="_self">
                                <i class="fa fa-share-alt"></i>424</a> Shares
                        </span>
                        <span>
                            <a href="single.html" target="_self">
                                <i class="fa fa-comments-o"></i>4</a> Comments
                        </span>
                    </div>
                </div>
            </div>
            <div class="media">
                <div class="media-left">
                    <a href="#">
                        <img class="media-object" src="assets/img/pop_right2.jpg" alt="Generic placeholder image">
                    </a>
                </div>
                <div class="media-body">
                    <h3 class="media-heading">
                        <a href="single.html" target="_blank">Samsung galaxy note are the supper mobile of all products.</a>
                    </h3>
                    <span class="media-date">
                        <a href="#">10Aug- 2015</a>, by:
                        <a href="#">Eric joan</a>
                    </span>

                    <div class="widget_article_social">
                        <span>
                            <a href="single.html" target="_self">
                                <i class="fa fa-share-alt"></i>424</a> Shares
                        </span>
                        <span>
                            <a href="single.html" target="_self">
                                <i class="fa fa-comments-o"></i>4</a> Comments
                        </span>
                    </div>
                </div>
            </div>
            <div class="media">
                <div class="media-left">
                    <a href="#">
                        <img class="media-object" src="assets/img/pop_right3.jpg" alt="Generic placeholder image">
                    </a>
                </div>
                <div class="media-body">
                    <h3 class="media-heading">
                        <a href="single.html" target="_self">Apple launches photo-centric wrist watch for Android</a>
                    </h3>
                    <span class="media-date">
                        <a href="#">10Aug- 2015</a>, by:
                        <a href="#">Eric joan</a>
                    </span>

                    <div class="widget_article_social">
                        <span>
                            <a href="single.html" target="_self">
                                <i class="fa fa-share-alt"></i>424</a> Shares
                        </span>
                        <span>
                            <a href="single.html" target="_self">
                                <i class="fa fa-comments-o"></i>4</a> Comments
                        </span>
                    </div>
                </div>
            </div>
            <div class="media">
                <div class="media-left">
                    <a href="#">
                        <img class="media-object" src="assets/img/pop_right4.jpg" alt="Generic placeholder image">
                    </a>
                </div>
                <div class="media-body">
                    <h3 class="media-heading">
                        <a href="single.html" target="_self">Kodak Hi-Speed shutter double shot camera comming soon</a>
                    </h3>
                    <span class="media-date">
                        <a href="#">10Aug- 2015</a>, by:
                        <a href="#">Eric joan</a>
                    </span>

                    <div class="widget_article_social">
                        <span>
                            <a href="single.html" target="_self">
                                <i class="fa fa-share-alt"></i>424</a> Shares
                        </span>
                        <span>
                            <a href="single.html" target="_self">
                                <i class="fa fa-comments-o"></i>4</a> Comments
                        </span>
                    </div>
                </div>
            </div>
            <!--<p class="widget_divider"><a href="#" target="_self">More News&nbsp;&raquo;</a></p>-->
        </div>

    </div>
    <!-- <p class="widget_divider"><a href="#" target="_self">More News&nbsp;&nbsp;&raquo; </a></p> -->
    </div>

    </div>
    <!-- Right Section -->

    </div>
    <!-- Row -->

    </div>
    <!-- Container -->

    </section>


    </div>


    </div>

    </div>

    </div>
    <!-- row -->

    </div>
    <!-- well -->

    </div>
    <!-- Container -->

    </section>
    <!-- Video News Section -->


    <div class="footer_bottom_Section">
        <div class="container">
            <div class="row">
                <div class="footer">
                    <div class="col-sm-3">
                        <div class="social">
                            <a class="icons-sm fb-ic">
                                <i class="fa fa-facebook"></i>
                            </a>
                            <!--Twitter-->
                            <a class="icons-sm tw-ic">
                                <i class="fa fa-twitter"></i>
                            </a>
                            <!--Google +-->
                            <a class="icons-sm inst-ic">
                                <i class="fa fa-instagram"> </i>
                            </a>
                            <!--Linkedin-->
                            <a class="icons-sm tmb-ic">
                                <i class="fa fa-tumblr"> </i>
                            </a>
                            <!--Pinterest-->
                            <a class="icons-sm rss-ic">
                                <i class="fa fa-rss"> </i>
                            </a>
                        </div>
                    </div>
                    <div class="col-sm-6">
                        <p>&copy; Copyright 2016-News . Design by:
                            <a href="https://uicookies.com">uiCookies</a>
                        </p>
                    </div>
                    <div class="col-sm-3">
                        <p> News App</p>
                    </div>
                </div>
            </div>
        </div>
    </div>
    </section>
    </div>


    </div>


    <a href="#" class="crunchify-top">
        <i class="fa fa-angle-up" aria-hidden="true"></i>
    </a>
    </div>

    </div>


    </div>


    </div>


    </div>


    </div>


    </div>

    </div>

    </div>

    <div class=row>
        <div class="col-md-6">
            <div id="newsDiv" style="display:none;">

                <div class="feature_article_wrapper">

                    <div class="col-md-6">



                        <div class="feature_article_inner">

                            <div class="img">
                                <img class="mainNews_img img-responsive top_static_article_img" src="" alt="feature-top">

                            </div>

                            <div class="feature_article_title">
                                <h1>
                                    <a href="http://127.0.0.1:8887/index.html?url=" "" target="_blank" class="title"> </a>
                                </h1>
                                
                            </div>
                            <div class="feature_article_content">

                            </div>
                        </div>

                    </div>

                </div>
            </div>
        </div>
        <!-- </div>-->

        <div class="col-md-6">
            <div id="splNewsDiv" style="display:none;">

                <div class="feature_article_wrapper">


                    <div class="col-md-6">
                        <div class="img">
                            <img class="news_img img-responsive" src="assets/img/feature-static1.jpg" alt="feature-top">
                        </div>
                        <div class="feature_article_inner">
                            <div class="feature_article_title">
                                <h1>
                                    <a href="http://127.0.0.1:8887/newsDetails.html?url=''" target="_blank" class="title1"> </a>
                                </h1>
                                <script>
                                   // alert("Url =" + document.location);
                                   // alert("url =" + window.location.href); // Returns full URL var URL = window.location.href;
                                   // $("#ajaxNews").html(' <object data = "http://127.0.0.1:8887/" > ');
                                </script>
                            </div>

                            <div class="feature_article_content">

                            </div>

                        </div>

                    </div>
                </div>

            </div>
        </div>
    </div>
    <script>
        if ('serviceWorker' in navigator) {

            navigator.serviceWorker.register('./sw.js').then(function () {
                console.log("Service Worker Registered");
            }).catch(e => {
                console.log(e);
                console.log(`SW registration failed`);
            });


        }
    </script>

    <!-- jquery Core-->
    <!-- <script src="assets/js/jquery-2.1.4.min.js"></script> -->

    <!-- Bootstrap -->
    <script src="assets/js/bootstrap.min.js"></script>

    <!-- Theme Menu -->
    <script src="assets/js/mobile-menu.js"></script>

    <!-- Owl carousel -->
    <script src="assets/js/owl.carousel.min.js"></script>
    <script src="API.js"></script>
    <!-- Theme Script -->
    <script src="assets/js/script.js"></script>
</body>

</html
```html