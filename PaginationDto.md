### Описание
Класс, описывающий параметры пагинации получаемых данных. Содержит 2 поля: page - номер страницы, size - размер страницы.
### Свойства
* page: number;
> Валидация: IsNotEmpty, IsInt, Min(0), Type(() => Number)
* size: number
> Валидация: IsNotEmpty, IsInt, Min(1), Max(50), Type(() => Number)
### Пример
* Использование PaginationDto в query parameters
> 
    @Get()
    @HttpCode(HttpStatus.OK)
    async getUsers(
      @Query() paginationDto: PaginationDto,
    ): Promise<User[]> {
      return this.userService.readAll(paginationDto);
    }
> 
* URL строка с запросом
> 
    http://localhost:3000/users?pagination[page]=2&pagination[size]=20
> 
* URL строка с неверной пагинацией
> 
    http://localhost:3000/computers?pagination[size]=100&pagination[page]=2
> 
* HTTP BadRequest error
> 
    {
        "statusCode": 400,
        "message": [
            "pagination.size must not be greater than 50"
        ],
        "error": "Bad Request"
    }
> 