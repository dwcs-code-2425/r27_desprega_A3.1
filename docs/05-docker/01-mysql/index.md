
## 5.1. Creación do contedor MySQL

Para despregar a aplicación necesitamos unha base de datos MySQL. Imos crear un contedor a partir da imaxe oficial de MySQL 8.4, configurar a base de datos e comprobar que funciona correctamente.

### 5.1.1. Descargar a imaxe oficial de MySQL 8.4

Non é necesario crear unha imaxe propia de MySQL. Utilizaremos unha imaxe oficial dispoñible en Docker Hub.

Executamos o seguinte comando:

```bash
docker pull mysql:8.4
```

Docker descargará a imaxe que utilizaremos para crear o noso contedor.

### 5.1.2. Crear unha rede Docker

Crearemos unha rede propia para permitir a comunicación entre os dous contedores que utilizaremos na aplicación: MySQL e Tomcat.

```bash
docker network create red-productos
```

Deste xeito, ambos os contedores poderán comunicarse entre si utilizando os nomes definidos dentro da rede.

### 5.1.3. Crear e iniciar o contedor MySQL

Executaremos o seguinte comando en PowerShell:

```bash
docker run -d --name mysql-productos --network red-productos --network-alias mysql -e MYSQL_ROOT_PASSWORD=admin123 -e MYSQL_DATABASE=inventario_db -p 3316:3306 -v datos-mysql:/var/lib/mysql mysql:8.4
```

O comando utiliza as seguintes opcións:

| Opción | Significado |
|---|---|
| `-d` | Executa o contedor en segundo plano. |
| `--name mysql-productos` | Asigna o nome `mysql-productos` ao contedor. |
| `--network red-productos` | Conecta o contedor á rede Docker creada anteriormente. |
| `--network-alias mysql` | Permite localizar este contedor utilizando o nome `mysql` dentro da rede. |
| `-e MYSQL_ROOT_PASSWORD=admin123` | Establece o contrasinal do usuario `root` de MySQL. |
| `-e MYSQL_DATABASE=inventario_db` | Solicita a creación inicial da base de datos `inventario_db`. |
| `-p 3316:3306` | Publica o porto 3306 do contedor no porto 3316 do equipo anfitrión. |
| `-v datos-mysql:/var/lib/mysql` | Utiliza un volume Docker para conservar os datos de MySQL aínda que se elimine o contedor. Un volume Docker é un espazo de almacenamento que Docker xestiona e que permite conservar os datos aínda que eliminemos un contedor. No noso caso, MySQL almacena os datos da base de datos dentro dese volume. O volume non está dentro da carpeta do proxecto nin dentro do contedor. Docker xestiónao no seu propio espazo de almacenamento.|
| `mysql:8.4` | Indica a imaxe utilizada para crear o contedor. |

!!! warning "Importante: inicialización de MySQL"

    As variables `MYSQL_ROOT_PASSWORD` e `MYSQL_DATABASE` aplícanse durante a inicialización dun directorio de datos baleiro.

    Se reutilizamos o volume `datos-mysql`, cambiar os seus valores nun novo comando non modifica automaticamente o contrasinal nin a base de datos xa existentes.

### 5.1.4. Comprobar que o contedor está funcionando

Para comprobar que o contedor está en execución, utilizamos:

```bash
docker ps
```

Este comando mostra os contedores que están en funcionamento. Na listaxe debería aparecer o contedor `mysql-productos`.

Tamén podemos consultar as mensaxes xeradas durante o arranque:

```bash
docker logs mysql-productos
```

É necesario esperar a que MySQL remate a súa inicialización antes de intentar conectarnos.

### 5.1.5. Comprobar a conexión con MySQL

Podemos abrir o cliente de MySQL desde o propio contedor mediante o seguinte comando:

```bash
docker exec -it mysql-productos mysql -u root -p
```

O sistema solicitará o contrasinal establecido ao crear o contedor: `admin123` (sen punto)

