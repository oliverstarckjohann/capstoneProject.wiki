# Welcome to my capstoneProject wiki!
This app is my capstone Project @neuefische Web Developer bootcamp.

## Whats the purpose of this app?
The app shows you what you can wear by using the actual weather datas.

## What about the structure?
The app is using a tiny mysql-database as backend. A small raspberry machine is handling the cron-jobs which
fetches the data via php-script every 2 hours from openweather.org, and stores it to the database.
The database has 2 tables, one for the weather datas and the "dresscode" (a value to choose the dresses matching to the weather conditions) an e wardrobe, where the images (path) of dresses are stored in, having all an index and als a "dresscode". 
 
## Here an overview about the structure, the data and the elements:

![](https://oliver-starckjohann.de/capstone/WhatToDressToday_structure.png)



This was a first, handdrawn wireframe:

![](https://oliver-starckjohann.de/capstone/wireframe_dress_up_app.jpeg)
