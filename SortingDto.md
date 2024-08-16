### Описание
Класс, описывающий параметры сортировки получаемых данных. Содержит 2 поля: column - название столбца, direction - направление сортировки.
### Свойства
* column: string;
> Валидация: IsNotEmpty, IsString
* direction: 'DESC' | 'ASC'
> Валидация: IsNotEmpty, IsString, IsIn(['DESC', 'ASC'])