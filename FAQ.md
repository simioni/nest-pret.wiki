Here is some reasoing behind the decisions on this project.

* **Why not use the NestJS Swagger CLI Plugin to auto annotate all properties in schemas with `@ApiProperty`?**

  Because we can't hide them later. The `@ApiHideProperty` decorator is very limited and only works on very simple DTOs. It does not work when mixed with other decorators.
  
  https://github.com/nestjs/swagger/issues/493

* ****