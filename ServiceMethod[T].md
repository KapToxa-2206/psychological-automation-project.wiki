### Описание
Тип, описывающий [generic](https://www.typescriptlang.org/docs/handbook/2/generics.html) функцию, которая принимает один параметр: queryRunner - транзакция, в которой будет выполнено тело функции.
### Параметры
* queryRunner: [QueryRunner](https://orkhan.gitbook.io/typeorm/docs/query-runner);
### Возвращаемое значение
* Promise\<T\>, где T - переданный в [generic](https://www.typescriptlang.org/docs/handbook/2/generics.html) функцию тип данных.
### Пример
* Пример функции типа ServiceMethod\<User\>
>
    async findUser(
        queryRunner: QueryRunner,
    ): Promise<User> {
        return queryRunner.manager.findOneBy(User, {
            id: 1,
        });
    }
> 
* Использование функции findUser в качестве первого параметра метода [execInTransaction\<User\>](https://github.com/TsarAnton/psychological-automation-project/wiki/execInTransaction%5BT%5D-(BaseService))
> 
    async findUserInTransaction(
        options: ITransactionOptions = {},
    ): Promise<User> {
        return this.execInTransaction<User>(this.findUser, options);
    }
> 