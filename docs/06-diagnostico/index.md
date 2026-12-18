
# 6. Diagnóstico e resolución de problemas

Durante o despregamento dunha aplicación web poden aparecer problemas que impidan o seu correcto funcionamento.

Por exemplo, podemos atoparnos cunha páxina que mostra un erro HTTP 500 ou cunha mensaxe que indica que non foi posible acceder á base de datos.

En lugar de modificar configuracións ao azar, debemos investigar o que está sucedendo. Para iso, utilizaremos os rexistros ou **logs** dos contedores e realizaremos diferentes comprobacións.

## 6.1. Comprobación inicial do despregamento

Antes de investigar un erro, debemos comprobar que os servizos necesarios están en funcionamento e que poden comunicarse entre si.

### Comprobar o estado dos contedores

Executamos:

```bash
docker ps
```

Debemos comprobar que aparecen os contedores:

- `mysql-productos`
- `tomcat-daw-alumno`

### Comprobar a rede Docker

Executamos:

```bash
docker network inspect red-productos
```

Verificamos que os dous contedores aparecen conectados á mesma rede.

### Comprobar a resolución do nome do contedor MySQL

Desde o contedor Tomcat executamos:

```bash
docker exec tomcat-daw-alumno getent hosts mysql
```

O comando debe devolver a dirección IP asociada ao nome `mysql`.

### Comprobar a comunicación co porto de MySQL

Executamos:

```bash
docker exec tomcat-daw-alumno bash -c "echo > /dev/tcp/mysql/3306"
```

**Comprobar a conexión TCP co servidor MySQL:**

```bash
docker exec tomcat-daw-alumno bash -c "echo > /dev/tcp/mysql/3306"
```

Este comando realiza as seguintes operacións:

- `docker exec tomcat-daw-alumno`: executa unha instrución dentro do contedor Tomcat.
- `bash -c`: indica que Bash debe executar a instrución que aparece entre comiñas.
- `/dev/tcp/mysql/3306`: é un mecanismo de Bash que intenta abrir unha conexión TCP co servidor chamado `mysql`, no porto `3306`.
- `echo >`: intenta escribir na conexión para comprobar se se pode abrir.

**Como interpretar o resultado:**

- Se non aparece ningunha mensaxe de erro, a conexión TCP puido establecerse.
- Se aparece un erro como `Connection refused`, o servidor rexeitou a conexión.
- Se aparece un erro como `Name or service not known`, non se puido resolver o nome `mysql`.

Esta comprobación permite saber se Tomcat pode alcanzar o porto de MySQL, pero non comproba se o usuario e o contrasinal da base de datos son correctos.

Se non aparece ningún erro, a conexión TCP ao porto 3306 foi posible.

Estas comprobacións permiten descartar problemas básicos de execución, rede e comunicación entre contedores. Porén, non garanten que a aplicación poida autenticarse correctamente en MySQL.

## 6.2. Consulta dos logs

Se a aplicación segue fallando, debemos consultar os rexistros dos contedores para localizar a causa.

### Consultar os logs de MySQL

No noso proxecto, o contedor chámase `mysql-productos`.

Para consultar os rexistros:

```bash
docker logs mysql-productos
```

Para mostrar só as últimas 100 liñas:

```bash
docker logs --tail 100 mysql-productos
```

Debemos buscar mensaxes que indiquen:

- Se MySQL se iniciou correctamente.
- Se está preparado para aceptar conexións.
- Se se creou a base de datos.
- Se existen erros de inicialización.
- Se aparecen problemas relacionados con usuarios ou permisos.

Unha mensaxe como `ready for connections` indica que o servidor MySQL está preparado para recibir conexións. Non garante, porén, que as credenciais utilizadas pola aplicación sexan correctas.

### Consultar os logs xerais de Tomcat

No noso proxecto, o contedor chámase `tomcat-daw-alumno`.

Executamos:

```bash
docker logs tomcat-daw-alumno
```

Para consultar as últimas 200 liñas:

```bash
docker logs --tail 200 tomcat-daw-alumno
```

Tamén podemos seguir os rexistros en tempo real:

```bash
docker logs -f tomcat-daw-alumno
```

Estes rexistros permiten detectar problemas durante o arranque do servidor, a carga das aplicacións ou o despregamento dos ficheiros WAR.

### Consultar os ficheiros de log de Tomcat

Ademais dos rexistros que podemos consultar con `docker logs`, Tomcat tamén pode escribir información en diferentes ficheiros.

Na nosa instalación, estes ficheiros atópanse no directorio:

```text
/var/log/tomcat10/
```

Para descubrir que ficheiros existen:

```bash
docker exec tomcat-daw-alumno ls -lah /var/log/tomcat10/
```

Os ficheiros máis importantes son:

**catalina.fecha.log**