Unha vez dentro do cliente de MySQL, podemos consultar as bases de datos existentes:

```sql
SHOW DATABASES;
```

Na listaxe debería aparecer a base de datos `inventario_db`, que utilizaremos para almacenar a información da aplicación de inventario.



### 5.1.6. Importar o ficheiro SQL da aplicación

Unha vez creado e iniciado o contedor MySQL, necesitamos importar o ficheiro SQL do proxecto para crear as táboas e cargar os datos iniciais da aplicación.

No noso proxecto, o ficheiro encargado desta tarefa atópase na seguinte ruta:

```text
database/schema.sql
```

Para realizar a importación utilizaremos dous comandos de Docker:

- `docker cp`: permite copiar ficheiros entre o equipo anfitrión e un contedor.
- `docker exec`: permite executar comandos dentro dun contedor en funcionamento.

#### 1. Copiar o ficheiro SQL ao contedor

Situados no directorio principal do proxecto, onde se atopa a carpeta `database`, executaremos o seguinte comando desde PowerShell:

```bash
docker cp database/schema.sql mysql-productos:/tmp/schema.sql
```

Neste comando:

- `database/schema.sql`: ruta do ficheiro que queremos copiar no equipo anfitrión.
- `mysql-productos`: nome do contedor de destino.
- `:/tmp/schema.sql`: ruta e nome que terá o ficheiro dentro do contedor.

Se executamos o comando desde outro directorio, teremos que indicar a ruta correspondente ao ficheiro SQL.

#### 2. Acceder ao cliente MySQL do contedor

A continuación, abriremos o cliente de MySQL instalado dentro do contedor:

```bash
docker exec -it mysql-productos mysql -u root -p
```

O sistema solicitará o contrasinal do usuario `root` de MySQL, establecido ao crear o contedor: `admin123` (sen punto).

#### 3. Seleccionar a base de datos

Unha vez dentro do cliente MySQL, seleccionaremos a base de datos na que queremos executar o script:

```sql
USE inventario_db;
```

A partir deste momento, as instrucións SQL que non especifiquen outra base de datos executaranse sobre `inventario_db`.

#### 4. Executar o ficheiro SQL

Utilizaremos a instrución `SOURCE` do cliente MySQL para executar todas as instrucións contidas no ficheiro:

```sql
SOURCE /tmp/schema.sql;
```

MySQL procesará as instrucións do ficheiro, creando as táboas e inserindo os datos que estean definidos nel.

#### 5. Comprobar o resultado da importación

Para verificar que a importación se realizou correctamente, executaremos:

```sql
SHOW TABLES;
```

Deberían aparecer as táboas definidas no ficheiro SQL.

Para consultar a estrutura dunha táboa concreta, podemos utilizar:

```sql
DESCRIBE nome_tabla;
```

Substituiremos `nome_tabla` polo nome da táboa que queremos consultar.



#### 6. Consultar os usuarios de MySQL

MySQL mantén as contas de usuario na táboa `mysql.user`. Para consultar os usuarios existentes no servidor, podemos executar:

```sql
SELECT User, Host
FROM mysql.user;
```

A columna `User` contén o nome da conta e `Host` indica desde que orixe pode conectarse.

Por exemplo, `root@localhost` e `root@%` son contas diferentes, xa que teñen restricións de conexión distintas.

Para consultar a conta que estamos utilizando na sesión actual:

```sql
SELECT CURRENT_USER();
```

#### 8. Consultar os permisos dun usuario

O comando `SHOW GRANTS` permite consultar os privilexios concedidos á conta coa que estamos conectados:

```sql
SHOW GRANTS;
```

Tamén podemos consultar os permisos dunha conta concreta indicando o seu nome e o seu host. Por exemplo:

```sql
SHOW GRANTS FOR 'root'@'%';
```

Esta última consulta só funcionará se existe esa conta no servidor.

#### 9. Finalizar a sesión de MySQL

Cando rematemos de traballar co cliente MySQL, podemos saír mediante:

```sql
exit;
```

