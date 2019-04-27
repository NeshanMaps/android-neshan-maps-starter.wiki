<div dir=rtl>

# پروژه‌ی آموزشی نحوه‌ استفاده از SDK نقشه نشان
## خانه

در این پروژه نحوه استفاده از کلاس‌های مختلف موجود در
[پلتفرم نقشه نشان](https://developer.neshan.org/)
آموزش داده شده‌است. با استفاده از این توضیحات و توضیحات موجود در متن کد شروع به ساختن نرم‌افزار خود با استفاده از پلتفرم نشان کنید :)

اگر اولین بار است که از پلتفرم نقشه نشان استفاده می‌کنید، برای راه‌اندازی پروژه ابتدا
[پیش‌نیازها](https://github.com/NeshanMaps/android-neshan-maps-starter/wiki/%D9%BE%DB%8C%D8%B4%E2%80%8C%D9%86%DB%8C%D8%A7%D8%B2%D9%87%D8%A7) 
و
[راه‌اندازی اپلیکیشن](https://github.com/NeshanMaps/android-neshan-maps-starter/wiki/%D8%B1%D8%A7%D9%87%E2%80%8C%D8%A7%D9%86%D8%AF%D8%A7%D8%B2%DB%8C-%D8%A7%D9%BE%D9%84%DB%8C%DA%A9%DB%8C%D8%B4%D9%86) 
را بخوانید؛ در غیر این صورت بسته به نیاز خود، به هر یک از بخش‌های بعدی مراجعه کنید.

<br>

**فهرست مطالب**

* [Home](https://github.com/NeshanMaps/android-neshan-maps-starter/wiki)
* [پیش‌نیازها](https://github.com/NeshanMaps/android-neshan-maps-starter/wiki/%D9%BE%DB%8C%D8%B4%E2%80%8C%D9%86%DB%8C%D8%A7%D8%B2%D9%87%D8%A7)
* [راه‌اندازی اپلیکیشن](https://github.com/NeshanMaps/android-neshan-maps-starter/wiki/%D8%B1%D8%A7%D9%87%E2%80%8C%D8%A7%D9%86%D8%AF%D8%A7%D8%B2%DB%8C-%D8%A7%D9%BE%D9%84%DB%8C%DA%A9%DB%8C%D8%B4%D9%86)
* [اضافه کردن نشانگر](https://github.com/NeshanMaps/android-neshan-maps-starter/wiki/%D8%A7%D8%B6%D8%A7%D9%81%D9%87%E2%80%8C-%DA%A9%D8%B1%D8%AF%D9%86-%D9%86%D8%B4%D8%A7%D9%86%DA%AF%D8%B1)
* [رسم خط](https://github.com/NeshanMaps/android-neshan-maps-starter/wiki/%D8%B1%D8%B3%D9%85-%D8%AE%D8%B7)
* [رسم چندضلعی](https://github.com/NeshanMaps/android-neshan-maps-starter/wiki/%D8%B1%D8%B3%D9%85-%DA%86%D9%86%D8%AF%D8%B6%D9%84%D8%B9%DB%8C)
* [تغییر زاویه دوربین](https://github.com/NeshanMaps/android-neshan-maps-starter/wiki/%D8%AA%D8%BA%DB%8C%DB%8C%D8%B1-%D8%B2%D8%A7%D9%88%DB%8C%D9%87-%D8%AF%D9%88%D8%B1%D8%A8%DB%8C%D9%86)
* [تغییر جهت دوربین](https://github.com/NeshanMaps/android-neshan-maps-starter/wiki/%D8%AA%D8%BA%DB%8C%DB%8C%D8%B1-%D8%AC%D9%87%D8%AA-%D8%AF%D9%88%D8%B1%D8%A8%DB%8C%D9%86)
* [تغییر استایل نقشه](https://github.com/NeshanMaps/android-neshan-maps-starter/wiki/%D8%AA%D8%BA%DB%8C%DB%8C%D8%B1-%D8%A7%D8%B3%D8%AA%D8%A7%DB%8C%D9%84-%D9%86%D9%82%D8%B4%D9%87)
* [نمایش موقعیت کاربر](https://github.com/NeshanMaps/android-neshan-maps-starter/wiki/%D9%86%D9%85%D8%A7%DB%8C%D8%B4-%D9%85%D9%88%D9%82%D8%B9%DB%8C%D8%AA-%DA%A9%D8%A7%D8%B1%D8%A8%D8%B1)
* [لایه ترافیک](https://github.com/NeshanMaps/android-neshan-maps-starter/wiki/%D9%84%D8%A7%DB%8C%D9%87-%D8%AA%D8%B1%D8%A7%D9%81%DB%8C%DA%A9)
* [لایه آنلاین](https://github.com/NeshanMaps/android-neshan-maps-starter/wiki/%D9%84%D8%A7%DB%8C%D9%87-%D8%A2%D9%86%D9%84%D8%A7%DB%8C%D9%86)
* [لایه نقاط مورد علاقه (POI)](https://github.com/NeshanMaps/android-neshan-maps-starter/wiki/%D9%84%D8%A7%DB%8C%D9%87-%D9%86%D9%82%D8%A7%D8%B7-%D9%85%D9%88%D8%B1%D8%AF-%D8%B9%D9%84%D8%A7%D9%82%D9%87)
* [لایه پایگاه داده](https://github.com/NeshanMaps/android-neshan-maps-starter/wiki/%D9%84%D8%A7%DB%8C%D9%87-%D9%BE%D8%A7%DB%8C%DA%AF%D8%A7%D9%87-%D8%AF%D8%A7%D8%AF%D9%87)
* [Retrofit](https://github.com/NeshanMaps/android-neshan-maps-starter/wiki/Retrofit)
* [Volley](https://github.com/NeshanMaps/android-neshan-maps-starter/wiki/Volley)
* [OkHttp](https://github.com/NeshanMaps/android-neshan-maps-starter/wiki/OkHttp)
* [کش‌کردن نقشه](https://github.com/NeshanMaps/android-neshan-maps-starter/wiki/%DA%A9%D8%B4-%DA%A9%D8%B1%D8%AF%D9%86-%D9%86%D9%82%D8%B4%D9%87)
* [اضافه‌کردن برچسب](https://github.com/NeshanMaps/android-neshan-maps-starter/wiki/%D8%A7%D8%B6%D8%A7%D9%81%D9%87-%DA%A9%D8%B1%D8%AF%D9%86-%D8%A8%D8%B1%DA%86%D8%B3%D8%A8)
* [حذف نشانگر](https://github.com/NeshanMaps/android-neshan-maps-starter/wiki/%D8%AD%D8%B0%D9%81-%D9%86%D8%B4%D8%A7%D9%86%DA%AF%D8%B1)
* [جستجو](https://github.com/NeshanMaps/android-neshan-maps-starter/wiki/%D8%AC%D8%B3%D8%AA%D8%AC%D9%88)


<br>
<br>

[صفحه بعد (پیش‌نیازها)](https://github.com/NeshanMaps/android-neshan-maps-starter/wiki/%D9%BE%DB%8C%D8%B4%E2%80%8C%D9%86%DB%8C%D8%A7%D8%B2%D9%87%D8%A7)

</div>

