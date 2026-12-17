
# 4. Configuración de Apache Tomcat

Apache Tomcat é un servidor de aplicacións que permite executar aplicacións web desenvolvidas con tecnoloxías Java como Servlets e JSP.

Na nosa práctica utilizaremos Tomcat para despregar e executar a aplicación `inventario-web.war`.

## 4.1. Que é Apache Tomcat?

Tomcat é un contedor de Servlets e JSP. Recibe peticións HTTP dos usuarios, executa os compoñentes da aplicación e devolve as respostas correspondentes.

Entre as súas funcións principais están:

- Recibir peticións HTTP.
- Executar Servlets e páxinas JSP.
- Despregar aplicacións web.
- Xestionar o acceso aos recursos da aplicación.
- Xerar rexistros (*logs*) que permiten analizar o funcionamento do servidor.

## 4.2. Estrutura dunha aplicación web despregada

Tomcat pode despregar aplicacións web a partir dun ficheiro WAR.

No noso caso, utilizaremos:

`inventario-web.war`

Ao copiar este ficheiro no directorio de aplicacións de Tomcat, o servidor pode despregar a aplicación e crear o directorio correspondente:

```text
/var/lib/tomcat10/webapps/
```

A aplicación estará dispoñible baixo o contexto:

`/inventario-web/`

## 4.3. Configuración do despregamento

Para que a aplicación funcione correctamente, debemos comprobar algúns aspectos:

- Que a versión de Tomcat sexa compatible coa aplicación.
- Que o ficheiro WAR estea correctamente xerado.
- Que Tomcat poida acceder á aplicación.
- Que a configuración da conexión JDBC sexa correcta.
- Que a aplicación poida comunicarse co servidor MySQL.

**Compatibilidade con Jakarta:** Tomcat 10 utiliza as APIs Jakarta Servlet. Por iso, a aplicación debe estar desenvolvida con versións compatibles das bibliotecas Jakarta e non depender das antigas APIs `javax.servlet`.

## 4.4. O ficheiro web.xml

O ficheiro `web.xml` é o descriptor de despregamento (*Deployment Descriptor*) dunha aplicación web Java.

Sitúase no directorio `WEB-INF` e permite configurar diferentes aspectos do funcionamento da aplicación: filtros, servlets, rutas de acceso, sesións, páxinas de inicio e tratamento de erros.

