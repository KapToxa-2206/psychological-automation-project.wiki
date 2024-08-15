### Описание
[Generic](https://www.typescriptlang.org/docs/handbook/2/generics.html) метод, использующийся для выполнения переданной первым параметром [функции](https://github.com/TsarAnton/psychological-automation-project/wiki/ServiceMethod%5BT%5D) в транзакции, переданной вторым [параметром](https://github.com/TsarAnton/psychological-automation-project/wiki/ITransactionOptions). Если второй параметр не передан, то функция выполняется в новой транзакции.
### Параметры
* method: [ServiceMethod\<T\>](https://github.com/TsarAnton/psychological-automation-project/wiki/ServiceMethod%5BT%5D);
* options: [ITransactionOptions](https://github.com/TsarAnton/psychological-automation-project/wiki/ITransactionOptions);
### Возвращаемое значение
* Promise<T>, где T - переданный в [generic](https://www.typescriptlang.org/docs/handbook/2/generics.html) тип данных;
### Пример
* Метод, создающий сущность типа User.
`async createUser(
        createUserDto: CreateUserDto,
        options: ITransactionOptions = {},
    ): Promise<User> {
        return this.execInTransaction<User>(async queryRunner => {
            return await queryRunner.manager.save(User, CreateUserDto);
        }, options);
    }`