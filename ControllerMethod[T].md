### Описание
Тип, описывающий [generic](https://www.typescriptlang.org/docs/handbook/2/generics.html) функцию, которая принимает один параметр: queryRunner - транзакция, в которой будет выполнено тело функции.
### Параметры
* queryRunner: [QueryRunner](https://orkhan.gitbook.io/typeorm/docs/query-runner);
### Возвращаемое значение
* Promise\<T\>, где T - переданный в [generic](https://www.typescriptlang.org/docs/handbook/2/generics.html) функцию тип данных.
### Пример
* Пример функции типа ControllerMethod\<User\>
>
    @Get()
    @HttpCode(HttpStatus.OK)
    async getUser(): Promise<User> {
      return await this.userService.findUser();
    }
> 
* Использование функции getUser в качестве параметра метода [execInTransaction\<User\>](https://github.com/TsarAnton/psychological-automation-project/wiki/execInTransaction%5BT%5D-(BaseController))
> 
    @Get()
    @HttpCode(HttpStatus.OK)
    async getUserInTransaction(): Promise<User> {
      return this.execInTransaction<User>(this.getUser);
    }
> 