
# 2. Estrutura do proxecto Maven

A aplicación web de inventario está desenvolvida en Java e utiliza Maven para xestionar o proxecto e construír o ficheiro que posteriormente despregaremos en Tomcat.

## 2.1. Que é Maven?

**Apache Maven** é unha ferramenta que facilita a xestión e construción de proxectos Java.

Entre as súas funcións principais están:

- Organizar os ficheiros seguindo unha estrutura convencional.
- Xestionar as bibliotecas e dependencias necesarias.
- Compilar o código fonte.
- Executar as probas do proxecto.
- Xerar o paquete final da aplicación.

## 2.2. Estrutura habitual dun proxecto Maven

Un proxecto Maven segue normalmente esta estrutura:

```text
proxecto/
├── pom.xml
├── src/
│   ├── main/
│   │   ├── java/
│   │   ├── resources/
│   │   └── webapp/
│   │       └── WEB-INF/
│   │           └── web.xml
│   └── test/
│       └── java/
└── target/
```

A estrutura concreta pode variar segundo as características do proxecto.

## 2.3. Ficheiros e directorios principais

### pom.xml

É o ficheiro de configuración principal de Maven.

Nel defínense, entre outros elementos:

- A identificación do proxecto.
- A versión da aplicación.
- As dependencias necesarias.
- A configuración da construción.

### src/main/java

Contén as clases Java da aplicación, como os Servlets, os DAO e as clases encargadas de xestionar as conexións coa base de datos.

### src/main/resources

Contén os recursos que a aplicación necesita durante a súa execución e que deben estar dispoñibles no classpath.

### src/main/webapp

Contén os recursos propios da aplicación web, como páxinas JSP, ficheiros HTML, follas de estilo e imaxes.

Dentro deste directorio atópase normalmente `WEB-INF`, onde se gardan determinados ficheiros de configuración e recursos protexidos.

### src/test/java

Contén as clases destinadas ás probas do proxecto.

### target

É o directorio onde Maven almacena os resultados da construción. Non debemos modificar manualmente o seu contido.



## 2.4 Preparación da contorna de desenvolvemento

Antes de compilar o proxecto, debemos preparar a contorna de desenvolvemento. Como nas clases de Desenvolvemento traballamos habitualmente con PHP, non podemos dar por feito que todos os equipos teñan instaladas as ferramentas necesarias para traballar con Java e Maven.

Para poder compilar e empaquetar a aplicación web, necesitamos:

- **JDK 21 ou superior:** proporciona o compilador e as ferramentas necesarias para desenvolver aplicacións Java.
- **Apache Maven:** ferramenta que permite xestionar as dependencias e construír o proxecto.
- **Visual Studio Code:** editor de código no que instalaremos as extensións necesarias para traballar con Java.

### 2.4.1. Comprobar e instalar Java (JDK 21 ou superior)

En primeiro lugar, debemos comprobar se temos instalado un JDK compatible.

Abrimos un terminal e executamos:

```bash
java -version
```

