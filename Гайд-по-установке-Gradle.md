Установка на Windows

Заходим на официальный  [сайт Gradle](https://gradle.org/releases/)

На странице в разделе v7.4.x нажимаем Download Binary-only. 

![image](https://user-images.githubusercontent.com/106319469/182028708-bf39aa5a-ba89-472e-9d76-9a4653e28a52.png)


Теперь нужно на диске C:\ создать папку «Gradle» и распаковать в неё содержимое из скачанного gradle-7.4.x архива
![image](https://user-images.githubusercontent.com/106319469/182028929-ab632ee2-6769-4a2a-a77b-d7486a6e6eae.png)

Далее, нужно прописать переменные среды. Процесс описан в [гайде по установке Java](https://github.com/Exercises123/qa-krotov-intro/wiki/%D0%93%D0%B0%D0%B9%D0%B4-%D0%BF%D0%BE-%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B5-Java(JDK)), за исключением естественных отличий:

После того, как мы открыли окно "переменные среды", в разделе "Системные переменные" нужно найти переменную Path, нажать на нее и нажать "Изменить"
![image](https://user-images.githubusercontent.com/106319469/182029182-af14b8dd-92db-49c2-b19d-a0a1c29e6f6f.png)

В окне "Изменить переменную Среды" нажать кнопку "Создать", далее, в появившейся новой строке ввести путь к папке-бинарнику C:\Gradle\bin
![image](https://user-images.githubusercontent.com/106319469/182029310-4cf4ba26-de76-4a4f-8e1a-0bf85b2dde6d.png)

Закрываем настройки переменных среды, предварительно не забыв нажать "ок" в каждом окне.
