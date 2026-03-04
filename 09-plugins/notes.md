# 09 – jQuery Plugins

## Plugin Kya Hai?

Plugin ek ready-made feature hota hai jo jQuery se bana hota hai.

## Popular Plugins

- Lightbox
- Slick Slider

## Custom Plugin Format

(function($){
   $.fn.myPlugin = function(){
      // code
      return this;
   };
})(jQuery);