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
`
@Injectable()
export class PrikolService extends BaseService  {
	constructor(
        protected dataSource: DataSource,
    ) {
        super(dataSource);
    }

	async doSomething(
        id: number,
        options: ITransactionOptions = {},
    ): Promise<Computer> {
        return this.execInTransaction<Computer>(async queryRunner => {
            let newComputer = new Computer();
            newComputer.name = "sissy2";
            newComputer.ipAddress = "sissy2";
            newComputer.macAddress = "sissy2";

            if (!options.queryRunner) {
				await queryRunner.commitTransaction();
			}
            
            return await queryRunner.manager.save(Computer, newComputer);
        }, options);
    }

    async

    async createUser(
        createUserDto: CreateUserDto,
        options: ITransactionOptions = {},
    ): Promise<User> {
        return this.execInTransaction<User>(async queryRunner => {
            return await queryRunner.manager.save(User, CreateUserDto);
        }, options);
    }
}
`