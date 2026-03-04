# 05 – Event Delegation

## Problem

Dynamic element par normal event kaam nahi karta.

## Solution

Use .on() method

Format:
$(parent).on("event", "child", function(){
   // action
});

Example:
$("#list").on("click", "li", function(){
   alert("Clicked");
});