Contén mensaxes xerais de Tomcat, como información do servidor e determinados erros durante o seu funcionamento.

**localhost.fecha.log**

Contén mensaxes asociadas ao host virtual `localhost` e ás aplicacións web despregadas. É especialmente útil para localizar excepcións producidas durante a execución dos Servlets e das aplicacións.

**localhost_access_log_fecha.txt**

Rexistra as peticións HTTP que recibe Tomcat. Permite consultar a dirección solicitada, o método HTTP e o código de resposta, por exemplo 200 ou 500.

Este último ficheiro permite saber que petición fallou, aínda que normalmente non explica por si só a causa interna do erro.

### Consultar os erros da aplicación

Se a aplicación se desprega correctamente, pero aparece un erro HTTP 500 ao realizar unha operación, convén consultar o ficheiro `localhost.fecha.log`.

Primeiro identificamos o nome exacto do ficheiro no directorio de logs. Despois podemos consultar as últimas 100 liñas:

```bash
docker exec tomcat-daw-alumno tail -n 100 /var/log/tomcat10/localhost.2026-12-17.log
```

O nome do ficheiro inclúe a data. Debemos substituír o exemplo polo nome que apareza realmente no noso directorio.

Podemos buscar palabras como:

- `SEVERE`: erros importantes.
- `Exception`: excepcións producidas durante a execución.
- `Caused by`: causa dunha excepción.
- `SQLException`: erros relacionados con JDBC ou SQL.
- `Access denied`: rexeitamento de acceso, habitualmente por autenticación ou permisos.

**Consello:** se o erro se produce ao realizar unha operación, deixa aberta unha terminal mostrando os logs e volve executar esa operación no navegador. Así poderás observar as mensaxes que aparecen xusto cando se produce o fallo.

### Coñecer a configuración dos logs de Tomcat

Tomcat utiliza JULI, unha implementación de rexistro baseada en Java Util Logging.

A configuración principal atópase no ficheiro:

```text
/etc/tomcat10/logging.properties
```

Podemos consultar o seu contido executando:

```bash
docker exec tomcat-daw-alumno cat /etc/tomcat10/logging.properties
```

??? note "Ver o contido do arquivo logging.properties"

    ```properties
    handlers = 1catalina.org.apache.juli.AsyncFileHandler, 2localhost.org.apache.juli.AsyncFileHandler, java.util.logging.ConsoleHandler

    .handlers = 1catalina.org.apache.juli.AsyncFileHandler, java.util.logging.ConsoleHandler

    1catalina.org.apache.juli.AsyncFileHandler.level = FINE
    1catalina.org.apache.juli.AsyncFileHandler.directory = ${catalina.base}/logs
    1catalina.org.apache.juli.AsyncFileHandler.prefix = catalina.
    1catalina.org.apache.juli.AsyncFileHandler.maxDays = 90

    2localhost.org.apache.juli.AsyncFileHandler.level = FINE
    2localhost.org.apache.juli.AsyncFileHandler.directory = ${catalina.base}/logs
    2localhost.org.apache.juli.AsyncFileHandler.prefix = localhost.
    2localhost.org.apache.juli.AsyncFileHandler.maxDays = 90

    java.util.logging.ConsoleHandler.level = FINE
    java.util.logging.ConsoleHandler.formatter = org.apache.juli.SystemdFormatter

    org.apache.catalina.core.ContainerBase.[Catalina].[localhost].level = INFO
    org.apache.catalina.core.ContainerBase.[Catalina].[localhost].handlers = 2localhost.org.apache.juli.AsyncFileHandler
    ```

Neste ficheiro defínense os rexistradores, os destinos das mensaxes e os niveis de detalle.

**Os handlers**

Un *handler* é o compoñente que recibe as mensaxes dos rexistradores e determina onde se envían.

Na nosa configuración aparecen tres:

- `1catalina.org.apache.juli.AsyncFileHandler`: escribe información nos ficheiros de Catalina.
- `2localhost.org.apache.juli.AsyncFileHandler`: escribe información nos ficheiros de localhost.
- `java.util.logging.ConsoleHandler`: envía as mensaxes á consola, que podemos consultar con `docker logs`.

**Os niveis de rexistro**

No ficheiro aparecen configuracións como:

```properties
1catalina.org.apache.juli.AsyncFileHandler.level = FINE
```

Os niveis principais, ordenados de maior a menor gravidade, son:

| Nivel | Significado |
|---|---|
| SEVERE | Erros graves. |
| WARNING | Advertencias. |
| INFO | Información xeral. |
| CONFIG | Información de configuración. |
| FINE | Información detallada de depuración. |
| FINER | Información aínda máis detallada. |
| FINEST | Máximo nivel de detalle. |

O nivel `FINE` permite rexistrar mensaxes máis detalladas que `INFO`. O nivel efectivo tamén depende da configuración do rexistrador que produce a mensaxe.

