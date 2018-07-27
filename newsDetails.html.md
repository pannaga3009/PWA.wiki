```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <title>Page Title</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">

</head>
<body>
    

        <section id="feature_news_section" class="feature_news_section">
                <div class="container">


                    <div id="ajaxNews"></div>

                </div>


            </section>
            <iframe sandbox="allow-same-origin allow-scripts" src="" width="100%" style="height:1000px"id="iframe"></iframe>

<!-- jquery Core-->
<script src="assets/js/jquery-2.1.4.min.js"></script>
<script>
    $(function(){
        if(window.location.search.length > 0){
            var queryParams = new URLSearchParams(window.location.search);

             if(queryParams.get('newsUrl') !== null){
                 let url = queryParams.get('newsUrl');
                 $("#iframe").attr('src',url);
                //  $.ajax({
                //     url: url,
                //     type: 'GET',
                //     success: function(res) {
                //         var text = res.responseText;
                //         // then you can manipulate your text as you wish
                //        // alert(text);
                //         $("#ajaxNews").html(text);
                //     }
                // });
            }
        }
        
        //$.get("http://www.google.com", function(response) { console.log(response) });
    });
</script>    
</body>
</html>
```html