## Зачем? 🧐
Для [Личного Кабинета GreenWix](https://account.greenwix.fun) необходимо было реализовать API. Для этого я создал фреймворк prismaFrame. Изначально он был с закрытым исходным кодом и работал под apache. Спустя некоторое время, когда размышлял о способах оптимизации API, я узнал о [roadrunner](https://github.com/spiral/roadrunner), благодаря которому PHP не сбрасывает с каждым запросом свое состояние. Я переписал [prismaFrame](https://github.com/GreenWix/prismaFrame) и выложил его в открытый доступ. 

## Кто использует? 🔧
GreenWix ([Web](https://account.greenwix.fun) и [VK Mini Apps](https://vk.com/app7066204)).

## Термины 📄

**Controller (Контроллер)** - класс, который содержит методы, относящиеся к одному направлению (например есть AuthController и в нем методы, связанные с авторизацией).

**Supported types (Поддерживаемые типы)** - типы данных, которые можно использовать в качестве аргумента метода контроллера (например [UserToken](https://github.com/GreenWix/prismaFrameExample/blob/master/src/user/UserToken.php)).

## Этапы создания своего API на базе prismaFrame 📅
1. [Определяем нужные поддерживаемые типы](https://github.com/GreenWix/prismaFrame/wiki/1.-%D0%9E%D0%BF%D1%80%D0%B5%D0%B4%D0%B5%D0%BB%D1%8F%D0%B5%D0%BC-%D0%BD%D1%83%D0%B6%D0%BD%D1%8B%D0%B5-%D0%BF%D0%BE%D0%B4%D0%B4%D0%B5%D1%80%D0%B6%D0%B8%D0%B2%D0%B0%D0%B5%D0%BC%D1%8B%D0%B5-%D1%82%D0%B8%D0%BF%D1%8B)
2. [Создаем свои контроллеры](https://github.com/GreenWix/prismaFrame/wiki/2.-%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%B5%D0%BC-%D1%81%D0%B2%D0%BE%D0%B8-%D0%BA%D0%BE%D0%BD%D1%82%D1%80%D0%BE%D0%BB%D0%BB%D0%B5%D1%80%D1%8B)
3. [Немного безопасности](https://github.com/GreenWix/prismaFrame/wiki/3.-%D0%9D%D0%B5%D0%BC%D0%BD%D0%BE%D0%B3%D0%BE-%D0%B1%D0%B5%D0%B7%D0%BE%D0%BF%D0%B0%D1%81%D0%BD%D0%BE%D1%81%D1%82%D0%B8)
4. [Проверка](https://github.com/GreenWix/prismaFrame/wiki/4.-%D0%9F%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%BA%D0%B0)