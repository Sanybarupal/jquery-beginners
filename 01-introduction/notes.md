# 01 – Introduction to jQuery

## 🔹 jQuery Kya Hai?

jQuery ek JavaScript library hai.  
Ye hume website par kaam karna easy bana deti hai.

Iski madad se hum:

- HTML ka content change kar sakte hain
- CSS change kar sakte hain
- Button click event handle kar sakte hain
- Animation bana sakte hain
- Data load kar sakte hain (AJAX)

---

## 🔹 JavaScript vs jQuery

Normal JavaScript me:

document.getElementById("box").style.color = "red";

jQuery me:

$("#box").css("color", "red");

jQuery ka code:
- Chhota hota hai
- Easy hota hai
- Samajhne me simple hota hai

---

## 🔹 jQuery Add Kaise Kare?

Hum CDN ka use karte hain.

Is code ko apne HTML file ke end me lagao:

<script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>

Ye jQuery ko website me load karega.

---

## 🔹 $(document).ready() Kya Hota Hai?

Ye function tab run hota hai jab pura HTML page load ho jata hai.

Example:

$(document).ready(function(){
   console.log("Page Ready");
});

Short method:

$(function(){
   console.log("Ready");
});

Iska matlab:
Page ready hone ke baad hi jQuery code chalega.

---

## 🔹 Important Point

Agar aap document ready ke bina code likhenge,
to kabhi kabhi error aa sakta hai,
kyunki HTML elements load nahi hue hote.

Isliye hamesha:

$(document).ready() ka use karo.