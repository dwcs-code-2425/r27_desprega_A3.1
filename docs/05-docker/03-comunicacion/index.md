# 1. Conectar o contedor Tomcat á rede Docker

Para que a aplicación Java despregada en Tomcat poida comunicarse co servidor MySQL, ambos os contedores deben estar conectados á mesma rede Docker.

Nesta práctica utilizaremos a rede `red-productos`, que xa está creada e á que está conectado o contedor `mysql-productos`.

## 1.1. Comprobar a conexión de Tomcat á rede

Consultar a configuración de rede do contedor Tomcat:

```bash
docker inspect tomcat-daw-alumno --format="{{json .NetworkSettings.Networks}}"
```

Se non aparece a rede `red-productos`, será necesario conectar o contedor a ela.

## 1.2. Conectar Tomcat á rede

Executar o seguinte comando:

```bash
docker network connect red-productos tomcat-daw-alumno
```

Este comando conecta un contedor que xa existe a unha rede Docker. Non é necesario eliminalo nin volver crealo.

## 1.3. Comprobar a conexión

Para comprobar que contedores están conectados á rede, executar:

```bash
docker network inspect red-productos
```

Na información mostrada deben aparecer os dous contedores:

- `mysql-productos`
- `tomcat-daw-alumno`
- as IPs asignadas a cada un

![Datos da rede red-productos](../../images/05_03_inspect_red.png)

### Como se comunicarán os contedores?

Ao estar conectados á mesma rede Docker, Tomcat poderá localizar o servidor MySQL utilizando o alias `mysql` co que creamos o contedor e o porto interno `3306`.

Isto significa que, desde a aplicación Java, o servidor de base de datos non se identificará mediante `localhost`, senón mediante o nome ou alias do contedor na rede Docker.

Por exemplo, a URL de conexión JDBC será:

```text
jdbc:mysql://mysql:3306/inventario_db
```

!!! important "Comunicación entre contedores"

    O porto `3316` publícase no equipo anfitrión para permitir conexións desde fóra de Docker. Para a comunicación entre os contedores da mesma rede utilízase o porto interno `3306`.



!
!!! tip "Como identificar o contedor MySQL na rede Docker?"

    Desde o contedor Tomcat podemos acceder ao servidor MySQL utilizando calquera destas tres referencias:

    - **Nome do contedor:** `mysql-productos`.
    - **Alias de rede:** `mysql`.
    - **Enderezo IP:** a dirección IP que Docker asignou ao contedor dentro da rede.

    Por exemplo, as tres formas de escribir a URL de conexión JDBC serían:

    ```text
    jdbc:mysql://mysql-productos:3306/inventario_db
    jdbc:mysql://mysql:3306/inventario_db
    jdbc:mysql://172.18.0.2:3306/inventario_db
    ```

    Aínda que as tres opcións son válidas, recomendamos utilizar o alias de rede `mysql`.

    O motivo é que o enderezo IP dun contedor pode cambiar se este se elimina e se crea de novo. O nome do contedor tamén depende de como se identifique ese contedor. En cambio, o alias de rede permite utilizar un nome independente do nome do contedor.

    Docker resolve automaticamente o alias co enderezo IP correspondente dentro da rede. Deste xeito, a configuración da aplicación é máis sinxela e non depende dun enderezo IP que pode cambiar.
