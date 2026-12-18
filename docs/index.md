
# Despregamento de aplicacións web con Tomcat e Docker

Benvido/a a este material didáctico sobre o despregamento de aplicacións web Java nun contorno de contedores.

## Que imos aprender?

Ao longo desta unidade aprenderemos a preparar e despregar unha aplicación web desenvolvida con Java, JSP e Servlets, utilizando Apache Tomcat como servidor de aplicacións e MySQL como sistema de xestión de bases de datos.

Empregaremos Docker para executar os servizos nun contorno formado por varios contedores que se comunican a través dunha rede propia.

## A aplicación que imos despregar

Traballaremos cunha aplicación web de inventario de produtos que permite consultar, engadir, modificar e eliminar información almacenada nunha base de datos MySQL.


## Repositorio do proxecto

Para realizar esta práctica utilizaremos unha aplicación web de xestión de produtos desenvolvida con Java, Servlets, JSP e MySQL.

O código fonte da aplicación está dispoñible nun repositorio público de GitHub:

- **Repositorio utilizado nesta práctica:** 
**Repositorio utilizado nesta práctica:**

[ r27_inventario-productos-web ](https://github.com/dwcs-code-2425/r27_inventario-productos-web){.ligazon-destacada}


Este repositorio é un *fork* do proxecto orixinal:

- **Repositorio orixinal:** [inventario-productos-web](https://github.com/Javier-ing/inventario-productos-web)


# Operacións coa aplicación de inventario

A aplicación permite realizar as operacións básicas de xestión dos produtos: consultar a listaxe, engadir novos produtos, modificar os seus datos e eliminar aqueles que xa non sexan necesarios.



# Operacións coa aplicación de inventario

A aplicación permite consultar, engadir, editar e eliminar produtos.

| Listaxe de produtos | Engadir un produto |
|:---:|:---:|
| ![Listaxe de produtos](images/01_app_listado.png) | ![Engadir produto](images/01_app_registrar_nuevo.png) |
| *Consulta dos produtos almacenados.* | *Rexistro dun novo produto.* |

| Editar un produto | Eliminar un produto |
|:---:|:---:|
| ![Editar produto](images/01_app_editar.png) | ![Eliminar produto](images/01_app_eliminar.png) |
| *Modificación dos datos dun produto.* | *Eliminación dun produto existente.* |




## Contidos da unidade

1. Coñecemento da aplicación.
2. Estrutura do proxecto Maven.
3. Arquitectura MVC e compoñentes da aplicación.
4. Configuración de Tomcat.
5. Despregamento con Docker.
6. Probas de funcionamento e resolución de incidencias.

## Como traballaremos?

Combinaremos explicacións teóricas breves con actividades prácticas. O obxectivo é comprender os elementos necesarios para despregar unha aplicación web e ser capaces de identificar e resolver os problemas máis habituais durante o proceso.
