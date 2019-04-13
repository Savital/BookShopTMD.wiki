# Архитектура веб-приложения

## Используемый паттерн
Django - это фреймворк для создания веб-приложений с помощью языка программирования Python.

Фреймворк Django реализует архитектурный паттерн Model-View-Template или сокращенно MVT, который по факту является модификацией распростаненного в веб-программировании паттерна MVC.

В основе программы лежит схема разделения данных приложения, пользовательского интерфейса и управляющей логики на три отдельных компонента MVC:
* Model - предоставляет данные и методы работы с ними, то есть запросы в базу данных, не зависит от представления и не знает какие данные необходимо визуализировать, не зависит от контролеера, то есть не имеет точек взаимодействия с пользователем. Фактически просто предоставляет доступ к данным и управлению ими.
* View - отвечает за получение необходимых данных модели и отправляет их пользователю. Не обрабатывает введенные данные. Может влиять на состояние модели.
* Controller - обеспечивает связи между пользователем и системой. Контролирует и направляет данные от пользоватлея к системе и наоборот. Использует модель и представление для реализации необходимых действий.

![Архитектура джанго-приложения](https://github.com/Savital/BookShopTMD/blob/master/wiki-source/architecture.png)

## ER-диаграмма

![ER](https://github.com/Savital/BookShopTMD/blob/master/wiki-source/er.jpg)

## USE-case диаграммы

![USE1](https://github.com/Savital/BookShopTMD/blob/master/wiki-source/1a.jpg)

![USE2](https://github.com/Savital/BookShopTMD/blob/master/wiki-source/1b.jpg)

![USE3](https://github.com/Savital/BookShopTMD/blob/master/wiki-source/1c.jpg)

![USE4](https://github.com/Savital/BookShopTMD/blob/master/wiki-source/3a.jpg)

![USE5](https://github.com/Savital/BookShopTMD/blob/master/wiki-source/3b.jpg)
