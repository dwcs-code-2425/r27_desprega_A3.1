
# 5.4. Despregamento da aplicación de inventario

Unha vez creados os contedores MySQL e Tomcat e configurada a comunicación entre ambos mediante a rede Docker `red-productos`, podemos despregar a aplicación de inventario.

O proceso consta de varias fases: configurar a conexión coa base de datos, xerar o arquivo WAR co proxecto Maven e copiar ese arquivo ao contedor Tomcat.

## 5.4.1. Configurar a conexión coa base de datos

Antes de xerar o arquivo WAR, debemos modificar a configuración da conexión á base de datos da aplicación.

No proxecto, abrimos o ficheiro:

```text
src/main/resources/db.properties
```

Neste ficheiro atopamos a URL de conexión JDBC. Inicialmente, a configuración utiliza `localhost`:

```properties
# db.url=jdbc:mysql://localhost:3306/inventario_db?useSSL=false&serverTimezone=Europe/Madrid&allowPublicKeyRetrieval=true
```

Esta configuración non é válida para a comunicación entre os nosos contedores, xa que `localhost` faría referencia ao propio contedor Tomcat, e non ao contedor MySQL.

Debemos substituír esa configuración pola seguinte:

```properties
db.url=jdbc:mysql://mysql:3306/inventario_db?useSSL=false&serverTimezone=Europe/Madrid&allowPublicKeyRetrieval=true
```

**Que cambiamos?**

- Substituímos `localhost` por `mysql`, que é o alias de rede asignado ao contedor MySQL.
- Mantemos o porto interno `3306`, utilizado para a comunicación entre contedores.
- Mantemos o nome da base de datos `inventario_db` e o resto dos parámetros de conexión.

Gardamos os cambios no ficheiro.

!!! important "Antes de xerar o WAR"

    É necesario modificar este ficheiro antes de empaquetar a aplicación. Deste xeito, a nova configuración da conexión coa base de datos quedará incorporada ao arquivo WAR que posteriormente despregaremos en Tomcat.

## 5.4.2. Xerar novamente o arquivo WAR

Despois de modificar a conexión, debemos volver empaquetar o proxecto con Maven para incorporar os cambios.

Desde o directorio raíz do proxecto, executar:

```bash
mvn clean package
```

Maven limpará a compilación anterior, compilará o código fonte e xerará un novo arquivo WAR no directorio `target`.

## 5.4.3. Comprobar o arquivo xerado

Abrimos unha terminal e situámonos no directorio `target` do proxecto, onde se atopa o arquivo xerado:

```bash
cd ruta/do/proxecto/target
```

Consultamos o seu contido:

```bash
ls -l
```

Deberiamos atopar un arquivo chamado `inventario-web.war`.

## 5.4.4. Consultar o directorio webapps de Tomcat

Antes de copiar a aplicación, imos consultar que aplicacións existen actualmente no contedor Tomcat.

O directorio de despregamento da nosa instalación de Tomcat 10 é:

```text
/var/lib/tomcat10/webapps
```

Executamos desde o equipo anfitrión:

```bash
docker exec -it tomcat-daw-alumno ls -l /var/lib/tomcat10/webapps/
```

Poderemos atopar aplicacións como `ROOT`, `hola` ou `inventario-web`, dependendo dos despregamentos anteriores.

Un arquivo WAR é un paquete que contén a aplicación web. Cando Tomcat o desprega, normalmente descomprime o seu contido e crea un directorio co mesmo nome.

## 5.4.5. Substituír a versión anterior e copiar o novo WAR

Se xa existe unha versión anterior de `inventario-web`, eliminamos o arquivo WAR anterior e o seu directorio descomprimido:

```bash
docker exec tomcat-daw-alumno rm -rf /var/lib/tomcat10/webapps/inventario-web /var/lib/tomcat10/webapps/inventario-web.war
```

**Importante:** este comando elimina unicamente a versión despregada de `inventario-web`. Non debemos modificar os directorios doutras aplicacións.

Comprobamos o contido do directorio:

```bash
docker exec -it tomcat-daw-alumno ls -l /var/lib/tomcat10/webapps/
```

Agora, desde o directorio `target` do noso equipo, copiamos o novo arquivo ao contedor:

```bash
docker cp inventario-web.war tomcat-daw-alumno:/var/lib/tomcat10/webapps/
```

O comando `docker cp` permite copiar ficheiros entre o equipo anfitrión e un contedor Docker.

## 5.4.6. Comprobar o despregamento da aplicación

Volvemos consultar o contido do directorio `webapps`:

```bash
docker exec -it tomcat-daw-alumno ls -l /var/lib/tomcat10/webapps/
```

Agora debería aparecer o novo arquivo `inventario-web.war` e, despois de que Tomcat o procese, un directorio chamado `inventario-web`.

Para consultar os rexistros do contedor e comprobar o proceso de despregamento, executamos:

```bash
docker logs -f tomcat-daw-alumno
```

Debemos comprobar que non aparecen erros durante o despregamento da aplicación.

Para deixar de visualizar os rexistros, prememos `Ctrl + C`. Isto non detén o contedor Tomcat.

## 5.4.7. Acceder á aplicación desde o navegador

Se o porto 8080 do contedor está publicado no porto 8080 do equipo anfitrión, podemos acceder á aplicación mediante o seguinte enderezo:

[http://localhost:8080/inventario-web/](http://localhost:8080/inventario-web/)

Se a aplicación se mostra correctamente, significa que Tomcat conseguiu despregala e está dispoñible para recibir peticións.

**Despregamento realizado!**

Maven xera o arquivo WAR, Docker permite copialo ao contedor Tomcat e Tomcat encárgase de descomprimilo, cargar a aplicación e poñela a disposición dos usuarios.
