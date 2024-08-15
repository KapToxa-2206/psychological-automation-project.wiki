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
`
protected async execInTransaction<T>(
        method: ControllerMethod<T>
    ): Promise<T> {
		const queryRunner = this.dataSource.createQueryRunner();

		try {
			await queryRunner.connect();
			await queryRunner.startTransaction();

			const result = await method(queryRunner);

			await queryRunner.commitTransaction();

			return result;
		} catch (error) {
			if (queryRunner.isTransactionActive) {
				await queryRunner.rollbackTransaction();
			}

			if (error instanceof HttpException) {
				throw error;
			} else {
				const internalServerError = {
					...new InternalServerErrorException(error.message),
					stack: error.stack,
				};

				throw internalServerError;
			}
		} finally {
			if (queryRunner.isTransactionActive) {
				await queryRunner.release();
			}
		}
	}
`