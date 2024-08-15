### Описание
[Generic](https://www.typescriptlang.org/docs/handbook/2/generics.html) метод, использующийся для выполнения переданной первым параметром [функции](https://github.com/TsarAnton/psychological-automation-project/wiki/ControllerMethod%5BT%5D) method в новой транзакции. При возникновении ошибки транзакция отменяется (rallback), иначе подтверждается (commit).
### Параметры
* method: [ControllerMethod\<T\>](https://github.com/TsarAnton/psychological-automation-project/wiki/ControllerMethod%5BT%5D);
### Возвращаемое значение
* Promise\<T\>, где T - переданный в [generic](https://www.typescriptlang.org/docs/handbook/2/generics.html) тип данных;
### Пример
* Создание двух пользователей в одной транзакции
> 
    @Post()
    @HttpCode(HttpStatus.OK)
    async createTwoUsers(
      @Body() createTwoUsersDto: CreateTwoUsersDto,
    ): Promise<Computer> {
      return this.execInTransaction<void>(async queryRunner => {
        const { createuserDto1, createuserDto2 } = createTwoUsersDto;
        await this.userService.createUser(createUserDto1, { queryRunner });
        await this.userService.createUser(createUserDto2, { queryRunner });
      });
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
    @Post()
    @HttpCode(HttpStatus.OK)
    async createTwousers(
      @Body() createTwoUsersDto: CreateTwoUsersDto,
    ): Promise<Computer> {
      return this.execInTransaction<void>(async queryRunner => {
        const { createuserDto1, createuserDto2 } = createTwoUsersDto;
        await this.userService.createUser(createUserDto1, { queryRunner });
        throw new BadRequestException();
        await this.userService.createUser(createUserDto2, { queryRunner });
      });
    }
> 
* SQL
> 
    START TRANSACTION
    INSERT INTO users VALUES (1, "login1", "password1");
    RALLBACK TRANSACTION
> 