No noso proxecto de xestión de produtos temos a seguinte configuración:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="https://jakarta.ee/xml/ns/jakartaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="https://jakarta.ee/xml/ns/jakartaee https://jakarta.ee/xml/ns/jakartaee/web-app_6_0.xsd"
         version="6.0">

    <display-name>Gestión de Productos (Servlets y JSP)</display-name>

    <!-- Filtro: codificación UTF-8 para todas as peticións -->
    <filter>
        <filter-name>FiltroCodificacion</filter-name>
        <filter-class>co.edu.sena.inventario.controlador.FiltroCodificacion</filter-class>
    </filter>
    <filter-mapping>
        <filter-name>FiltroCodificacion</filter-name>
        <url-pattern>/*</url-pattern>
    </filter-mapping>

    <!-- Servlet controlador e o seu mapeo de URL -->
    <servlet>
        <servlet-name>ProductoServlet</servlet-name>
        <servlet-class>co.edu.sena.inventario.controlador.ProductoServlet</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>ProductoServlet</servlet-name>
        <url-pattern>/productos</url-pattern>
    </servlet-mapping>

    <!-- Sesión HTTP -->
    <session-config>
        <session-timeout>30</session-timeout>
        <cookie-config>
            <http-only>true</http-only>
        </cookie-config>
    </session-config>

    <welcome-file-list>
        <welcome-file>index.jsp</welcome-file>
    </welcome-file-list>

    <!-- Páxinas de erro -->
    <error-page>
        <error-code>400</error-code>
        <location>/WEB-INF/vistas/error.jsp</location>
    </error-page>
    <error-page>
        <error-code>404</error-code>
        <location>/WEB-INF/vistas/error.jsp</location>
    </error-page>
    <error-page>
        <exception-type>java.lang.Throwable</exception-type>
        <location>/WEB-INF/vistas/error.jsp</location>
    </error-page>
</web-app>
```

#### Identificación da aplicación

O elemento `<display-name>` establece o nome descritivo da aplicación web:

```xml
<display-name>Gestión de Productos (Servlets y JSP)</display-name>
```

Este nome serve para identificar a aplicación e non determina o seu enderezo web nin o nome do ficheiro WAR.

#### Configuración do filtro de codificación

O elemento `<filter>` declara un filtro que se executará antes de procesar as peticións que recibe a aplicación.

No noso caso declaramos:

```xml
<filter>
    <filter-name>FiltroCodificacion</filter-name>
    <filter-class>co.edu.sena.inventario.controlador.FiltroCodificacion</filter-class>
</filter>
```

- `filter-name`: nome co que identificamos o filtro.
- `filter-class`: clase Java que implementa a lóxica do filtro.

A continuación, mediante `<filter-mapping>`, indicamos cando debe executarse:

```xml
<filter-mapping>
    <filter-name>FiltroCodificacion</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>
```

O patrón `/*` indica que o filtro se aplica a todas as rutas da aplicación.

Neste proxecto, o filtro encárgase de establecer a codificación UTF-8 das peticións, evitando problemas coa recepción de caracteres especiais, como os acentos e o carácter ñ.

#### Declaración e mapeo do Servlet controlador

O elemento `<servlet>` declara un Servlet da aplicación:

```xml
<servlet>
    <servlet-name>ProductoServlet</servlet-name>
    <servlet-class>co.edu.sena.inventario.controlador.ProductoServlet</servlet-class>
</servlet>
```

- `servlet-name`: nome identificador do Servlet.
- `servlet-class`: clase Java que implementa o controlador.

O elemento `<servlet-mapping>` establece a ruta pola que se pode acceder a ese Servlet:

```xml
<servlet-mapping>
    <servlet-name>ProductoServlet</servlet-name>
    <url-pattern>/productos</url-pattern>
</servlet-mapping>
```

Isto significa que as peticións dirixidas á ruta `/productos` serán atendidas polo Servlet `ProductoServlet`.

Por exemplo, se a aplicación está despregada co contexto `inventario-web`, podemos acceder ao controlador mediante:

`http://localhost:8080/inventario-web/productos`

O Servlet actúa como controlador: recibe as peticións, coordina a lóxica da aplicación e determina que resposta debe devolver.

#### Configuración das sesións HTTP

O elemento `<session-config>` permite establecer parámetros relacionados coas sesións dos usuarios.

```xml
<session-config>
    <session-timeout>30</session-timeout>
    <cookie-config>
        <http-only>true</http-only>
    </cookie-config>
</session-config>
```

- `session-timeout`: establece o tempo máximo de inactividade dunha sesión. Neste caso, 30 minutos.
- `http-only`: indica que a cookie de sesión debe incluír o atributo `HttpOnly`.

Este atributo impide que os scripts executados no navegador accedan directamente a esa cookie mediante JavaScript, contribuíndo a protexer a sesión fronte a determinados ataques.

#### Configuración da páxina de inicio

O elemento `<welcome-file-list>` permite indicar cal é o recurso que se utilizará como páxina de benvida cando se accede á aplicación sen especificar un recurso concreto.

```xml
<welcome-file-list>
    <welcome-file>index.jsp</welcome-file>
</welcome-file-list>
```

No noso proxecto, a páxina de inicio é `index.jsp`.

Por exemplo, ao acceder a:

`http://localhost:8080/inventario-web/`

Tomcat buscará o ficheiro `index.jsp` como recurso de benvida.

#### Configuración das páxinas de erro

O elemento `<error-page>` permite definir que páxina debe mostrarse cando se produce un determinado erro.

No noso proxecto temos:

```xml
<error-page>
    <error-code>400</error-code>
    <location>/WEB-INF/vistas/error.jsp</location>
</error-page>

<error-page>
    <error-code>404</error-code>
    <location>/WEB-INF/vistas/error.jsp</location>
</error-page>

<error-page>
    <exception-type>java.lang.Throwable</exception-type>
    <location>/WEB-INF/vistas/error.jsp</location>
</error-page>
```

Temos tres configuracións:

- **Erro 400:** corresponde a unha petición incorrecta (*Bad Request*).
- **Erro 404:** indica que non se atopou o recurso solicitado (*Not Found*).
- **Excepción `java.lang.Throwable`:** permite establecer unha páxina de erro para as excepcións e erros que non teñan outro tratamento específico.

En todos estes casos utilízase a mesma vista:

`/WEB-INF/vistas/error.jsp`

O directorio `WEB-INF` non é accesible directamente desde o navegador. Por iso, esta páxina de erro non pode solicitarse mediante unha URL pública, pero si pode ser utilizada internamente polo servidor.

**En resumo:** o ficheiro `web.xml` permite centralizar parte da configuración da aplicación web. Nel definimos o filtro de codificación, o Servlet controlador e a súa ruta, os parámetros das sesións, a páxina de inicio e o tratamento de determinados erros.




## 4.5. Os rexistros de Tomcat

Os rexistros (*logs*) permiten coñecer o que sucede durante a execución do servidor e das aplicacións despregadas.

No noso contedor utilizaremos o directorio:

`/var/log/tomcat10/`

Algúns ficheiros importantes son:

| Ficheiro | Información |
|---|---|
| `catalina.*.log` | Información xeral do servidor Tomcat. |
| `localhost.*.log` | Erros e incidencias das aplicacións web. |
| `localhost_access_log.*.txt` | Rexistro das peticións HTTP recibidas. |

Para consultar os ficheiros dispoñibles podemos executar:

```bash
docker exec tomcat-daw-alumno ls -lah /var/log/tomcat10/
```

O comando `ls -lah` combina tres opcións:

- **`-l` (long):** mostra información detallada dos ficheiros, como permisos, propietario, tamaño e data de modificación.
- **`-a` (all):** mostra tamén os ficheiros ocultos, é dicir, os que comezan por un punto (`.`).
- **`-h` (human-readable):** mostra os tamaños nun formato fácil de interpretar, como `1K`, `250M` ou `2G`, en lugar de bytes.

Estas opcións permiten consultar o contido dun directorio con máis información e dunha forma máis cómoda.


Para consultar as últimas liñas dun rexistro:

```bash
docker exec tomcat-daw-alumno tail -n 100 /var/log/tomcat10/localhost.2026-12-17.log
```

O nome do ficheiro debe adaptarse á data e aos rexistros existentes no contedor.


