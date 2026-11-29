# Ropa – Consumo de Fake Store API con Spring Boot

Aplicación web hecha con Spring Boot que lee los productos del endpoint
`https://fakestoreapi.com/products` y los muestra en un reporte HTML con la
cantidad de productos y la suma total de precios.

**Práctica FakeStore API – Programación y Plataformas Web**
Universidad Politécnica Salesiana

## Tecnologías

- Java 17
- Spring Boot 4.2.0 (Maven, empaquetado WAR)
- Spring Web, Spring Boot DevTools, Thymeleaf
- Bootstrap 5 (vía jsDelivr)

## Estructura

```
com.productos.ropa
├── controller   ProductoApiController
├── service      FakeStoreService
└── dto          ProductoApiDTO
src/main/resources/templates/reporte-api.html
```

## Cómo ejecutar

1. Clonar o descargar el proyecto (fuera de la carpeta `webapps` de Tomcat).
2. Abrirlo en VS Code, IntelliJ o Eclipse.
3. Ejecutar la clase `RopaApplication`
   (o `./mvnw spring-boot:run` en la terminal).
4. Abrir en el navegador:

```
http://localhost:8080/reportes/reporte-api
```

> Si el puerto 8080 está ocupado, agrega `server.port=8081` en
> `src/main/resources/application.properties`.

## Resultado

Una tabla con ID, imagen, título, descripción, categoría y precio de los
20 productos, el contador de registros y la suma total del catálogo.
