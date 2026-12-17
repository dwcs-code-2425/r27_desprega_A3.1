
# 3. Arquitectura MVC e compoñentes da aplicación

A aplicación de inventario utiliza unha organización baseada no patrón MVC (*Modelo-Vista-Controlador*). Este patrón permite separar a interface coa que interactúa o usuario da lóxica que procesa as peticións e do acceso aos datos.

## 3.1. Que é o patrón MVC?

O patrón MVC divide a aplicación en tres partes principais:

- **Modelo:** representa e xestiona os datos e a lóxica relacionada con eles.
- **Vista:** presenta a información ao usuario.
- **Controlador:** recibe as peticións, coordina o seu procesamento e selecciona a resposta.

Esta separación facilita a organización e o mantemento do código.

## 3.2. Compoñentes da aplicación de inventario

Na nosa aplicación identificamos os seguintes compoñentes:

| Compoñente | Función |
|---|---|
| Páxinas JSP | Presentan os formularios e a información dos produtos. |
| `ProductoServlet` | Recibe as peticións HTTP e coordina as operacións. |
| `ProductoDaoJdbc` | Realiza as operacións de acceso aos produtos mediante JDBC. |
| `ConexionBD` | Obtén conexións coa base de datos MySQL. |
| MySQL | Almacena os datos na base de datos `inventario_db`. |

### A vista: JSP

As páxinas JSP constitúen a interface da aplicación.

A través delas, o usuario pode introducir datos, consultar produtos e visualizar os resultados das operacións realizadas.

### O controlador: ProductoServlet

O Servlet recibe as peticións HTTP procedentes do navegador.

Entre as súas funcións están:

- Recoller os parámetros enviados polos formularios.
- Identificar a operación solicitada.
- Chamar aos compoñentes encargados do acceso aos datos.
- Preparar a resposta que se devolverá ao usuario.

### O acceso aos datos: ProductoDaoJdbc

O DAO (*Data Access Object*) encapsula as operacións necesarias para acceder á información almacenada na base de datos.

A clase `ProductoDaoJdbc` utiliza JDBC para realizar operacións como consultar, inserir, modificar ou eliminar produtos.

### A conexión coa base de datos: ConexionBD

A clase `ConexionBD` encárgase de obter unha conexión JDBC con MySQL.

A conexión permite que a aplicación se comunique coa base de datos `inventario_db`.

## 3.3. Percorrido dunha petición

Imos imaxinar que o usuario quere engadir un produto ao inventario.

![Flujo de la petición-respuesa en un contenedor de servlets Apache Tomcat](../images/tomcat_flow.png){ width="700" }

O proceso xeral é o seguinte:

1. O usuario introduce os datos nun formulario JSP.
2. O formulario envía unha petición HTTP ao `ProductoServlet`.
3. O Servlet recolle os datos e solicita a operación ao `ProductoDaoJdbc`.
4. O DAO utiliza `ConexionBD` para obter unha conexión JDBC.
5. A aplicación executa a operación na base de datos MySQL.
6. O resultado devólvese ao Servlet.
7. O Servlet prepara a resposta e a vista JSP presenta o resultado ao usuario.

## 3.4. Esquema do funcionamento

```text
              USUARIO
                 |
                 v
          FORMULARIO JSP
                 |
                 | Petición HTTP
                 v
          ProductoServlet
             CONTROLADOR
                 |
                 v
          ProductoDaoJdbc
           ACCESO A DATOS
                 |
                 v
             ConexionBD
              JDBC
                 |
                 v
              MySQL
           inventario_db
```



## 3.5. Por que é importante esta separación?

Separar a interface, o control das peticións e o acceso aos datos ofrece varias vantaxes:

- Facilita a comprensión do funcionamento da aplicación.
- Permite modificar unha parte sen ter que cambiar necesariamente as demais.
- Favorece a reutilización do código.
- Facilita a localización de erros.

