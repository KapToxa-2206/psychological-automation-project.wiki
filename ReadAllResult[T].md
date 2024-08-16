### Описание
[Generic](https://www.typescriptlang.org/docs/handbook/2/generics.html) тип, описывающий формат результата, возвращающего несколько записей. Содержит следующие поля: entities - массив полученных записей, meta - объект, содержащий данные о пагинации результата. Содержит поля: page - текущая страница, entitiesCount - количество записей в текущей странице, maxPage - общее количество страниц.
### Свойства
* meta: Object;
* * page: number;
* * entitiesCount: number;
* * maxPage: number;
* entities: T[], где T - тип, переданный в generic;
 