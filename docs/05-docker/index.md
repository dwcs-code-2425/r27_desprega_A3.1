
# 5. Despregamento da aplicación con Docker

Docker permite executar aplicacións e servizos en contedores illados, facilitando a súa instalación, configuración e despregamento.

Na nosa práctica utilizaremos dous contedores: un para executar Apache Tomcat e outro para executar MySQL.

## 5.1. Conceptos básicos de Docker

Antes de realizar o despregamento, debemos coñecer tres conceptos fundamentais:

- **Imaxe:** modelo a partir do cal se crea un contedor.
- **Contedor:** instancia en execución dunha imaxe.
- **Rede Docker:** permite que os contedores se comuniquen entre si.

Na práctica utilizaremos unha rede propia para conectar Tomcat e MySQL.

## 5.2. Arquitectura da nosa contorna

A contorna estará formada polos seguintes elementos:

| Elemento | Nome | Función |
|---|---|---|
| Contedor Tomcat | `tomcat-daw-alumno` | Executa a aplicación Java. |
| Contedor MySQL | `mysql-productos` | Executa o servidor de bases de datos. |
| Rede Docker | `red-productos` | Permite a comunicación entre os contedores. |
| Base de datos | `inventario_db` | Almacena os produtos. |

A arquitectura será a seguinte:

```text
              NAVEGADOR
                  |
                  | HTTP :8080
                  v
       +----------------------+
       | tomcat-daw-alumno    |
       |                      |
       | Apache Tomcat        |
       | inventario-web.war   |
       +----------------------+
                  |
                  | JDBC :3306
                  |
          red-productos
                  |
                  v
       +----------------------+
       | mysql-productos      |
       |                      |
       | Servidor MySQL       |
       | inventario_db        |
       +----------------------+
```

## 5.3. Comunicación entre os contedores

Os dous contedores están conectados á rede Docker `red-productos`.

Isto permite que Tomcat se comunique con MySQL utilizando o nome do contedor como nome de servidor.

A aplicación debe utilizar unha URL JDBC equivalente a:

```text
jdbc:mysql://mysql-productos:3306/inventario_db
```

Nesta URL:

- `mysql-productos` é o nome do contedor MySQL.
- `3306` é o porto interno de MySQL.
- `inventario_db` é o nome da base de datos.

**Importante:** cando Tomcat se comunica con MySQL desde outro contedor da mesma rede Docker, debe utilizar o porto interno `3306`, non o porto publicado no equipo anfitrión.

## 5.4. Portos publicados

Para poder acceder aos servizos desde o equipo anfitrión, podemos publicar os seus portos.

No noso entorno utilizaremos:

| Servizo | Porto no equipo anfitrión | Porto no contedor |
|---|---:|---:|
| Tomcat | 8080 | 8080 |
| MySQL | 3316 | 3306 |

A publicación dos portos permite:

- Acceder á aplicación web desde o navegador mediante `http://localhost:8080/inventario-web/`.
- Acceder ao servidor MySQL desde o equipo anfitrión utilizando o porto `3316`.

A comunicación entre Tomcat e MySQL segue utilizando o porto interno `3306`.

## 5.5. Comprobación dos contedores

Podemos consultar os contedores en execución mediante:

```bash
docker ps
```

Para consultar as redes Docker:

```bash
docker network ls
```

Para comprobar a configuración da rede:

```bash
docker network inspect red-productos
```

Estas ordes permiten verificar que os servizos están en execución e conectados á rede esperada.

## 5.6. Consulta dos rexistros dos contedores

Docker permite consultar os rexistros dos servizos mediante o comando `docker logs`.

Para consultar os rexistros de MySQL:

```bash
docker logs --tail 100 mysql-productos
```

Para consultar os rexistros de Tomcat:

```bash
docker logs --tail 200 tomcat-daw-alumno
```

Os rexistros son especialmente útiles para detectar problemas durante o inicio dos servizos.