Se non temos instalado Java 21 ou superior, debemos descargar e instalar un JDK compatible desde unha distribución de confianza, por exemplo, [JKD21](https://www.oracle.com/java/technologies/javase/jdk21-archive-downloads.html).

Unha vez instalado, debemos configurar a variable de contorno `JAVA_HOME`, que debe apuntar á carpeta onde está instalado o JDK.

En Windows:

1. Abrimos a configuración de Windows e buscamos **Editar as variables de contorno/ambiente do sistema**.
2. Entramos en **Variables de contorno**.
3. Creamos unha variable de sistema chamada `JAVA_HOME`.
4. Indicamos como valor a ruta da instalación do JDK. Por exemplo:

   `C:\Program Files\Java\jdk-21...`

5. Editamos a variable `Path` e engadimos:

   `%JAVA_HOME%\bin`

Abrimos un terminal novo e comprobamos a configuración:

```bash
echo %JAVA_HOME%
java -version
javac -version
```

Os comandos deben mostrar a ruta do JDK e unha versión igual ou superior á 21.

### 2.4.2. Instalar as extensións de Java en Visual Studio Code

Para facilitar o desenvolvemento con Java, instalamos a extensión **Extension Pack for Java**.

Pasos:

1. Abrimos Visual Studio Code.
2. Accedemos ao apartado de extensións.
3. Buscamos `Extension Pack for Java`.
4. Instalamos o paquete publicado por Microsoft.

Este paquete incorpora varias extensións que facilitan a escritura, a comprobación e a execución de código Java.

### 2.4.3. Instalar Apache Maven en Windows

Maven é a ferramenta que utilizaremos para construír o proxecto e xerar o ficheiro `.war` que posteriormente despregaremos en Tomcat.

1. Accedemos á [páxina oficial de descarga de Apache Maven](https://maven.apache.org/download.cgi).
2. Descargamos o arquivo binario ZIP de Maven.
3. Descomprimimos o contido nunha carpeta, por exemplo:

   `C:\Program Files\Apache\Maven`

4. Creamos unha variable de contorno chamada `MAVEN_HOME` coa ruta da carpeta onde se instalou Maven.
5. Editamos a variable `Path` e engadimos:

   `%MAVEN_HOME%\bin`

Abrimos un terminal novo e comprobamos a instalación:

```bash
mvn -version
```

O comando debe mostrar a versión de Maven e tamén a versión de Java que está utilizando.

## 2.4.4. Comprobación final

Antes de continuar, debemos verificar que as tres ferramentas están correctamente instaladas:

```bash
java -version
javac -version
mvn -version
```

Se os comandos funcionan e Maven recoñece o JDK instalado, xa temos preparado o contorno para construír o proxecto.

> **Importante:** se modificamos as variables de contorno, debemos pechar e abrir de novo o terminal para que Windows recoñeza os cambios.


## 2.5. Xeración do ficheiro WAR

Agora estamos listos para construír a aplicación e para iso, empregaremos o seguinte comando:

```bash
mvn clean package
```

Este comando realiza dúas operacións principais:

- `clean`: elimina os resultados de construción anteriores.
- `package`: compila o proxecto e xera o paquete final.

No noso caso, o resultado esperado é:

```text
target/inventario-web.war
```

O ficheiro WAR (*Web Application Archive*) contén a aplicación web preparada para ser despregada nun servidor compatible, como Apache Tomcat.

<aside>
**Importante:** o ficheiro WAR será o que copiaremos ao contedor Tomcat para realizar o despregamento da aplicación.
</aside>


### Inspección do ficheiro WAR

Un ficheiro `.war` (*Web Application Archive*) é un paquete que contén os ficheiros necesarios para despregar unha aplicación web nun servidor como Tomcat.

Aínda que ten unha extensión diferente, utiliza o formato ZIP, polo que podemos examinar o seu contido con ferramentas como **7-Zip** ou **WinRAR**.

Para inspeccionalo:

1. Localiza o ficheiro `inventario-web.war` xerado por Maven, normalmente dentro do cartafol `target/`.
2. Abre o ficheiro con 7-Zip ou WinRAR.
3. Explora os cartafoles e ficheiros que contén.

Unha estrutura habitual dun ficheiro WAR é a seguinte:

```text
inventario-web.war
├── META-INF/
│   └── MANIFEST.MF
├── WEB-INF/
│   ├── web.xml
│   ├── classes/
│   └── lib/
    └── vistas/
├── css/
├── js/
└── index.jsp
```

**Elementos importantes:**

- `META-INF/MANIFEST.MF`: contén metadatos do paquete.
- `WEB-INF/web.xml`: descriptor de despregamento da aplicación web, se está incluído.
- `WEB-INF/classes/`: contén as clases Java compiladas e outros recursos da aplicación.
- `WEB-INF/lib/`: contén as bibliotecas externas necesarias para executar a aplicación.
- Os ficheiros JSP, CSS, JavaScript e as imaxes poden atoparse noutros cartafoles do paquete.

**Importante:** os ficheiros `.java` non adoitan incluírse no WAR. Normalmente inclúe as clases compiladas (`.class`).


