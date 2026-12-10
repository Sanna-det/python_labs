## Отчет по лабораторной работе №9
## CSV-хранилище студентов

В group.py реализованы функции для создания и чтения CSV-хранилища, добавления, вывода, поиска, обновления и удаления студентов. Записи валидируются по модели Student из ЛР8; повторное ФИО добавить нельзя.


В cli_students.py доступны команды add, list, find, update, remove и stats.

### Проверка работы

Команды запускались из корня репозитория. Хранилище: data/lab09/students.csv.



### Добавление студентов


```
python -m src.lab09.cli_students add --fio "Иванов Иван Иванович" --birthdate "2007-10-10" --group "БИВТ-26-6-1" --gpa 4.3
python -m src.lab09.cli_students add --fio "Петрова Анна Сергеевна" --birthdate "2006-12-01" --group "БИВТ-26-6-1" --gpa 4.9
python -m src.lab09.cli_students add --fio "Сидоров Дмитрий Олегович" --birthdate "2008-03-22" --group "БИВТ-26-6-2" --gpa 3.8
python -m src.lab09.cli_students add --fio "Козлова Мария Андреевна" --birthdate "2007-05-14" --group "БИВТ-26-6-2" --gpa 4.5
```

<img width="1913" height="420" alt="img01" src="https://github.com/user-attachments/assets/0afb8327-95d4-4d5c-a2b3-b7b236e79d32" />




### Список и сортировка

Проверен вывод списка без сортировки и сортировка по GPA и ФИО.



<img width="585" height="127" alt="img02" src="https://github.com/user-attachments/assets/54231a62-3e2c-454b-bc13-c05e2fc13405" />





<img width="560" height="134" alt="img03" src="https://github.com/user-attachments/assets/9d78a49a-22d7-4007-b4b6-7e576b6dab64" />




<img width="552" height="125" alt="img04" src="https://github.com/user-attachments/assets/f240543a-632a-4d8b-97f9-12f04a75a6a7" />







### Поиск, обновление, удаление и статистика


```
python -m src.lab09.cli_students find --q "иван"
python -m src.lab09.cli_students update --fio "Иванов Иван Иванович" --gpa 4.7
python -m src.lab09.cli_students remove --fio "Сидоров Дмитрий Олегович"
python -m src.lab09.cli_students stats
python -m src.lab09.cli_students list
```


<img width="797" height="601" alt="img05" src="https://github.com/user-attachments/assets/849f8d82-2182-4516-9c21-c71acff3237a" />





### Проверка ошибок

Проверены отклонение GPA вне диапазона от 0 до 5 и запрет повторного добавления студента с уже существующим ФИО.


<img width="1913" height="145" alt="img06" src="https://github.com/user-attachments/assets/a889dc72-5d3e-46fb-9429-2ab1414a7d42" />


## Итоговый students.csv

```
fio,birthdate,group,gpa
Иванов Иван Иванович,2007-10-10,БИВТ-26-6-1,4.7
Петрова Анна Сергеевна,2006-12-01,БИВТ-26-6-1,4.9
Козлова Мария Андреевна,2007-05-14,БИВТ-26-6-2,4.5
```

