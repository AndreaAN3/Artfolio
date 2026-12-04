
# ✳ Artfolio

### A little corner of the internet for creative souls.

![Version](https://img.shields.io/badge/version-1.0.1-e8ddff)
![Java](https://img.shields.io/badge/Java-25-ffd4e7)
![Jakarta EE](https://img.shields.io/badge/Jakarta_EE-11-d9edff)
![MySQL](https://img.shields.io/badge/MySQL-8-fff0b8)
![GlassFish](https://img.shields.io/badge/GlassFish-8-d8f5dc)

> Plataforma artística para la creación, personalización y
> administración de portafolios digitales.

**Organización:** Estudio Creativo Aurora  
**Proyecto:** Artfolio  
**Modalidad de implementación:** Local  
**Autora:** a sunny  
**Año:** 2026  

---

<a id="contenido"></a>

## ♡ Tabla de contenidos


### 📚 Documentación oficial

La documentación técnica y los manuales de Artfolio
se encuentran disponibles en la Wiki del repositorio.

| Documento | Acceso |
|---|---|
| Documentación oficial | [Wiki](https://github.com/AndreaAN3/Artfolio/wiki) |
| Requerimientos técnicos | [Consultar](https://github.com/AndreaAN3/Artfolio/wiki/Requerimientos-tecnicos) |
| Manual de instalación | [Consultar](https://github.com/AndreaAN3/Artfolio/wiki/Manual-de-instalacion) |
| Manual de configuración | [Consultar](https://github.com/AndreaAN3/Artfolio/wiki/Manual-de-configuracion) |
| Manual de pruebas | [Consultar](https://github.com/AndreaAN3/Artfolio/wiki/Manual-de-pruebas) |
| Manual de usuario final | [Consultar](https://github.com/AndreaAN3/Artfolio/wiki/Manual-de-usuario-final) |
| Manual de administrador | [Consultar](https://github.com/AndreaAN3/Artfolio/wiki/Manual-de-administrador) |
| Guía de contribución | [Consultar](https://github.com/AndreaAN3/Artfolio/wiki/Guia-de-contribucion) |
| Roadmap | [Consultar](https://github.com/AndreaAN3/Artfolio/wiki/Roadmap) |
| Archivos de implementación | [GitHub Releases](https://github.com/AndreaAN3/Artfolio/releases) |

1. [Resumen ejecutivo](#resumen)
2. [Problema identificado](#problema)
3. [Solución desarrollada](#solucion)
4. [Funcionalidades](#funcionalidades)
5. [Arquitectura](#arquitectura)
6. [Requerimientos técnicos](#requerimientos)
7. [Estructura del proyecto](#estructura)
8. [Base de datos](#base-datos)
9. [Instalación del ambiente de desarrollo](#instalacion)
10. [Configuración](#configuracion)
11. [Pruebas del sistema](#pruebas)
12. [Implementación local del WAR](#implementacion)
13. [Manual de usuario final](#manual-usuario)
14. [Manual de administrador](#manual-admin)
15. [Servicios API](#api)
16. [Seguridad](#seguridad)
17. [Identidad visual](#identidad)
18. [Gestión del proyecto](#gestion)
19. [Guía de contribución](#contribucion)
20. [Versiones](#versiones)
21. [Roadmap](#roadmap)
22. [Video de demostración](#demo)
23. [Resultados y conclusión](#resultados)
24. [Autora](#autora)

---

<a id="resumen"></a>

## 1. ♡ Resumen ejecutivo

Artfolio es una plataforma web artística diseñada para que
creadores digitales puedan construir su identidad visual,
personalizar su portafolio, publicar obras y compartir sus
enlaces creativos desde un mismo espacio.

El proyecto surge como propuesta tecnológica para el caso
de estudio Estudio Creativo Aurora, con el propósito de
facilitar la presentación y administración de proyectos
artísticos mediante una solución centralizada.

La aplicación combina una identidad visual retro kawaii
con una arquitectura web basada en Java, Jakarta EE,
GlassFish y MySQL.

El desarrollo se realizó utilizando Apache NetBeans,
Maven, Git, GitHub, Zube y GitHub Actions.

La solución contempla una implementación local mediante
un archivo WAR, acompañada de documentación técnica,
manuales de usuario y un esquema de base de datos.

El proyecto tiene la intención de evolucionar hacia una
plataforma artística de uso real.

[Volver al contenido](#contenido)

<a id="problema"></a>

## 2. ✿ Problema identificado

Los artistas digitales necesitan herramientas que les
permitan organizar, presentar y compartir sus proyectos
creativos de manera profesional.

Sin embargo, la utilización de múltiples plataformas
puede ocasionar:

- Dispersión de obras y proyectos.
- Dependencia de diferentes redes sociales.
- Limitaciones de personalización visual.
- Dificultad para organizar enlaces profesionales.
- Falta de una identidad artística centralizada.
- Complejidad para administrar contenidos.
- Dependencia de servicios externos.

Para Estudio Creativo Aurora se identificó la oportunidad
de desarrollar una plataforma que reúna estas necesidades
en una sola aplicación web.

<a id="solucion"></a>

## 3. ✳ Solución desarrollada

Artfolio propone una plataforma web que integra:

- Portafolios artísticos personalizados.
- Directorio público de artistas.
- Galería organizada por categorías.
- Página personalizada de enlaces.
- Editor visual con vista previa en tiempo real.
- Panel privado de administración.
- Persistencia de información mediante MySQL.
- Diseño adaptable a dispositivos móviles.

La solución permite que cada artista administre su
información y sus contenidos sin modificar directamente
el código fuente de la aplicación.

[Volver al contenido](#contenido)

<a id="funcionalidades"></a>

## 4. ✿ Funcionalidades

### Área pública

- Página principal dinámica.
- Directorio de artistas.
- Perfiles artísticos personalizados.
- Galería pública de obras.
- Filtros por categorías.
- Página de enlaces tipo Linktree.
- Opciones para compartir perfiles y enlaces.
- Diseño responsive.

### Área privada

- Registro de artistas.
- Inicio y cierre de sesión.
- Panel administrativo.
- Editor visual con vista previa.
- Personalización de avatar, colores y biografía.
- Creación, edición y eliminación de obras.
- Publicación de obras y gestión de borradores.
- Administración y ordenamiento de enlaces.
- Personalización de la página de enlaces.
- Persistencia de información mediante MySQL.

### Categorías artísticas

| Categoría | Contenido |
|---|---|
| Ilustraciones | Arte e ilustración digital |
| Fotografía | Proyectos fotográficos |
| Diseño digital | Composiciones y proyectos digitales |
| Animación | Proyectos animados |
| Diseño gráfico | Comunicación visual y diseño |

<a id="arquitectura"></a>

## 5. ♡ Arquitectura del sistema

Artfolio utiliza una arquitectura por capas que separa
la presentación, la lógica de aplicación y la persistencia.

### Diagrama de arquitectura

```mermaid
flowchart TD
    A[Visitante o artista] --> B[Navegador web]
    B --> C[HTML CSS JavaScript]
    C --> D[GlassFish 8]
    D --> E[Servlets y API REST]
    E --> F[Autenticacion y seguridad]
    F --> G[Modelos y DAO]
    G --> H[JDBC]
    H --> I[(MySQL 8)]

    J[NetBeans 31] --> K[Java 25 y Maven]
    K --> L[Archivo WAR]
    L --> D

    J --> M[Git]
    M --> N[GitHub]
    N --> O[GitHub Actions]
    O --> P[JUnit]
    N --> Q[Zube]
```

### Capas de la aplicación

| Capa | Responsabilidad |
|---|---|
| Presentación | Interfaz HTML, CSS y JavaScript |
| Aplicación | Servlets y servicios REST |
| Seguridad | Autenticación, sesiones y validaciones |
| Acceso a datos | Clases DAO y JDBC |
| Persistencia | Base de datos MySQL |
| Infraestructura | Servidor GlassFish |
| Desarrollo | NetBeans, Java y Maven |
| Control de versiones | Git y GitHub |
| Integración continua | GitHub Actions y JUnit |
| Gestión de actividades | Zube e Issues |

GlassFish proporciona el servidor de aplicaciones y
el servicio HTTP necesario para ejecutar Artfolio.

No se requiere instalar un servidor web independiente
para la implementación local.

[Volver al contenido](#contenido)

<a id="requerimientos"></a>

## 6. ✳ Requerimientos técnicos

### Software

| Tecnología | Versión o función |
|---|---|
| Apache NetBeans | 31 |
| Java JDK | 25 |
| Jakarta EE | 11 |
| GlassFish | 8.0.0 |
| Maven | 3.9.x recomendado |
| MySQL Server | 8.x |
| MySQL Workbench | Opcional |
| Git | Control de versiones |
| GitHub | Repositorio remoto |
| GitHub Actions | Integración continua |
| Zube | Gestión de actividades |
| HTML5 | Estructura |
| CSS3 | Diseño visual |
| JavaScript | Interactividad |
| JDBC | Conexión con MySQL |
| REST | Servicios web |

### Dependencias adicionales

Las dependencias se administran mediante Maven
en el archivo `pom.xml`.

| Dependencia | Versión |
|---|---|
| Jakarta EE API | 11.0.0 |
| MySQL Connector/J | 9.3.0 |
| JUnit Jupiter | 5.11.4 |
| Maven Compiler Plugin | 3.14.1 |
| Maven WAR Plugin | 3.4.0 |
| Maven Surefire Plugin | 3.5.2 |

La API Jakarta EE es proporcionada por el servidor
de aplicaciones.

### Hardware recomendado

| Componente | Recomendación |
|---|---|
| Procesador | 64 bits, 4 núcleos |
| Memoria RAM | 8 GB o superior |
| Almacenamiento disponible | 10 GB |
| Sistema operativo | Windows 10/11 de 64 bits |
| Navegador | Chrome, Edge o Firefox actualizado |

Estos valores son recomendaciones para un ambiente
de desarrollo local, no requisitos mínimos certificados.

### Puertos de comunicación

| Servicio | Puerto predeterminado |
|---|---|
| GlassFish HTTP | 8080 |
| GlassFish administración | 4848 |
| MySQL | 3306 |

### Recursos oficiales

- Java: https://jdk.java.net/
- NetBeans: https://netbeans.apache.org/
- GlassFish: https://glassfish.org/
- MySQL: https://dev.mysql.com/downloads/
- Maven: https://maven.apache.org/
- Git: https://git-scm.com/
- GitHub: https://github.com/

[Volver al contenido](#contenido)

<a id="estructura"></a>

## 7. ✿ Estructura del proyecto

```text
Artfolio/
├── .github/
│   └── workflows/
│       └── maven.yml
├── pom.xml
├── artfoliio_db.sql
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/artfolio/
│   │   │       ├── config/
│   │   │       ├── dao/
│   │   │       ├── filter/
│   │   │       ├── resources/
│   │   │       ├── security/
│   │   │       └── servlet/
│   │   └── webapp/
│   │       ├── css/
│   │       ├── js/
│   │       ├── WEB-INF/
│   │       │   └── views/
│   │       │       └── admin/
│   │       │           ├── dashboard.html
│   │       │           ├── editor.html
│   │       │           ├── mis-obras.html
│   │       │           └── mis-enlaces.html
│   │       ├── index.html
│   │       ├── artista.html
│   │       ├── enlaces.html
│   │       ├── login.html
│   │       └── registro.html
│   └── test/
│       └── java/
│           └── com/artfolio/security/
│               └── PasswordUtilTest.java
└── README.md
```

<a id="base-datos"></a>

## 8. 🌷 Base de datos

Nombre de la base de datos:

`artfoliio_db`

### Tablas principales

| Tabla | Función |
|---|---|
| artistas | Cuentas y perfiles artísticos |
| obras | Obras y proyectos |
| enlaces | Enlaces personalizados |
| configuracion_perfil | Personalización visual |

### Modelo entidad-relación simplificado

```mermaid
erDiagram
    ARTISTAS ||--o{ OBRAS : publica
    ARTISTAS ||--o{ ENLACES : administra
    ARTISTAS ||--o| CONFIGURACION_PERFIL : personaliza
```

El esquema de la base de datos se encuentra disponible
en el siguiente archivo:

[Descargar esquema SQL](./artfoliio_db.sql)

El archivo contiene la estructura necesaria para
implementar la base de datos del proyecto.

Los usuarios deben registrar sus propias cuentas
después de instalar la aplicación.

[Volver al contenido](#contenido)

<a id="instalacion"></a>

## 9. ☀️ Instalación del ambiente de desarrollo

### Paso 1. Instalar Java

Instalar JDK 25 y configurar la variable `JAVA_HOME`
con la ruta correspondiente a la instalación.

Agregar el directorio `bin` de Java a la variable PATH.

Verificar la instalación:

```bash
java -version
```

### Paso 2. Instalar Apache NetBeans

Instalar Apache NetBeans 31.

Utilizar una versión de Java compatible con el IDE
y configurar JDK 25 como plataforma de compilación
del proyecto Artfolio.

### Paso 3. Instalar GlassFish

Descargar GlassFish 8 y descomprimir sus archivos.

En NetBeans:

1. Abrir la pestaña Services.
2. Seleccionar Servers.
3. Seleccionar Add Server.
4. Elegir GlassFish Server.
5. Indicar la ubicación de GlassFish.
6. Configurar el servidor para utilizar JDK 25.
7. Finalizar el registro.

### Paso 4. Instalar MySQL

Instalar MySQL Server 8.

Durante la instalación:

1. Configurar el puerto 3306.
2. Establecer una contraseña segura.
3. Iniciar el servicio MySQL.
4. Instalar MySQL Workbench si se desea utilizar
   una interfaz gráfica de administración.

### Paso 5. Instalar Maven y Git

Verificar las instalaciones:

```bash
mvn -version
git --version
```

NetBeans también permite utilizar su integración
con Maven para compilar el proyecto.

### Paso 6. Obtener el código fuente

El repositorio se encuentra en:

https://github.com/AndreaAN3/Artfolio

Si el repositorio es privado, se requiere autorización
de acceso antes de clonarlo.

```bash
git clone https://github.com/AndreaAN3/Artfolio.git
cd Artfolio
git checkout master
```

### Paso 7. Importar la base de datos

Desde MySQL Workbench:

1. Conectarse al servidor MySQL.
2. Seleccionar File.
3. Seleccionar Open SQL Script.
4. Abrir `artfoliio_db.sql`.
5. Ejecutar el script.
6. Actualizar la sección Schemas.
7. Verificar la existencia de `artfoliio_db`
   y sus cuatro tablas.

Si el esquema no se crea automáticamente, ejecutar:

```sql
CREATE DATABASE IF NOT EXISTS artfoliio_db
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;

USE artfoliio_db;
```

Después ejecutar las instrucciones de creación
de tablas contenidas en el archivo SQL.

### Paso 8. Configurar las credenciales

En Windows PowerShell:

```powershell
[Environment]::SetEnvironmentVariable(
    "ARTFOLIO_DB_PASSWORD",
    "TU_CONTRASEÑA_MYSQL",
    "User"
)
```

Reemplazar el valor de ejemplo por la contraseña
real de la instalación local.

Reiniciar NetBeans y GlassFish para que puedan
reconocer la variable de entorno.

### Paso 9. Abrir Artfolio

En NetBeans:

1. Seleccionar File.
2. Seleccionar Open Project.
3. Abrir la carpeta Artfolio.
4. Esperar la resolución de dependencias Maven.
5. Seleccionar GlassFish 8 como servidor.
6. Ejecutar Clean and Build.
7. Ejecutar Run Project.

### Paso 10. Acceder a la aplicación

Abrir:

http://localhost:8080/Artfolio/

La dirección puede variar según el contexto
configurado en GlassFish.

[Volver al contenido](#contenido)

<a id="configuracion"></a>

## 10. ♡ Configuración del producto

### Archivos principales

| Archivo | Responsabilidad |
|---|---|
| pom.xml | Dependencias, compilación y empaquetado |
| ConexionDB.java | Conexión JDBC con MySQL |
| JakartaRestConfiguration.java | Configuración REST |
| AutenticacionFilter.java | Protección de rutas privadas |
| PasswordUtil.java | Seguridad de contraseñas |
| styles.css | Identidad visual |
| artfolio.js | Interacciones de la interfaz |
| maven.yml | Integración continua |

### Configuración de Java

El proyecto utiliza Java 25 como versión objetivo
de compilación.

La propiedad correspondiente se establece en
el archivo `pom.xml`.

```xml
<maven.compiler.release>25</maven.compiler.release>
```

El tipo de empaquetado es WAR.

```xml
<packaging>war</packaging>
```

### Configuración de MySQL

La conexión local utiliza:

```text
Servidor: 127.0.0.1
Puerto: 3306
Base de datos: artfoliio_db
Usuario: root
Contraseña: variable de entorno
```

URL JDBC:

```text
jdbc:mysql://127.0.0.1:3306/artfoliio_db?serverTimezone=UTC&sslMode=DISABLED
```

Variable de entorno:

```text
ARTFOLIO_DB_PASSWORD
```

La configuración actual está orientada a un
ambiente local controlado.

Para un despliegue público se recomienda utilizar
un usuario de base de datos dedicado, privilegios
limitados, conexiones cifradas y HTTPS.

### Configuración del servidor

| Parámetro | Valor |
|---|---|
| Servidor | GlassFish 8 |
| Java | JDK 25 |
| Puerto HTTP | 8080 |
| Puerto administrativo | 4848 |
| Contexto recomendado | /Artfolio |
| Formato de despliegue | WAR |

### Configuración de integración continua

El archivo:

`.github/workflows/maven.yml`

establece el flujo de integración continua de Artfolio.

GitHub Actions permite:

- Descargar el código fuente.
- Configurar Java 25.
- Resolver dependencias Maven.
- Ejecutar pruebas JUnit.
- Consultar los resultados de cada ejecución.

El flujo se ejecuta ante cambios y pull requests
en las ramas configuradas.

[Volver al contenido](#contenido)

<a id="pruebas"></a>

## 11. ✿ Pruebas del sistema

### Pruebas automatizadas

El proyecto incorpora JUnit Jupiter para comprobar
el funcionamiento de las operaciones de seguridad
de contraseñas.

Archivo de prueba:

```text
src/test/java/com/artfolio/security/PasswordUtilTest.java
```

La prueba verifica:

- Generación de un hash.
- Diferencia entre contraseña y hash.
- Validación de una contraseña correcta.
- Rechazo de una contraseña incorrecta.

Ejecutar desde la carpeta del proyecto:

```bash
mvn clean test
```

También es posible ejecutar las pruebas desde
NetBeans mediante la opción Test.

Los resultados de integración continua pueden
consultarse en:

[GitHub Actions](../../actions)

### Pruebas funcionales manuales

Antes de ejecutar las pruebas:

1. Iniciar MySQL.
2. Iniciar GlassFish.
3. Ejecutar Artfolio.
4. Abrir la aplicación en el navegador.
5. Utilizar una cuenta de prueba.

| ID | Prueba | Resultado esperado |
|---|---|---|
| CP01 | Abrir página principal | Interfaz pública disponible |
| CP02 | Registrar artista | Cuenta creada correctamente |
| CP03 | Iniciar sesión | Acceso al panel privado |
| CP04 | Credenciales incorrectas | Acceso rechazado |
| CP05 | Editar nombre y biografía | Perfil actualizado |
| CP06 | Cambiar avatar y color | Vista previa actualizada |
| CP07 | Guardar personalización | Cambios almacenados |
| CP08 | Recargar editor | Personalización conservada |
| CP09 | Registrar obra | Obra almacenada |
| CP10 | Editar obra | Información actualizada |
| CP11 | Publicar obra | Visible en el área pública |
| CP12 | Guardar borrador | No visible públicamente |
| CP13 | Filtrar categorías | Obras correspondientes |
| CP14 | Registrar enlace | Enlace almacenado |
| CP15 | Editar y ordenar enlaces | Información actualizada |
| CP16 | Consultar perfil público | Perfil personalizado visible |
| CP17 | Consultar página de enlaces | Enlaces disponibles |
| CP18 | Cerrar sesión | Sesión finalizada |
| CP19 | Acceder sin autenticación | Acceso privado restringido |
| CP20 | Probar diseño móvil | Interfaz adaptable |

La tabla funciona como guía de verificación manual
para la instalación y evaluación del producto.

[Volver al contenido](#contenido)

<a id="implementacion"></a>

## 12. ✳ Implementación local del producto

Artfolio se entrega como una aplicación web
empaquetada en formato WAR.

No es obligatorio utilizar un proveedor de
hospedaje en la nube.

### Generar el archivo WAR

Desde NetBeans:

1. Abrir el proyecto Artfolio.
2. Seleccionar Clean and Build.
3. Esperar el mensaje BUILD SUCCESS.
4. Abrir la carpeta del proyecto.
5. Localizar el directorio `target`.

También puede generarse mediante Maven:

```bash
mvn clean package
```

Archivo esperado:

```text
target/Artfolio-1.0-SNAPSHOT.war
```

### Descargar la aplicación

Las versiones y archivos de implementación
se administran mediante GitHub Releases.

[Consultar versiones de Artfolio](../../releases)

### Implementación sin NetBeans

Para ejecutar el WAR no es necesario instalar
el ambiente de desarrollo completo.

Se requiere:

- JDK 25.
- GlassFish 8.
- MySQL Server 8.
- Archivo WAR.
- Script SQL.
- Variable de entorno de conexión.

### Paso 1. Preparar la base de datos

Importar `artfoliio_db.sql` en MySQL.

Configurar `ARTFOLIO_DB_PASSWORD` con la contraseña
correspondiente a la instalación.

### Paso 2. Iniciar GlassFish

Desde la carpeta `bin` de GlassFish, ejecutar:

```bash
asadmin start-domain domain1
```

En Windows puede utilizarse:

```powershell
.\asadmin.bat start-domain domain1
```

El nombre del dominio puede variar según
la instalación del servidor.

### Paso 3. Abrir la consola administrativa

http://localhost:4848/

### Paso 4. Desplegar el WAR

1. Seleccionar Applications.
2. Seleccionar Deploy.
3. Seleccionar el archivo WAR.
4. Configurar el Context Root como `Artfolio`.
5. Confirmar el despliegue.
6. Verificar que la aplicación esté habilitada.

Como alternativa, utilizar:

```bash
asadmin deploy --contextroot Artfolio Artfolio-1.0-SNAPSHOT.war
```

Ejecutar el comando indicando la ruta real
del archivo WAR.

### Paso 5. Verificar la implementación

Abrir:

http://localhost:8080/Artfolio/

Registrar una cuenta de prueba y comprobar
el funcionamiento de los módulos principales.

### Solución de problemas

| Problema | Solución sugerida |
|---|---|
| Error de conexión MySQL | Verificar servicio y puerto |
| Credenciales incorrectas | Revisar variable de entorno |
| Tabla inexistente | Importar el esquema SQL |
| Error 404 | Verificar despliegue y contexto |
| Error de versión Java | Configurar JDK 25 |
| Puerto ocupado | Revisar procesos y configuración |
| Editor no disponible | Verificar versión actualizada y sesión |
| Dependencias no disponibles | Revisar configuración Maven |

[Volver al contenido](#contenido)

<a id="manual-usuario"></a>

## 13. 🎨 Manual de usuario final

### 13.1. Acceder a Artfolio

Abrir la dirección de la aplicación desde
un navegador web compatible.

La página principal permite explorar artistas
y sus contenidos públicos.

No se requiere una cuenta para consultar
los perfiles publicados.

### 13.2. Explorar artistas

1. Acceder a la página principal.
2. Consultar los artistas disponibles.
3. Seleccionar un perfil.
4. Explorar su información y sus obras.

### 13.3. Consultar la galería

1. Acceder al perfil del artista.
2. Consultar las obras publicadas.
3. Seleccionar una categoría cuando corresponda.
4. Explorar el contenido artístico disponible.

Las categorías incluyen ilustraciones, fotografía,
diseño digital, animación y diseño gráfico.

### 13.4. Consultar enlaces

1. Acceder al perfil artístico.
2. Seleccionar la página de enlaces.
3. Consultar las redes sociales y recursos disponibles.
4. Seleccionar el enlace deseado.

### 13.5. Crear una cuenta

1. Seleccionar la opción de registro.
2. Completar los campos solicitados.
3. Proporcionar una contraseña válida.
4. Confirmar el registro.
5. Acceder mediante las credenciales creadas.

### 13.6. Iniciar sesión

1. Abrir la página de inicio de sesión.
2. Introducir las credenciales.
3. Confirmar el acceso.
4. Consultar el panel administrativo.

### 13.7. Compartir un perfil

Acceder al perfil público y utilizar las opciones
de compartir disponibles o copiar su dirección.

### 13.8. Cerrar sesión

Seleccionar la opción de cierre de sesión
al terminar de utilizar el área privada.

[Volver al contenido](#contenido)

<a id="manual-admin"></a>

## 14. 🎀 Manual de administrador

El administrador de Artfolio corresponde al
artista autenticado que administra su propio
perfil, obras y enlaces.

La versión actual no incorpora un rol de
superadministrador global.

### 14.1. Panel administrativo

Después de iniciar sesión, el artista puede
acceder a los módulos privados.

El panel permite administrar:

- Información personal.
- Identidad visual.
- Obras artísticas.
- Enlaces personalizados.

### 14.2. Editor visual

1. Iniciar sesión.
2. Abrir el editor visual.
3. Modificar el nombre artístico.
4. Escribir o actualizar la biografía.
5. Personalizar el mensaje de bienvenida.
6. Seleccionar un avatar.
7. Seleccionar un color.
8. Consultar la vista previa en tiempo real.
9. Seleccionar Guardar cambios.

La configuración se almacena en MySQL.

### 14.3. Restablecer personalización

1. Abrir el editor visual.
2. Seleccionar Restablecer.
3. Confirmar la operación.

Se restauran los valores visuales correspondientes
al avatar, color y mensaje de bienvenida.

El nombre, la biografía, las obras y los enlaces
se conservan.

### 14.4. Registrar una obra

1. Acceder al módulo Mis obras.
2. Seleccionar la opción para agregar una obra.
3. Completar la información solicitada.
4. Seleccionar una categoría.
5. Proporcionar la URL del contenido multimedia.
6. Seleccionar el estado correspondiente.
7. Guardar la obra.

La versión actual utiliza referencias mediante URL
para el contenido multimedia.

### 14.5. Editar una obra

1. Abrir Mis obras.
2. Seleccionar la obra correspondiente.
3. Modificar la información.
4. Guardar los cambios.

### 14.6. Publicar obras y administrar borradores

Las obras publicadas pueden consultarse desde
el perfil público.

Los borradores permanecen en el área privada
hasta que el artista decida publicarlos.

### 14.7. Eliminar una obra

1. Seleccionar la obra correspondiente.
2. Elegir la opción de eliminación.
3. Confirmar la operación cuando se solicite.

### 14.8. Administrar enlaces

1. Acceder a Mis enlaces.
2. Agregar un enlace.
3. Completar el nombre y la dirección URL.
4. Guardar la información.
5. Modificar el orden cuando sea necesario.
6. Editar o eliminar enlaces existentes.

### 14.9. Personalizar la página de enlaces

Acceder a las opciones de personalización
disponibles en el módulo de enlaces.

Guardar los cambios y consultar el resultado
desde la página pública.

### 14.10. Verificar el perfil público

Después de guardar los cambios:

1. Abrir el perfil público.
2. Comprobar la información actualizada.
3. Consultar las obras publicadas.
4. Verificar los enlaces.
5. Comprobar la apariencia visual.

### 14.11. Administración técnica

El responsable de la instalación debe:

- Mantener disponible el servicio MySQL.
- Administrar el servidor GlassFish.
- Proteger las credenciales.
- Realizar respaldos periódicos.
- Verificar los registros de errores.
- Aplicar actualizaciones de seguridad.
- Revisar los resultados de integración continua.

### Respaldo de la base de datos

Ejecutar desde una terminal con MySQL disponible:

```bash
mysqldump -u root -p artfoliio_db > respaldo_artfolio.sql
```

La contraseña se solicita de manera interactiva.

El respaldo debe conservarse en un lugar seguro
y no publicarse si contiene información personal.

[Volver al contenido](#contenido)

<a id="api"></a>

## 15. ✳ Servicios API

Las rutas se presentan de manera relativa
al contexto de la aplicación.

### Servicios públicos

| Método | Endpoint |
|---|---|
| GET | /api/publico/artistas |
| GET | /api/publico/perfil?id=1 |
| GET | /api/publico/enlaces?id=1 |
| GET | /resources/obras |
| GET | /resources/obras?artistaId=1 |

El identificador debe corresponder a un artista
existente en la base de datos.

### Servicios privados

| Métodos | Endpoint |
|---|---|
| GET, PUT | /api/privado/perfil |
| GET, POST, PUT, DELETE | /api/privado/obras |
| GET, POST, PUT, DELETE | /api/privado/enlaces |
| GET, PUT, DELETE | /api/privado/configuracion |

Los servicios privados requieren una sesión autenticada.

Las operaciones de modificación requieren
el encabezado de protección CSRF correspondiente.

<a id="seguridad"></a>

## 16. 🔒 Seguridad

Artfolio incorpora mecanismos de seguridad
orientados a proteger la información del artista.

- Autenticación mediante sesiones.
- Almacenamiento de contraseñas mediante hashes.
- Protección de rutas administrativas.
- Validación de formularios.
- Consultas parametrizadas mediante JDBC.
- Protección CSRF en operaciones privadas.
- Validación de propiedad de obras y enlaces.
- Separación entre información pública y privada.
- Credenciales MySQL mediante variables de entorno.

La configuración actual corresponde a una
implementación local.

Un despliegue público requiere medidas adicionales
de seguridad, cifrado y administración de infraestructura.

<a id="identidad"></a>

## 17. 🎀 Identidad visual

La identidad visual de Artfolio busca transmitir
creatividad, personalidad y libertad artística.

- Estética retro kawaii.
- Dirección visual playful hybrid.
- Colores pastel personalizables.
- Stickers y elementos decorativos.
- Microinteracciones.
- Tipografía expresiva.
- Diseño responsive.

La personalización permite que cada artista
construya una identidad propia dentro de la plataforma.

<a id="gestion"></a>

## 18. ♡ Gestión del proyecto

El desarrollo se organiza en cuatro fases:

1. Inicio.
2. Planteamiento.
3. Ejecución.
4. Resultados.

Se utiliza Git y GitHub para el seguimiento
de cambios, administración de tareas y publicación
de versiones.

### Ramas principales

| Rama | Propósito |
|---|---|
| master | Versión estable |
| develop | Integración de cambios |
| feature/interfaz | Desarrollo de funcionalidades |

### Recursos del proyecto

- [Repositorio](../../)
- [Issues](../../issues)
- [Milestones](../../milestones)
- [Ramas](../../branches)
- [Commits](../../commits/master)
- [Pull Requests](../../pulls)
- [Pull Requests cerrados](../../pulls?q=is%3Apr+is%3Aclosed)
- [Etiquetas de Issues](../../labels)
- [Versiones](../../releases)
- [Tags](../../tags)
- [Integración continua](../../actions)

### Gestión de actividades

Se utiliza GitHub Issues y Zube para organizar
las actividades de desarrollo.

Las tareas se clasifican mediante etiquetas,
descripciones, estimaciones y milestones.

### Integración continua

Se evaluó Travis CI como herramienta de
integración continua.

Debido a las restricciones de acceso al plan
disponible, se implementó GitHub Actions como
alternativa para ejecutar las pruebas JUnit.

[Volver al contenido](#contenido)

<a id="contribucion"></a>

## 19. ✿ Guía de contribución

Las contribuciones deben mantener la estabilidad,
seguridad e identidad visual de Artfolio.

### Paso 1. Obtener acceso

Solicitar acceso al repositorio cuando sea privado.

### Paso 2. Clonar el repositorio

```bash
git clone https://github.com/AndreaAN3/Artfolio.git
cd Artfolio
```

### Paso 3. Actualizar develop

```bash
git checkout develop
git pull origin develop
```

### Paso 4. Crear una rama de trabajo

```bash
git checkout -b feature/nueva-funcionalidad
```

### Paso 5. Realizar los cambios

Implementar la mejora o corrección correspondiente.

Mantener la estructura del proyecto y evitar
modificar componentes no relacionados con la tarea.

### Paso 6. Ejecutar las pruebas

```bash
mvn clean test
```

Comprobar también el funcionamiento manual
de los módulos modificados.

### Paso 7. Registrar los cambios

```bash
git status
git add .
git commit -m "feat: agregar nueva funcionalidad"
```

Revisar los archivos antes de agregarlos para
evitar publicar credenciales o datos personales.

### Convenciones de commits

| Prefijo | Propósito |
|---|---|
| feat | Nueva funcionalidad |
| fix | Corrección de errores |
| docs | Documentación |
| style | Cambios visuales |
| refactor | Reorganización de código |
| test | Pruebas |
| chore | Mantenimiento |
| ci | Integración continua |

### Paso 8. Publicar la rama

```bash
git push -u origin feature/nueva-funcionalidad
```

### Paso 9. Crear un Pull Request

Desde GitHub:

1. Abrir Pull Requests.
2. Seleccionar New Pull Request.
3. Seleccionar develop como rama base.
4. Seleccionar la rama de trabajo.
5. Escribir un título descriptivo.
6. Explicar los cambios realizados.
7. Relacionar el Issue correspondiente.
8. Crear el Pull Request.

### Paso 10. Esperar la revisión

El colaborador debe esperar:

- La ejecución de las pruebas automatizadas.
- La revisión de los cambios.
- La resolución de observaciones.
- La autorización del responsable del proyecto.

No debe realizar el merge sin la revisión
correspondiente.

### Paso 11. Integrar los cambios

Después de la aprobación, el responsable
integra la rama de trabajo en develop.

Las versiones estables se integran posteriormente
en master mediante un Pull Request.

### Reglas de contribución

- No publicar contraseñas.
- No publicar datos personales.
- Mantener la compatibilidad con Java 25.
- Respetar la arquitectura del proyecto.
- Documentar nuevas funcionalidades.
- Ejecutar pruebas antes de integrar cambios.
- Mantener la compatibilidad con MySQL.
- Respetar la identidad visual de Artfolio.

[Volver al contenido](#contenido)

<a id="versiones"></a>

## 20. ✿ Versiones

### v1.0.0

Primera versión funcional de Artfolio
para ejecución local.

Incluye los módulos principales de autenticación,
personalización, administración, publicación de
obras y persistencia de información.

### v1.0.1 — Versión de entrega final

Versión prevista para el cierre del proyecto.

Incluye:

- Corrección de la interfaz del editor visual.
- Documentación técnica ampliada.
- Manual de usuario final.
- Manual de administrador.
- Guía de instalación.
- Guía de contribución.
- Integración continua mediante GitHub Actions.
- Archivos de implementación local.

Las versiones publicadas se encuentran en:

[GitHub Releases](../../releases)

<a id="roadmap"></a>

## 21. 🌱 Roadmap

Las siguientes funcionalidades corresponden
a mejoras futuras y no forman parte de la
versión funcional actual.

| Mejora | Prioridad propuesta |
|---|---|
| Despliegue en servidor público | Alta |
| Carga directa de imágenes | Alta |
| Carga de archivos multimedia | Alta |
| Ampliación de pruebas automatizadas | Alta |
| Recuperación de contraseña | Media |
| Estadísticas de visitas | Media |
| Nuevos temas visuales | Media |
| Mayor personalización de perfiles | Media |
| Dominios personalizados | Baja |
| Funcionalidades de comunidad artística | Baja |

### Evolución propuesta

```mermaid
flowchart LR
    A[v1.0.0 Version inicial] --> B[v1.0.1 Entrega final]
    B --> C[v1.1 Mejoras funcionales]
    C --> D[v1.2 Multimedia y personalizacion]
    D --> E[v2.0 Plataforma publica]
```

Las versiones futuras están sujetas a la
evaluación de necesidades, recursos disponibles
y prioridades del proyecto.

[Volver al contenido](#contenido)

<a id="demo"></a>

## 22. 🎬 Video de demostración

El video de demostración presenta el
funcionamiento de los módulos principales
de Artfolio.

### Contenido de la demostración

1. Presentación del proyecto.
2. Página principal.
3. Registro e inicio de sesión.
4. Panel administrativo.
5. Editor visual.
6. Personalización en tiempo real.
7. Administración de obras.
8. Administración de enlaces.
9. Perfil público.
10. Persistencia de información.
11. Diseño responsive.
12. Repositorio e integración continua.

**Video:** pendiente de incorporar al finalizar
la grabación.

<a id="resultados"></a>

## 23. ♡ Resultados y conclusión

El desarrollo de Artfolio permitió integrar
herramientas tecnológicas para la construcción
de una aplicación web artística.

La solución incorpora funcionalidades de
autenticación, personalización visual,
administración de contenidos y persistencia
de información mediante MySQL.

La utilización de GitHub permitió mantener
un historial de cambios, organizar actividades
y administrar versiones del producto.

La integración continua mediante GitHub Actions
incorpora la ejecución automatizada de pruebas
de seguridad de contraseñas.

La documentación facilita la instalación,
configuración, mantenimiento y utilización
de la aplicación.

Artfolio constituye una base funcional para
la evolución de una plataforma artística
orientada a creadores digitales.

<a id="autora"></a>

## 24. ☀️ Autora

**a sunny**

Proyecto académico y plataforma artística personal.

Repositorio:

https://github.com/AndreaAN3/Artfolio

---

Made with ♡ for creative souls.

**Artfolio © 2026**

[Volver al contenido](#contenido)
