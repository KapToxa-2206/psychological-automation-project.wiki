### Описание
Класс, описывающий параметры сортировки получаемых данных. Содержит 2 поля: column - название столбца, direction - направление сортировки.
### Свойства
* column: string;
> Валидация: IsNotEmpty, IsString
* direction: 'DESC' | 'ASC'
> Валидация: IsNotEmpty, IsString, IsIn(['DESC', 'ASC'])
### Пример
* Использование SortingDto в query parameters
> 
    @Get()
    @HttpCode(HttpStatus.OK)
    async getUsers(
      @Query() sortingDto: SortingDto,
    ): Promise<User[]> {
      return this.userService.readAll(sortingDto);
    }
> 
* URL строка с запросом
> 
    http://localhost:3000/computers?sorting[column]=computer.id&sorting[direction]=ASC
> 
* Запрос с неверной пагинацией
> 
    http://localhost:3000/computers?sorting[column]=computer.id&sorting[direction]=ABC
> 
* HTTP BadRequest error
> 
    {
        "statusCode": 400,
        "message": [
            "sorting.direction must be one of the following values: DESC, ASC"
        ],
        "error": "Bad Request"
    }
> 