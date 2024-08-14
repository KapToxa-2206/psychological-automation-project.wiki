### Параметры
* method: ServiceMethod<T>;
* options: [ITransactionOptions](https://github.com/TsarAnton/psychological-automation-project/wiki/ITransactionOptions);
### Описание
Если вторым аргументом ничего не передано, то выполняет функцию method в отдельной транзакции. Если в процессе выполнения функции method ошибок не возникло, то транзакция подтверждается (commit), иначе откатывается (rollback). Если в options передан экземпляр класса [QueryRunner](https://orkhan.gitbook.io/typeorm/docs/query-runner), то новая транзакция не создается, а функция method выполняется в переданной транзакции. Если в процессе выполнения функции method возникла ошибка, то переданная транзакция откатывается.
### Пример
