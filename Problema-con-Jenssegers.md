# Paquete Jenssegers
Para poder correr mongodb en nuestro proyecto necesitamos este paquete de composer, pero aveces ocasiona algunos problemas, en especial cuando tratamos de usarlo en conjunto con **otros** paquetes `como sanctum de laravel`.

### Errores comunes:


## Generacion de Tokens de Sanctum:
Cuando intentamos ejecutar la funcion para crear un token de un modelo, primero debemos asegurarnos que reemplazar la linea:
`**"Illuminate\Database\Eloquent\Model;"**` por 
`**"use Jenssegers\Mongodb\Eloquent\Model;"** `
eso en el caso de un modelo "normal" pero en la mayoria de casos de suele usar los tokens para modelos de usuarios, en este caso Tendriamos que reemplazar esa misma linea por: 
`**"use Jenssegers\Mongodb\Auth\User as Authenticatable;"**, `
ya que esto hara que los tokens se generen segun el paquete Jenssegers y no como laravel lo tiene normalmente, luego tambien es muy importante tener esta otra linea: 
`**"use Laravel\Sanctum\HasApiTokens;"**` , tambien el modelo debe de extender de `Authenticatable` y ya en la construccion del modelo debemos agregar algunos parametros, al final el modelo de nuestro custom usando jenssegers nos deberia quedar asi:



![image](https://github.com/nealsteve95/Proyecto_Integrador_3_C24/assets/129469150/c149cf07-9a79-4747-bebe-d201c6094bda)


