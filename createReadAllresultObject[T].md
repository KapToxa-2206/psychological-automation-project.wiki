### Описание
[Generic](https://www.typescriptlang.org/docs/handbook/2/generics.html) функция, создающая объект типа [ReadAllResult\<T\>](https://github.com/TsarAnton/psychological-automation-project/wiki/ReadAllResult%5BT%5D). В качестве параметров передаются: options - описание сортировки и пагинации записей, count - количество всех записей, entitites - сами записи.
### Параметры
* options: [IBaseReadAllOptions](https://github.com/TsarAnton/psychological-automation-project/wiki/IBaseReadAllOptions);
* count: number;
* entities: T[], где T - переданный тип данных;
### Возвращаемый результат
* [ReadAllResult\<T\>](https://github.com/TsarAnton/psychological-automation-project/wiki/ReadAllResult%5BT%5D);