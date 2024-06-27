#### `<string> __dirname`

Nombre del directorio del modulo. Es el mismo valor que `path.dirname(__filename)`.

#### `<string> __filename`

Nombre del modulo, el valor de la variable contiene la dirección completa de la ubicación del modulo. 

#### `[Function: require] function require(<string> id) {} = <any>`

`require(id)` es equivalente a `module.require(id)` 

Función utilizada para importar módulos, json y archivos locales, para el segundo y tercer caso es necesario especificar la ruta relativa, por ejemplo `./`, `./foo`, `./bar/baz`, `../foo`. 

#### `<Object> require.cache` 

Objeto con los módulos previamente cargados en la aplicación

Código para recorrer los módulos en cache:
```
for (let key in require.cache) {
    console.log(require.cache[key]);
}
```
#### `<module> | <undefined> require.main`

El objeto module que es cargado al momento de ejecutar la aplicación.

#### [Function: require.resolve] `function resolve(<string> request[,<Object> options]) { } = <string>`

Esta función permite obtener el path de un modulo en lugar de cargarlo en la aplicación.

Ejemplo de objeto options:
```
let options = {paths: []};
```

#### [Function: require.resolve.paths] `function paths(<string> request) { } = <string[]> | <null>`

Obtiene la lista de direcciones utilizadas durante la resolución del request. El valor null se obtiene al buscar módulos del core de NodeJs como por ejemplo `http` o `fs`.
