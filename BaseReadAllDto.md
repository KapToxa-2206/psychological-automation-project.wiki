### Описание
Базовый класс, описывающий параметры получения нескольких записей. Содержит 2 поля: pagination - описывает пагинацию записей, sorting - описывает сортировку данных.
### Свойства
* pagination?: [PaginationDto](https://github.com/TsarAnton/psychological-automation-project/wiki/PaginationDto);
> Валидация: IsOptional, IsObject, ValidateNested, Type(() => PaginationDto)
* sorting?: [SortingDto](https://github.com/TsarAnton/psychological-automation-project/wiki/SortingDto);
> Валидация: IsOptional, IsObject, ValidateNested, Type(() => SortingDto);
### Пример
* Использование BaseReadAllDto в query parameters
> 
    @Get()
    @HttpCode(HttpStatus.OK)
    async getUsers(
      @Query() readAllDto: BaseReadAllDto,
    ): Promise<User[]> {
      return this.userService.readAll(readAllDto);
    }
> 
* URL строка с запросом с пагинацией
> 
    http://localhost:3000/users?pagination[page]=2&pagination[size]=20
>
* URL строка с запросом с сортировкой
> 
    http://localhost:3000/computers?sorting[column]=computer.id&sorting[direction]=ASC
> 
* URL строка с пагинацией и с сортировкой
> 
    http://localhost:3000/computers?sorting[column]=computer.id&sorting[direction]=ASC&pagination[page]=2&pagination[size]=20
> 
* URL строка с неверной пагинацией и сортировкой
> 
    http://localhost:3000/computers?sorting[column]=computer.id&sorting[direction]=ABC&pagination[page]=2&pagination[size]=300
> 
* HTTP Bad Request error
> 
    {
        "statusCode": 400,
        "message": [
            "pagination.size must not be greater than 50",
            "sorting.direction must be one of the following values: DESC, ASC"
        ],
        "error": "Bad Request"
    }
> 