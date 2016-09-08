# Quick Overview
This project was developed to obtain the masters' degree in Computers and Telematics' Engineering.
The project is divided in 3 modules, each serving a different purpose. It provides a full stack solution for the disclosure of air quality metrics on a "real time" basis, taking data collected from sensors inside a mobile laboratory (installed inside a van) to the final user, through both a website and a mobile application. The project was requested by an environmental institution, IDAD, which is currently using the system developed to provide a better information to both their team and their partner clients. 

Both the website and the mobile application are live and can be found on [this website](http://idad-qualar.rhcloud.com/accounts/login/?next=/) and on [app store](https://play.google.com/store/apps/details?id=com.ua.ricardomartins.qualar), respectively, but both contain private information so they are user/password restricted. If you want to try one of the applications, you can use user and password "testuser" to test it with fake/non-confidential data. Please let me know if you have/find any problem through my email: ricardo.martins03@gmail.com

More information about the work developed, usage and results can be found in the written [dissertation](https://www.dropbox.com/s/9t40rdzr5b75zlx/Disserta%C3%A7aoFinal.pdf?dl=0).

## Connector Module
The connector is a simple python module responsible for collecting and sending data periodically from a mobile laboratory, installed inside a Van, to a live database. It checks the a local database in the laboratory, where the sensor data is kept, and sends it to the live database using Celery tasks and a RabbitMQ server.

The code for this module can be found [here](https://github.com/ricardomar03/labqar-connector).

## Web App
<img src="https://lh5.googleusercontent.com/nlXaaadpsMSA2BQZsgFtKp9VtErpDzsHx_rcchYCnOS2nDSrbThMojaH9XylHc0ai1dfg3nc6Y33aGc=w3360-h1770-rw">
<img 
src="https://lh6.googleusercontent.com/kKUFkFYiou2vhcvg7O6Jal1uENSDsw4UxWtU8eHKadnVD1mKVy8mFFhN0WsAZaXts-oDoAgOm4O5SZI=w3360-h1770-rw" width="230">
<img 
src="https://lh6.googleusercontent.com/3vFOEPYpeHUShNCrPUbJWq1686qAfuoAIkQ4i2FV0x2csjctC8FboatPF_TmWFxXtV7rrnn4i8aMS6M=w3360-h1770-rw" width="230">
<img 
src="https://lh6.googleusercontent.com/rzEX1-KynZ72jCdV5mgLkTb_vEbZ8ibmrXCJuqguY1DpuaWPaNAAQbxP-eXYiEKmPJ8GLCiY8vKxwaI=w3360-h1770-rw" width="230">
### [Demo video](https://www.youtube.com/watch?v=MG-Fp5QgCwo)

The web application was developed using the Django web framework, with a PostgreSQL database and a combination of usual frontend technologies (Html, CSS, JavaScript, jQuery, Ajax) and Google's MDL to allow the development of an interface coherent with the Android's Material Design look and feel.

Main features:
* Provides real time air quality state index and the variation during the previous 24h
* Provides air quality metrics for previous campaigns (measuring periods)
* Provides real time measurements for multiple pollutants and the variation during the previous 24h
* Provides measurements for multiple pollutants in previous campaigns (measuring periods)
* Allows staff members to manage clients, campaigns, location, etc
* Allows the detection of malfunctioning equipment, dangerous levels of a certain pollutant, etc

The Django web application code can be found [here](https://github.com/ricardomar03/labqar-web-app).

## Mobile App
<img src="https://lh3.googleusercontent.com/KnY9T89LNZgEy6X5mD_FoE0Uwr2LHadWBR54BboNyCrryw9hIf3Fhcdj3McpYtzOrco9gj8W0imCwSI=w3360-h1682-rw" width="170">
<img 
src="https://lh5.googleusercontent.com/9Ba-r9dwLB21fQkOYLK2CBzGgXzAtDrPtrEVVEm8N9NFMPzFAUvpXYVelM9QcUFAo1cDKKCTs8KHJ1o=w3360-h1682-rw" width="170">
<img 
src="https://lh6.googleusercontent.com/wAtyokYhqzW3golafRApHdIFovAER_JDJWiTmR1kdux1TtN6h6j3umr8a8viMEa6BSf_Kdha2oPpNRo=w3360-h1682-rw" width="170">
<img 
src="https://lh6.googleusercontent.com/Nuqdu5kWYUgXkM-XvvTu30j9cNJH5WHeEeX0TQnvINYeiR27wF5cZhgyUOXAohklQxsDHuM-sm21-GU=w3360-h1682-rw" width="170">
### [Demo video](https://www.youtube.com/watch?v=g-7cfe1aU_g)

The mobile application was developed using Android, using some third-party libraries like Retrofit and MPAndroidChart. It also uses Push Notifications to alert the users about some relevant situations.

Main features:
* Provides real time air quality state index and the variation during the previous 24h
* Provides real time measurements for multiple pollutants and the variation during the previous 24h
* Allows the detection of malfunctioning equipment, dangerous levels of a certain pollutant, etc, through Push Notifications

The android app code is available [here](https://github.com/ricardomar03/labqar-android-app).

