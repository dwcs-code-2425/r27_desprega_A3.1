
# 5.2. Creación do contedor Tomcat

!!! tip "Descarga da imaxe Docker"

    Para realizar esta práctica, descarga a imaxe de Tomcat preparada para o curso:

    [**Descargar tomcat-daw.tar**](https://drive.google.com/file/d/1S13f-V5IeFxnFUjdfbv49aOH2id4pHnF/view?usp=sharing)

    Garda o ficheiro nun directorio do teu equipo e utiliza PowerShell situado nese directorio para cargalo en Docker.
    É posible que elimine a ligazón se me quedo sen espazo no meu almacenamento.


Unha vez que se dispón da imaxe `tomcat-daw:1.0`, o seguinte paso consiste en crear un contedor a partir dela e comprobar que Tomcat arranca correctamente e serve unha aplicación web.


## 5.2.1. Cargar a imaxe Docker

Se se recibiu o ficheiro `tomcat-daw.tar`, é necesario cargalo en Docker antes de crear o contedor.

Desde PowerShell, situarse no directorio onde se atopa o ficheiro e executar:

```bash
docker load -i tomcat-daw.tar
```

Este comando incorpora a imaxe ao repositorio local de imaxes de Docker.

Para comprobar que a imaxe está dispoñible, executar:

```bash
docker images
```

Debe aparecer unha imaxe co nome `tomcat-daw` e a etiqueta `1.0`.

## 5.2.2. Crear o contedor

Executar o seguinte comando para crear un contedor a partir da imaxe:

```bash
docker run -d --name tomcat-daw-alumno -p 8080:8080 tomcat-daw:1.0
```

Significado dos parámetros:

- **`-d`:** executa o contedor en segundo plano.
- **`--name tomcat-daw-alumno`:** asigna un nome ao contedor.
- **`-p 8080:8080`:** publica o porto 8080 do contedor no porto 8080 do equipo anfitrión.
- **`tomcat-daw:1.0`:** indica a imaxe utilizada para crear o contedor.

!!! warning "Se o porto 8080 xa está ocupado"

    Pódese utilizar outro porto do equipo anfitrión, por exemplo:

    ```bash
    docker run -d --name tomcat-daw-alumno -p 8081:8080 tomcat-daw:1.0
    ```

    Neste caso, o acceso desde o navegador realizarase mediante o porto 8081.

## 5.2.3. Comprobar que o contedor está en execución

Executar:

```bash
docker ps
```

Debe aparecer o contedor `tomcat-daw-alumno` co estado `Up`, que indica que está en execución.

Se non aparece, consultar tamén todos os contedores, incluídos os que están detidos:

```bash
docker ps -a
```

## 5.2.4. Consultar os rexistros de Tomcat

Para comprobar que Tomcat se iniciou correctamente, consultar os rexistros do contedor:

```bash
docker logs tomcat-daw-alumno
```

Nos rexistros debe aparecer unha mensaxe que indique que o servidor Tomcat completou o proceso de arranque, similar a:

```text
Server startup in [...] milliseconds
```

## 5.2.5. Acceder á aplicación desde o navegador

Abrir o navegador e introducir o seguinte enderezo:

[http://localhost:8080/hola/saudo](http://localhost:8080/hola/saudo)

Se se utilizou o porto 8081 no comando `docker run`, o enderezo será:

[http://localhost:8081/hola/saudo](http://localhost:8081/hola/saudo)

Debe mostrarse a resposta da aplicación web `hola`. Isto permite comprobar que Tomcat está funcionando e que a aplicación de exemplo se atopa despregada correctamente.


![Creación do contedor Tomcat con Docker](../../images/05_02_tomcat_hola.png){ width="400" }


## 5.2.6. Que contén a imaxe proporcionada?

A imaxe `tomcat-daw:1.0` construíuse a partir de Ubuntu 24.04 e inclúe os seguintes compoñentes:

| Compoñente | Función |
| :--- | :--- |
| Ubuntu 24.04 | Sistema operativo base. |
| OpenJDK 21 | Entorno necesario para executar aplicacións Java. |
| Apache Tomcat 10 | Servidor de aplicacións web Java. |
| Aplicación `hola` | Aplicación web de exemplo despregada en Tomcat. |

Tomcat está configurado para escoitar peticións HTTP no porto `8080`.

!!! note "Preparación para o seguinte paso"

    Neste momento temos un contedor Tomcat funcionando coa aplicación de exemplo `hola`. Máis adiante configuraremos a comunicación entre os contedores Tomcat e MySQL e realizaremos o despregamento da aplicación de inventario.



## 5.2.7. Conectar o contedor Tomcat á rede Docker

Para que a aplicación Java despregada en Tomcat poida comunicarse co servidor MySQL, ambos os contedores deben estar conectados á mesma rede Docker.

Nesta práctica utilizaremos a rede `red-productos`, que xa está creada e á que está conectado o contedor `mysql-productos`.

### 1. Comprobar a conexión de Tomcat á rede

Consultar a configuración de rede do contedor Tomcat:

```bash
docker inspect tomcat-daw-alumno --format="{{json .NetworkSettings.Networks}}"
```

Se non aparece a rede `red-productos`, será necesario conectar o contedor a ela.

### 2. Conectar Tomcat á rede

Executar o seguinte comando:

```bash
docker network connect red-productos tomcat-daw-alumno
```

Este comando conecta un contedor que xa existe a unha rede Docker. Non é necesario eliminalo nin volver crealo.

### 3. Comprobar a conexión

Para comprobar que contedores están conectados á rede, executar:

```bash
docker network inspect red-productos
```

Na información mostrada deben aparecer os dous contedores:

- `mysql-productos`
- `tomcat-daw-alumno`

### Como se comunicarán os contedores?

Ao estar conectados á mesma rede Docker, Tomcat poderá localizar o servidor MySQL utilizando o alias `mysql` e o porto interno `3306`.

Isto significa que, desde a aplicación Java, o servidor de base de datos non se identificará mediante `localhost`, senón mediante o nome ou alias do contedor na rede Docker.

Por exemplo, a URL de conexión JDBC será:

```text
jdbc:mysql://mysql-productos:3306/inventario_db
```

!!! important "Comunicación entre contedores"

    O porto `3316` publícase no equipo anfitrión para permitir conexións desde fóra de Docker. Para a comunicación entre os contedores da mesma rede utilízase o porto interno `3306`.


