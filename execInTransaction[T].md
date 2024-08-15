### Описание
[Generic](https://www.typescriptlang.org/docs/handbook/2/generics.html) метод, использующийся для выполнения переданной первым параметром [функции](https://github.com/TsarAnton/psychological-automation-project/wiki/ServiceMethod%5BT%5D) method в транзакции, переданной вторым [параметром](https://github.com/TsarAnton/psychological-automation-project/wiki/ITransactionOptions) options. 
***
Если второй параметр не передан, то данный метод создает новую транзакцию, в которой будет выполнена функция method. При возникновении ошибки транзакция отменяется (rollback), иначе транзакция подтверждается (commit).
***
Если второй параметр передан, то method выполняется в переданной транзакции. В случае возникновения ошибки транзакция отменяется (rollback), если ошибки не возникло, то транзакция все равно не подтверждается, т.к. это сделает метод, который передал вызвал наш метод и передал в него транзакцию.
### Параметры
* method: [ServiceMethod\<T\>](https://github.com/TsarAnton/psychological-automation-project/wiki/ServiceMethod%5BT%5D);
* options: [ITransactionOptions](https://github.com/TsarAnton/psychological-automation-project/wiki/ITransactionOptions);
### Возвращаемое значение
* Promise\<T\>, где T - переданный в [generic](https://www.typescriptlang.org/docs/handbook/2/generics.html) тип данных;
### Пример
* Создание одного пользователя в отдельной транзакции
> 
    async createUser(
        createUserDto: CreateUserDto,
        options: ITransactionOptions = {},
    ): Promise<User> {
        return this.execInTransaction<User>(async queryRunner => {
            return await queryRunner.manager.save(User, CreateUserDto);
        }, options);
    }
> 
* SQL
> 
    START TRANSACTION
    INSERT INTO users VALUES (1, "login", "password");
    COMMIT TRANSACTION 
> 
* Создание двух пользователей в одной транзакции
> 
    async createTwoUsers(
        createUserDto1: CreateUserDto,
        createUserDto2: CreateUserDto,
        options: ITransactionOptions = {},
    ): Promise<void> {
        return this.execInTransaction<void>(async queryRunner => {
            await this.createUser(createUserDto1, { queryRunner });
            await this.createUser(createUserDto2, { queryRunner });
        }, options);
    }
> 
* SQL
> 
    START TRANSACTION
    INSERT INTO users VALUES (1, "login1", "password1");
    INSERT INTO users VALUES (1, "login2", "password2");
    COMMIT TRANSACTION 
> 
* Выполнение транзакции с ошибкой
> 
    async createTwoUsers(
        createUserDto1: CreateUserDto,
        createUserDto2: CreateUserDto,
        options: ITransactionOptions = {},
    ): Promise<void> {
        return this.execInTransaction<void>(async queryRunner => {
            await this.createUser(createUserDto1, { queryRunner });
            throw new BadRequestException();
            await this.createUser(createUserDto2, { queryRunner });
        }, options);
    }
> 
* SQL
> 
    START TRANSACTION
    INSERT INTO users VALUES (1, "login1", "password1");
    RALLBACK TRANSACTION
> 