**Onde se almacenan os ficheiros?**

Na configuración aparece:

```properties
1catalina.org.apache.juli.AsyncFileHandler.directory = ${catalina.base}/logs
1catalina.org.apache.juli.AsyncFileHandler.prefix = catalina.
1catalina.org.apache.juli.AsyncFileHandler.maxDays = 90
```

Estas propiedades indican:

- `directory`: directorio onde se almacenan os rexistros.
- `prefix`: prefixo dos nomes dos ficheiros.
- `maxDays`: número máximo de días de retención dos ficheiros xestionados por ese handler.

Tamén se configuran rexistradores específicos para diferentes compoñentes de Tomcat. Por exemplo:

```properties
org.apache.catalina.core.ContainerBase.[Catalina].[localhost].level = INFO
org.apache.catalina.core.ContainerBase.[Catalina].[localhost].handlers = 2localhost.org.apache.juli.AsyncFileHandler
```

Isto establece un nivel `INFO` e un handler específico para ese rexistrador.

## 6.3. Diagnóstico de erros de conexión coa base de datos

Un dos problemas que podemos atopar ao conectar Tomcat con MySQL é que o servidor rexeite unha conexión.

Por exemplo, podemos atopar no log unha mensaxe como esta:

```text
java.sql.SQLException:
Access denied for user 'inventario_user'@'172.18.0.3'
(using password: YES)
```

Esta mensaxe indica que MySQL rexeitou o acceso do usuario `inventario_user`.

### Interpretar a dirección IP

A dirección que aparece despois da arroba corresponde á orixe da conexión, é dicir, ao equipo ou contedor desde o que se intenta acceder.

No noso exemplo:

- `172.18.0.3`: contedor Tomcat, que inicia a conexión.
- `172.18.0.2`: contedor MySQL, que recibe a conexión.

Polo tanto, se aparece `172.18.0.3`, non significa que Tomcat estea intentando conectarse a esa dirección. Significa que MySQL está identificando desde onde procede a petición.

### Investigar os usuarios e permisos de MySQL

Para investigar un posible problema de autenticación ou permisos, podemos acceder á consola de MySQL desde o equipo anfitrión:

```bash
docker exec -it mysql-productos mysql -u root -p
```

Introducimos o contrasinal de `root` cando MySQL o solicite.

Unha vez dentro da consola de MySQL, podemos consultar os usuarios existentes:

```sql
SELECT user, host FROM mysql.user;
```

Esta consulta mostra os usuarios creados e desde que hosts poden conectarse.

Tamén podemos consultar os permisos dunha conta concreta:

```sql
SHOW GRANTS FOR 'inventario_user'@'localhost';
```

A saída pode mostrar permisos como:

```sql
GRANT SELECT, INSERT, UPDATE, DELETE
ON inventario_db.*
TO 'inventario_user'@'localhost'
```

Neste caso, o usuario ten permisos para traballar coa base de datos `inventario_db`, pero a conta corresponde ao host `localhost`.

MySQL distingue entre as contas:

- `'inventario_user'@'localhost'`
- `'inventario_user'@'172.18.0.3'`

Non son necesariamente a mesma conta.

### Preguntas para investigar

Antes de modificar a configuración, responde:

1. Que usuario está intentando acceder á base de datos?
2. Desde que contedor se realiza a conexión?
3. Que significa a dirección IP que aparece na mensaxe de erro?
4. Que diferenza hai entre as contas `'inventario_user'@'localhost'` e `'inventario_user'@'%'`?
5. Que permisos ten concedidos o usuario que utiliza a aplicación?
6. Por que pode funcionar unha conexión desde o propio servidor MySQL e fallar desde outro contedor?

Podes utilizar documentación técnica ou ferramentas de IA para interpretar os logs e investigar posibles causas. Contrasta sempre as respostas e comprende os comandos antes de executalos.

## 6.4. Resolución e verificación

Unha vez identificada a causa do problema, debemos aplicar a modificación necesaria e comprobar que a aplicación funciona correctamente.

Despois de realizar os cambios:

1. Repetir a operación que provocaba o erro.
2. Consultar novamente os logs de Tomcat e MySQL.
3. Comprobar que xa non aparecen erros de conexión ou permisos.
4. Verificar que a operación se realiza correctamente na aplicación.

Finalmente, documenta a resolución:

- Cal era o problema?
- Como o identificaches?
- Que modificación realizaches?
- Como comprobaches que quedou resolto?

### Idea fundamental

Cando unha aplicación falla, os logs son unha das nosas principais ferramentas para descubrir que sucedeu. Non debemos limitarnos a observar o erro que aparece no navegador: temos que consultar os rexistros dos diferentes servizos e localizar a causa real do problema.
