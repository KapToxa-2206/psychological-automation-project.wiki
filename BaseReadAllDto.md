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
`
    @Get()
    @HttpCode(HttpStatus.OK)
    async getUsers(
      @Query() readAllDto: BaseReadAllDto,
    ): Promise<User[]> {
      return this.userService.readAll(readAllDto);
    }
`
> 