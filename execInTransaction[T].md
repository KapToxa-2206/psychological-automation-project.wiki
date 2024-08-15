### Описание
[Generic](https://www.typescriptlang.org/docs/handbook/2/generics.html) метод, использующийся для выполнения переданной первым параметром [функции](https://github.com/TsarAnton/psychological-automation-project/wiki/ServiceMethod%5BT%5D) method в транзакции, переданной вторым [параметром](https://github.com/TsarAnton/psychological-automation-project/wiki/ITransactionOptions) options. 
***
Если второй параметр не передан, то данный метод создает новую транзакцию, в которой будет выполнена функция method. При возникновении ошибки транзакция отменяется (rollback), иначе транзакция подтверждается (commit).
***
Если Если второй параметр передан, то method выполняется в переданной транзакции queryRunner. В случае возникновения ошибки транзакция отменяется (rollback), если ошибки не возникло, то транзакция не подтверждается, т.к. это сделает метод, который передал транзакцию в наш метод.
### Параметры
* method: [ServiceMethod\<T\>](https://github.com/TsarAnton/psychological-automation-project/wiki/ServiceMethod%5BT%5D);
* options: [ITransactionOptions](https://github.com/TsarAnton/psychological-automation-project/wiki/ITransactionOptions);
### Возвращаемое значение
* Promise<T>, где T - переданный в [generic](https://www.typescriptlang.org/docs/handbook/2/generics.html) тип данных;