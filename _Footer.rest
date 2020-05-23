function addBlankTargetForLinks () {
  $('a[title^="#ext"]').each(function(){
        $(this).attr('target', '_blank');
    });
}

$(document).bind('DOMNodeInserted', function(event) {
    addBlankTargetForLinks();
});

[FSDA HTML documentation](http://rosa.unipr.it/FSDA/guide.html) |  [FSDA Alphabetical list of functions](http://rosa.unipr.it/FSDA/function-alpha.html) | [FSDA Categorical list of functions](http://rosa.unipr.it/FSDA/function-cate.html) 
