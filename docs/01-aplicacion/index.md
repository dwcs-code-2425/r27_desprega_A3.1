
# 1. Coñecemento da aplicación

Antes de realizar o despregamento, imos coñecer a aplicación web que utilizaremos durante a unidade.

Traballaremos cunha aplicación de inventario de produtos desenvolvida con tecnoloxías Java. A aplicación permite consultar, engadir, modificar e eliminar produtos almacenados nunha base de datos.

## 1.1. Tecnoloxías utilizadas

Na aplicación intervén un conxunto de tecnoloxías que colaboran entre si:

| Tecnoloxía | Función |
|---|---|
| Java | Linguaxe de programación da aplicación. |
| JSP e Servlets | Tecnoloxías empregadas para desenvolver a aplicación web. |
| Maven | Xestión do proxecto e construción do ficheiro WAR. |
| Apache Tomcat | Servidor de aplicacións que executa a aplicación web. |
| MySQL | Sistema de xestión da base de datos. |
| Docker | Plataforma para executar os servizos en contedores. |

## 1.2. Compoñentes do entorno

Para realizar o despregamento utilizaremos dous contedores Docker:

- **Contedor Tomcat:** executa a aplicación web Java.
- **Contedor MySQL:** almacena a información dos produtos na base de datos `inventario_db`.

Ambos os contedores estarán conectados mediante unha rede Docker chamada `red-productos`.

## 1.3. Como se comunican os compoñentes?

O funcionamento xeral é o seguinte:

1. O usuario accede á aplicación desde o navegador.
2. A petición chega ao servidor Apache Tomcat.
3. Tomcat executa o código da aplicación web.
4. Cando é necesario consultar ou modificar información, a aplicación establece unha conexión JDBC con MySQL.
5. MySQL procesa a operación e devolve os resultados.
6. A aplicación prepara a resposta que recibe o navegador.

## 1.4. Esquema do despregamento

```text
              USUARIO
                 |
                 v
             NAVEGADOR
                 |
                 | HTTP (8080)
                 v
       +----------------------+
       | CONTEDOR TOMCAT      |
       |                      |
       | Aplicación web Java  |
       | inventario-web.war   |
       +----------------------+
                 |
                 | JDBC (3306)
                 |
          REDE DOCKER
          red-productos
                 |
                 v
       +----------------------+
       | CONTEDOR MYSQL       |
       |                      |
       | Base de datos        |
       | inventario_db        |
       +----------------------+
```

## 1.5. Acceso á aplicación

Unha vez realizado correctamente o despregamento, poderemos acceder á aplicación desde o navegador mediante o enderezo:

`http://localhost:8080/inventario-web/`

O porto 8080 permite acceder a Tomcat desde o equipo anfitrión. A comunicación entre Tomcat e MySQL realízase a través da rede Docker, utilizando o porto interno 3306 de MySQL.
