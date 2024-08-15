### Описание
[Generic](https://www.typescriptlang.org/docs/handbook/2/generics.html) метод, использующийся для выполнения переданной первым параметром [функции](https://github.com/TsarAnton/psychological-automation-project/wiki/ControllerMethod%5BT%5D) method в новой транзакции. При возникновении ошибки транзакция отменяется (rallback), иначе подтверждается (commit).
### Параметры
* method: [ControllerMethod\<T\>](https://github.com/TsarAnton/psychological-automation-project/wiki/ControllerMethod%5BT%5D);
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
    INSERT INTO users VALUES (2, "login2", "password2");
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