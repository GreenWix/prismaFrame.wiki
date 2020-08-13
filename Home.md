# prismaFrame

## Зачем?
Для [Личного Кабинета GreenWix](https://account.greenwix.fun) необходимо было реализовать API. Для этого я создал фреймворк prismaFrame. Изначально он был с закрытым исходным кодом и работал под apache. Спустя некоторое время, когда размышлял о способах оптимизации API, я узнал о [roadrunner](https://github.com/spiral/roadrunner), благодаря которому PHP не сбрасывает с каждым запросом свое состояние. Я переписал [prismaFrame](https://github.com/GreenWix/prismaFrame) и решил выложить его в открытый доступ. 

## Кто использует?
GreenWix ([Web](https://account.greenwix.fun) и [VK Mini Apps](https://vk.com/app7066204)).

## Термины

**Контроллер** - класс, который содержит методы, относящиеся к одному направлению (например есть AuthController и в нем методы, связанные с авторизацией).

**Supported types (поддерживаемые типы)** - типы данных, которые можно использовать в качестве аргумента метода контроллера (например [UserToken](https://github.com/GreenWix/prismaFrameExample/blob/master/src/user/UserToken.php)).

## Этапы создания своего API
1. Определяем нужные поддерживаемые типы
2. Создаем свои контроллеры
3. Немного безопасности
4. Проверка 