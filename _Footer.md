$(document).bind('DOMNodeInserted', function(event) {
        $('a[href^="http"]').each(
            function(){
                if (!$(this).attr('target')) {
                    $(this).attr('target', '_blank')
                }

            }
        );
});

[FSDA HTML documentation](http://rosa.unipr.it/FSDA/guide.html) |  [FSDA Alphabetical list of functions](http://rosa.unipr.it/FSDA/function-alpha.html) | [FSDA Categorical list of functions](http://rosa.unipr.it/FSDA/function-cate.html) 
