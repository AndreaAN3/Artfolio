
# ✳ Artfolio

### A little corner of the internet for creative souls.

![Version](https://img.shields.io/badge/version-1.0.1-e8ddff)
![Java](https://img.shields.io/badge/Java-25-ffd4e7)
![Jakarta EE](https://img.shields.io/badge/Jakarta_EE-11-d9edff)
![GlassFish](https://img.shields.io/badge/GlassFish-8-c8e7df)
![MySQL](https://img.shields.io/badge/MySQL-8-ffe5b4)
![Maven](https://img.shields.io/badge/Maven-WAR-e8ddff)
![Build](https://github.com/AndreaAN3/Artfolio/actions/workflows/maven.yml/badge.svg?branch=master)

Artfolio es una plataforma web para crear, administrar
y personalizar portafolios artísticos digitales.

Un espacio donde el arte, la creatividad y la tecnología
se encuentran para construir identidades únicas.

---

## ♡ Información del proyecto

| Información | Descripción |
|---|---|
| Proyecto | Artfolio |
| Organización | Estudio Creativo Aurora |
| Autora | a sunny |
| Materia | Taller de productividad basada en herramientas tecnológicas |
| Modalidad | Proyecto individual |
| Periodo | Noviembre – diciembre de 2026 |
| Versión de entrega | v1.0.1 |
| Implementación | Local |
| Distribución | Archivo WAR mediante GitHub Releases |

---

<a id="contenido"></a>

## 📚 Tabla de contenidos

1. [Resumen ejecutivo](#resumen)
2. [Problema identificado](#problema)
3. [Solución desarrollada](#solucion)
4. [Funcionalidades](#funcionalidades)
5. [Arquitectura](#arquitectura)
6. [Requerimientos técnicos](#requerimientos)
7. [Estructura del proyecto](#estructura)
8. [Base de datos](#base-datos)
9. [Instalación](#instalacion)
10. [Configuración](#configuracion)
11. [Pruebas](#pruebas)
12. [Implementación del producto](#implementacion)
13. [Manual de usuario final](#manual-usuario)
14. [Manual de administrador](#manual-admin)
15. [Servicios API](#api)
16. [Seguridad](#seguridad)
17. [Identidad visual](#identidad)
18. [Administración del proyecto](#gestion)
19. [Guía de contribución](#contribucion)
20. [Versiones y entregables](#versiones)
21. [Roadmap](#roadmap)
22. [Video de demostración](#demo)
23. [Resultados y cumplimiento](#resultados)
24. [Autora](#autora)



## 📚 Documentación del proyecto

La documentación técnica y funcional de Artfolio se encuentra centralizada en la Wiki oficial del repositorio.

| Documento | Descripción | Acceso |
|---|---|---|
| Wiki principal | Índice general de documentación | [Consultar](https://github.com/AndreaAN3/Artfolio/wiki) |
| Requerimientos técnicos | Tecnologías, versiones y dependencias | [Consultar](https://github.com/AndreaAN3/Artfolio/wiki/1.-Requerimientos%E2%80%90tecnicos) |
| Manual de instalación | Preparación del ambiente e implementación | [Consultar](https://github.com/AndreaAN3/Artfolio/wiki/2.-Manual%E2%80%90de%E2%80%90instalacion) |
| Manual de configuración | Configuración del servidor y base de datos | [Consultar](https://github.com/AndreaAN3/Artfolio/wiki/3.-Manual%E2%80%90de%E2%80%90configuracion) |
| Manual de usuario final | Uso de las funcionalidades públicas | [Consultar](https://github.com/AndreaAN3/Artfolio/wiki/5.-Manual%E2%80%90de%E2%80%90usuario%E2%80%90final) |
| Manual de administrador | Administración de perfiles, obras y enlaces | [Consultar](https://github.com/AndreaAN3/Artfolio/wiki/6.-Manual%E2%80%90de%E2%80%90administrador) |
| Guía de contribución | Ramas, commits y Pull Requests | [Consultar](https://github.com/AndreaAN3/Artfolio/wiki/7.-Guia%E2%80%90de%E2%80%90contribucion) |
| Roadmap | Mejoras y requerimientos futuros | [Consultar](https://github.com/AndreaAN3/Artfolio/wiki/8.-Roadmap) |


---

<a id="resumen"></a>

## 1. Resumen ejecutivo

Artfolio es una plataforma web artística desarrollada
para el caso de estudio Estudio Creativo Aurora.

Su objetivo consiste en proporcionar a artistas digitales
un espacio centralizado donde puedan presentar sus obras,
personalizar su identidad visual y administrar sus
enlaces profesionales.

La plataforma integra una interfaz pública y un área
privada de administración, permitiendo que cada artista
gestione su propio contenido.

El proyecto fue desarrollado utilizando Java, Jakarta EE,
GlassFish, MySQL, Maven, HTML, CSS y JavaScript.

Además de su finalidad académica, Artfolio fue concebido
como una base tecnológica con posibilidades de evolución
hacia una plataforma artística de uso real.

---

<a id="problema"></a>

## 2. Problema identificado

Los artistas digitales utilizan diferentes plataformas
para publicar sus proyectos, compartir enlaces y
presentar sus portafolios profesionales.

Esta situación puede generar:

- Dispersión de información.
- Dependencia de plataformas externas.
- Limitaciones de personalización.
- Dificultades para mantener una identidad visual.
- Falta de centralización de proyectos y enlaces.
- Limitaciones en la administración de contenidos.

Estudio Creativo Aurora requiere una solución que permita
integrar estas actividades en un mismo espacio digital.

---

<a id="solucion"></a>

## 3. Solución desarrollada

Artfolio proporciona una plataforma web que centraliza
la presentación artística y la administración de
contenidos digitales.

La solución permite:

- Crear perfiles artísticos personalizados.
- Organizar obras mediante categorías.
- Administrar enlaces profesionales.
- Personalizar la apariencia del perfil.
- Visualizar cambios en tiempo real.
- Publicar y administrar proyectos.
- Conservar información mediante MySQL.
- Separar las funcionalidades públicas y privadas.

La aplicación incorpora una arquitectura modular,
facilitando su mantenimiento y evolución.

---

<a id="funcionalidades"></a>

## 4. Funcionalidades

### Área pública

- Página principal de Artfolio.
- Directorio de artistas.
- Perfiles artísticos públicos.
- Galería de obras.
- Consulta de proyectos por categorías.
- Página personalizada de enlaces.
- Diseño adaptable a diferentes pantallas.

### Área privada

- Registro de artistas.
- Inicio y cierre de sesión.
- Panel administrativo.
- Editor visual con vista previa.
- Personalización del nombre artístico.
- Edición de biografía.
- Personalización de avatar y colores.
- Mensaje de bienvenida.
- Guardado de preferencias visuales.
- Restablecimiento de configuración visual.
- Creación, edición y eliminación de obras.
- Administración de publicaciones y borradores.
- Creación, edición y eliminación de enlaces.
- Organización de enlaces.

### Categorías artísticas

| Categoría | Contenido |
|---|---|
| Ilustraciones | Arte e ilustración digital |
| Fotografía | Proyectos fotográficos |
| Diseño digital | Composiciones y proyectos digitales |
| Animación | Proyectos audiovisuales y animados |
| Diseño gráfico | Identidad visual y comunicación gráfica |

La versión actual utiliza referencias mediante URL
para los contenidos multimedia.

La carga directa de archivos se contempla como una
funcionalidad futura.

---

<a id="arquitectura"></a>

## 5. Arquitectura del sistema

Artfolio utiliza una arquitectura por capas que separa
la presentación, lógica de aplicación, seguridad,
servicios y persistencia.

```mermaid
flowchart TD
    U[Usuario o artista] --> B[Navegador web]
    B --> F[HTML CSS JavaScript]
    F --> G[GlassFish 8]
    G --> S[Servlets y API REST]
    S --> A[Autenticacion y seguridad]
    A --> D[DAO y JDBC]
    D --> M[(MySQL 8)]

    N[NetBeans 31] --> V[Maven]
    V --> W[Archivo WAR]
    W --> G

    N --> R[Repositorio GitHub]
    R --> C[GitHub Actions]
    C --> T[Pruebas JUnit]
    R --> Z[GitHub Issues y Zube]
    R --> L[GitHub Releases]
```

### Componentes de la arquitectura

| Capa | Responsabilidad |
|---|---|
| Presentación | Interfaz HTML, CSS y JavaScript |
| Servidor web | Servicio HTTP proporcionado por GlassFish |
| Servidor de aplicaciones | Ejecución de componentes Jakarta EE |
| Servicios | Servlets y recursos REST |
| Seguridad | Autenticación, sesiones y validaciones |
| Acceso a datos | DAO y JDBC |
| Persistencia | MySQL |
| Compilación | Maven |
| Repositorio | GitHub |
| Integración continua | GitHub Actions |
| Gestión del proyecto | GitHub Issues y Zube |

GlassFish proporciona tanto el servidor de aplicaciones
como el servicio HTTP, por lo que no se requiere un
servidor web independiente para la implementación local.

---

<a id="requerimientos"></a>

## 6. Requerimientos técnicos

### Software

| Tecnología | Versión |
|---|---|
| Apache NetBeans | 31 |
| Java JDK | 25 |
| Jakarta EE | 11 |
| GlassFish | 8.0.0 |
| MySQL Server | 8.x |
| Maven | 3.9.x recomendado |
| Git | Versión compatible |
| MySQL Workbench | Opcional |
| Navegador web | Versión actualizada |

### Dependencias Maven

| Dependencia | Versión |
|---|---|
| Jakarta EE API | 11.0.0 |
| MySQL Connector/J | 9.3.0 |
| JUnit Jupiter | 5.11.4 |
| Maven Compiler Plugin | 3.14.1 |
| Maven WAR Plugin | 3.4.0 |
| Maven Surefire Plugin | 3.5.2 |

Las dependencias se encuentran declaradas en:

[pom.xml](./pom.xml)

### Hardware recomendado

- Procesador de 64 bits.
- Cuatro núcleos recomendados.
- Memoria RAM de 8 GB o superior.
- 10 GB de almacenamiento disponible.
- Windows 10 u 11 de 64 bits.

Estas especificaciones son recomendaciones para el
ambiente de desarrollo y no mínimos certificados.

### Puertos utilizados

| Servicio | Puerto |
|---|---|
| GlassFish HTTP | 8080 |
| GlassFish administración | 4848 |
| MySQL | 3306 |

### Requerimientos para ejecutar el WAR

- Java JDK 25.
- GlassFish 8.
- MySQL Server 8.
- Navegador web.
- Archivo WAR.
- Esquema SQL.

NetBeans, Maven y Git no son indispensables para
ejecutar la aplicación previamente compilada.

[Consultar requerimientos técnicos completos](https://github.com/AndreaAN3/Artfolio/wiki/Requerimientos-tecnicos)

---

<a id="estructura"></a>

## 7. Estructura del proyecto

Estructura principal simplificada:

```text
Artfolio/
├── .github/
│   └── workflows/
│       └── maven.yml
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
│   │       ├── index.html
│   │       ├── artista.html
│   │       ├── enlaces.html
│   │       ├── login.html
│   │       └── registro.html
│   └── test/
│       └── java/
├── artfoliio_db.sql
├── pom.xml
├── .gitignore
├── .travis.yml
└── README.md
```

### Componentes Java

| Componente | Responsabilidad |
|---|---|
| ConexionDB | Conexión con MySQL |
| ArtistaDAO | Administración de perfiles |
| AutenticacionDAO | Autenticación |
| ObraDAO | Persistencia de obras |
| EnlaceDAO | Persistencia de enlaces |
| ConfiguracionPerfilDAO | Preferencias visuales |
| PasswordUtil | Seguridad de contraseñas |
| AutenticacionFilter | Protección de rutas |
| Servlets | Procesamiento de solicitudes |
| Recursos REST | Exposición de servicios |

### Vistas administrativas

- dashboard.html
- editor.html
- mis-obras.html
- mis-enlaces.html

Las vistas privadas se encuentran dentro de WEB-INF
y se proporcionan mediante los componentes del servidor.

---

<a id="base-datos"></a>

## 8. Base de datos

Artfolio utiliza MySQL para conservar la información
de los artistas, obras, enlaces y configuraciones.

### Esquema

```text
artfoliio_db
```

### Tablas principales

| Tabla | Responsabilidad |
|---|---|
| artistas | Cuentas y perfiles artísticos |
| obras | Proyectos y obras |
| enlaces | Recursos y redes sociales |
| configuracion_perfil | Preferencias visuales |

### Modelo conceptual

```mermaid
erDiagram
    ARTISTAS ||--o{ OBRAS : administra
    ARTISTAS ||--o{ ENLACES : contiene
    ARTISTAS ||--o| CONFIGURACION_PERFIL : personaliza
```

### Archivo SQL

El esquema se encuentra disponible en:

[artfoliio_db.sql](./artfoliio_db.sql)

También puede descargarse desde:

[Release v1.0.1](https://github.com/AndreaAN3/Artfolio/releases/tag/v1.0.1)

El archivo distribuido contiene la estructura necesaria
para preparar la base de datos.

No deben publicarse respaldos que incluyan contraseñas,
datos personales o información privada de los artistas.

---

<a id="instalacion"></a>

## 9. Instalación

### 9.1. Preparar el ambiente de desarrollo

Instalar:

1. Java JDK 25.
2. Apache NetBeans 31.
3. GlassFish 8.
4. MySQL Server 8.
5. Maven.
6. Git.

Verificar las herramientas:

```bash
java -version
mvn -version
git --version
```

Configurar JDK 25 como plataforma del proyecto
y como entorno de ejecución de GlassFish.

### 9.2. Clonar el repositorio

```bash
git clone https://github.com/AndreaAN3/Artfolio.git
cd Artfolio
git checkout master
```

### 9.3. Preparar MySQL

Desde MySQL Workbench:

1. Conectarse al servidor MySQL.
2. Abrir el archivo artfoliio_db.sql.
3. Ejecutar las instrucciones SQL.
4. Actualizar la lista de esquemas.
5. Verificar las cuatro tablas.

Si el script requiere seleccionar previamente
la base de datos:

```sql
CREATE DATABASE IF NOT EXISTS artfoliio_db
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;

USE artfoliio_db;
```

Después ejecutar las instrucciones de creación
de tablas del archivo SQL.

### 9.4. Configurar las credenciales

En Windows PowerShell:

```powershell
[Environment]::SetEnvironmentVariable(
    "ARTFOLIO_DB_PASSWORD",
    "TU_CONTRASEÑA_MYSQL",
    "User"
)
```

Sustituir el valor de ejemplo por la contraseña
correspondiente a la instalación local.

Reiniciar NetBeans y GlassFish para que reconozcan
la variable de entorno.

### 9.5. Ejecutar desde NetBeans

1. Abrir Apache NetBeans.
2. Seleccionar File > Open Project.
3. Abrir Artfolio.
4. Verificar las dependencias Maven.
5. Registrar GlassFish 8.
6. Seleccionar Clean and Build.
7. Verificar BUILD SUCCESS.
8. Ejecutar Run Project.

Acceder desde el navegador:

http://localhost:8080/Artfolio/

### 9.6. Compilar mediante Maven

```bash
mvn clean package
```

Archivo generado:

```text
target/Artfolio-1.0-SNAPSHOT.war
```

[Consultar manual de instalación completo](https://github.com/AndreaAN3/Artfolio/wiki/Manual-de-instalacion)

---

<a id="configuracion"></a>

## 10. Configuración

### 10.1. Archivos principales

| Archivo | Función |
|---|---|
| pom.xml | Dependencias y compilación |
| ConexionDB.java | Conexión JDBC |
| JakartaRestConfiguration.java | Configuración REST |
| AutenticacionFilter.java | Protección de rutas |
| PasswordUtil.java | Seguridad de contraseñas |
| styles.css | Identidad visual |
| artfolio.js | Interactividad |
| maven.yml | Integración continua |
| artfoliio_db.sql | Esquema de base de datos |

### 10.2. Configuración Maven

```xml
<packaging>war</packaging>
```

```xml
<maven.compiler.release>25</maven.compiler.release>
```

### 10.3. Configuración de MySQL

| Parámetro | Valor |
|---|---|
| Host | 127.0.0.1 |
| Puerto | 3306 |
| Base de datos | artfoliio_db |
| Usuario local | root |
| Contraseña | Variable de entorno |

URL JDBC:

```text
jdbc:mysql://127.0.0.1:3306/artfoliio_db?serverTimezone=UTC&sslMode=DISABLED
```

Variable de entorno:

```text
ARTFOLIO_DB_PASSWORD
```

La configuración anterior corresponde al ambiente
local de desarrollo.

Para una implementación pública se deberá utilizar
una cuenta de base de datos con privilegios limitados,
conexiones cifradas y una infraestructura segura.

### 10.4. Configuración GlassFish

| Parámetro | Valor |
|---|---|
| Servidor | GlassFish 8 |
| Java | JDK 25 |
| Puerto HTTP | 8080 |
| Puerto administrativo | 4848 |
| Context Root | Artfolio |

Consola administrativa:

http://localhost:4848/

Aplicación:

http://localhost:8080/Artfolio/

[Consultar manual de configuración completo](https://github.com/AndreaAN3/Artfolio/wiki/Manual-de-configuracion)

---

<a id="pruebas"></a>

## 11. Pruebas

### 11.1. Pruebas funcionales manuales

La siguiente tabla constituye una guía para verificar
el funcionamiento de la aplicación.

| ID | Prueba | Resultado esperado |
|---|---|---|
| CP01 | Abrir página principal | Interfaz disponible |
| CP02 | Registrar artista | Cuenta creada |
| CP03 | Iniciar sesión | Acceso al panel |
| CP04 | Credenciales incorrectas | Acceso rechazado |
| CP05 | Modificar nombre artístico | Nombre actualizado |
| CP06 | Modificar biografía | Información actualizada |
| CP07 | Cambiar avatar y color | Vista previa actualizada |
| CP08 | Guardar configuración | Cambios almacenados |
| CP09 | Recargar editor | Configuración conservada |
| CP10 | Crear obra | Obra registrada |
| CP11 | Editar obra | Información actualizada |
| CP12 | Publicar obra | Visible públicamente |
| CP13 | Guardar borrador | Contenido privado |
| CP14 | Eliminar obra | Registro eliminado |
| CP15 | Consultar categorías | Contenido correspondiente |
| CP16 | Agregar enlace | Enlace registrado |
| CP17 | Editar enlace | Información actualizada |
| CP18 | Ordenar enlaces | Orden actualizado |
| CP19 | Consultar perfil público | Perfil disponible |
| CP20 | Consultar página de enlaces | Enlaces disponibles |
| CP21 | Cerrar sesión | Sesión finalizada |
| CP22 | Acceder sin autenticación | Acceso restringido |
| CP23 | Cambiar tamaño de pantalla | Interfaz adaptable |

Los resultados esperados no representan por sí mismos
un registro certificado de ejecución individual.

### 11.2. Pruebas automatizadas

Artfolio utiliza JUnit Jupiter para verificar
el mecanismo de seguridad de contraseñas.

Archivo de prueba:

```text
src/test/java/com/artfolio/security/PasswordUtilTest.java
```

La prueba verifica:

- Generación de un hash.
- Diferencia entre contraseña original y hash.
- Validación de una contraseña correcta.
- Rechazo de una contraseña incorrecta.

Ejecutar:

```bash
mvn clean test
```

### 11.3. Integración continua

La integración continua se realiza mediante GitHub Actions.

Archivo de configuración:

```text
.github/workflows/maven.yml
```

El flujo de trabajo realiza:

1. Descarga del código fuente.
2. Configuración de Java 25.
3. Resolución de dependencias Maven.
4. Ejecución de pruebas JUnit.
5. Registro de resultados.

Comando automatizado:

```bash
mvn clean test -B
```

Durante la Fase III se evaluó Travis CI.

Debido a las restricciones del plan disponible,
se utilizó GitHub Actions como alternativa técnica
para ejecutar las pruebas automatizadas.

El archivo .travis.yml se conserva como parte del
historial de configuración del proyecto.

Los resultados efectivos de integración continua
pueden consultarse en GitHub Actions.

- [Resultados de integración continua](https://github.com/AndreaAN3/Artfolio/actions)
- [Manual de pruebas](https://github.com/AndreaAN3/Artfolio/wiki/Manual-de-pruebas)

---

<a id="implementacion"></a>

## 12. Implementación del producto

### 12.1. Modalidad de implementación

Artfolio utiliza una implementación local mediante
GlassFish y MySQL.

La aplicación no se encuentra actualmente alojada
en un servidor público de Internet.

Sin embargo, su código fuente, documentación y archivos
de implementación se encuentran disponibles mediante
el repositorio público de GitHub.

### 12.2. Justificación

Las instrucciones de la Fase IV contemplan la entrega
del producto mediante acceso en la nube o mediante
archivos WAR/JAR funcionales.

Por esta razón, se seleccionó la implementación local
como modalidad de entrega académica.

Esta decisión permite:

- Evitar costos adicionales de hospedaje.
- Mantener el control del ambiente de ejecución.
- Facilitar las pruebas y correcciones.
- Administrar localmente la base de datos.
- Proteger las credenciales de conexión.
- Priorizar los requerimientos funcionales.

La publicación de Artfolio en Internet se considera
una etapa futura del Roadmap.

### 12.3. Disponibilidad

| Recurso | Disponibilidad |
|---|---|
| Repositorio GitHub | Público |
| Código fuente | Disponible |
| README | Disponible |
| Wiki y manuales | Disponibles |
| Archivo WAR | GitHub Releases |
| Esquema SQL | GitHub Releases y repositorio |
| Aplicación en ejecución | Ambiente local |
| Base de datos | Ambiente local |
| Hospedaje público | Mejora futura |

La ausencia de una URL pública de ejecución no implica
que el producto no exista.

Artfolio cuenta con código fuente, servicios web,
persistencia, autenticación y un archivo WAR compilado
que permite reproducir su implementación.

### 12.4. Descargar el producto

Versión de entrega:

**Artfolio v1.0.1 — Final Academic Release**

[Descargar versión final](https://github.com/AndreaAN3/Artfolio/releases/tag/v1.0.1)

Archivos de implementación:

```text
Artfolio-1.0-SNAPSHOT.war
artfoliio_db.sql
```

### 12.5. Desplegar sin NetBeans

1. Descargar el archivo WAR y el esquema SQL.
2. Instalar Java 25, GlassFish 8 y MySQL.
3. Importar el esquema de base de datos.
4. Configurar ARTFOLIO_DB_PASSWORD.
5. Iniciar GlassFish.
6. Abrir la consola administrativa.
7. Seleccionar Applications.
8. Presionar Deploy.
9. Seleccionar el archivo WAR.
10. Establecer Artfolio como Context Root.
11. Confirmar el despliegue.

Consola administrativa:

http://localhost:4848/

Aplicación:

http://localhost:8080/Artfolio/

También puede utilizarse la herramienta asadmin:

```bash
asadmin deploy --contextroot Artfolio Artfolio-1.0-SNAPSHOT.war
```

Indicar la ruta real del archivo WAR.

### 12.6. Verificación del producto

Después del despliegue:

- Abrir la página principal.
- Registrar una cuenta de prueba.
- Iniciar sesión.
- Acceder al panel administrativo.
- Personalizar el perfil.
- Guardar los cambios.
- Administrar obras y enlaces.
- Consultar el perfil público.
- Verificar la persistencia.

La documentación, el archivo WAR, el esquema SQL,
el historial del repositorio y la demostración
audiovisual constituyen los medios de acreditación
del producto desarrollado.

---

<a id="manual-usuario"></a>

## 13. Manual de usuario final

### Acceder a Artfolio

Abrir el navegador e ingresar a:

http://localhost:8080/Artfolio/

### Explorar artistas

1. Acceder al directorio de artistas.
2. Seleccionar un perfil.
3. Consultar su información.
4. Explorar sus obras y enlaces.

### Crear una cuenta

1. Seleccionar Registro.
2. Completar los campos solicitados.
3. Establecer una contraseña.
4. Confirmar el registro.

### Iniciar sesión

1. Seleccionar Iniciar sesión.
2. Introducir las credenciales.
3. Acceder al panel privado.

### Cerrar sesión

Seleccionar Cerrar sesión al finalizar.

No es necesario crear una cuenta para consultar
el contenido público de los artistas.

[Consultar manual de usuario final completo](https://github.com/AndreaAN3/Artfolio/wiki/Manual-de-usuario-final)

---

<a id="manual-admin"></a>

## 14. Manual de administrador

El administrador corresponde al artista autenticado
que administra su propio contenido.

La versión actual no incluye un superadministrador global.

### Editor visual

1. Iniciar sesión.
2. Acceder al editor visual.
3. Modificar el nombre artístico.
4. Actualizar la biografía.
5. Seleccionar avatar y colores.
6. Personalizar el mensaje de bienvenida.
7. Consultar la vista previa.
8. Guardar los cambios.

### Restablecer personalización

El editor permite restablecer las preferencias visuales.

Esta operación conserva el nombre artístico,
la biografía, las obras y los enlaces.

### Administración de obras

Desde Mis obras es posible:

- Registrar proyectos.
- Editar información.
- Seleccionar categorías.
- Incorporar referencias multimedia mediante URL.
- Administrar publicaciones.
- Conservar borradores.
- Eliminar obras.

### Administración de enlaces

Desde Mis enlaces es posible:

- Agregar enlaces.
- Editar información.
- Organizar enlaces.
- Eliminar recursos.
- Personalizar la página de enlaces.

### Mantenimiento técnico

El responsable de la instalación deberá:

- Mantener activo MySQL.
- Administrar GlassFish.
- Proteger las credenciales.
- Revisar registros de errores.
- Realizar respaldos.
- Consultar los resultados de pruebas.

Ejemplo de respaldo local:

```bash
mysqldump -u root -p artfoliio_db > respaldo_artfolio.sql
```

Los respaldos con información privada no deben
publicarse en el repositorio.

[Consultar manual de administrador completo](https://github.com/AndreaAN3/Artfolio/wiki/Manual-de-administrador)

---

<a id="api"></a>

## 15. Servicios API

Artfolio utiliza servicios HTTP y recursos REST
para comunicar la interfaz con el servidor.

### Servicios públicos

| Método | Endpoint |
|---|---|
| GET | /api/publico/artistas |
| GET | /api/publico/perfil?id=N |
| GET | /api/publico/enlaces?id=N |
| GET | /resources/obras |
| GET | /resources/obras?artistaId=N |

### Servicios privados

| Recurso | Métodos |
|---|---|
| /api/privado/perfil | GET, PUT |
| /api/privado/obras | GET, POST, PUT, DELETE |
| /api/privado/enlaces | GET, POST, PUT, DELETE |
| /api/privado/configuracion | GET, PUT, DELETE |

Los servicios privados requieren una sesión autenticada.

Las operaciones de modificación utilizan mecanismos
de protección CSRF.

### URL base

```text
http://localhost:8080/Artfolio
```

Ejemplo:

```text
http://localhost:8080/Artfolio/api/publico/artistas
```

---

<a id="seguridad"></a>

## 16. Seguridad

Artfolio incorpora mecanismos orientados a proteger
la información de los artistas:

- Autenticación mediante sesiones.
- Hash de contraseñas.
- Validación de formularios.
- Consultas parametrizadas mediante JDBC.
- Protección de rutas privadas.
- Protección CSRF.
- Validación de propiedad de recursos.
- Separación de información pública y privada.
- Credenciales mediante variables de entorno.

### Consideraciones para una implementación pública

Antes de publicar Artfolio en Internet será necesario:

- Configurar HTTPS.
- Utilizar conexiones cifradas.
- Crear un usuario MySQL con privilegios limitados.
- Configurar respaldos periódicos.
- Administrar secretos de manera segura.
- Revisar vulnerabilidades.
- Ampliar las pruebas de seguridad.

La configuración local no debe considerarse una
configuración certificada para producción pública.

---

<a id="identidad"></a>

## 17. Identidad visual

Artfolio incorpora una dirección artística inspirada
en una estética retro kawaii, playful e híbrida.

### Características

- Tipografía expresiva.
- Colores suaves y personalizables.
- Elementos decorativos.
- Microinteracciones.
- Diseño adaptable.
- Identidad visual centrada en el artista.

La marca Artfolio utiliza su nombre como elemento
tipográfico principal, sin un símbolo independiente.

El objetivo consiste en ofrecer una experiencia
creativa que permita a cada artista construir
su propia identidad visual.

---

<a id="gestion"></a>

## 18. Administración del proyecto

GitHub se utilizó como plataforma central para
administrar el código fuente, documentación,
actividades y versiones del producto.

### Herramientas utilizadas

| Herramienta | Propósito |
|---|---|
| Git | Control de versiones |
| GitHub | Repositorio central |
| GitHub Issues | Seguimiento de actividades |
| Milestones | Organización de etapas |
| Pull Requests | Integración de cambios |
| GitHub Actions | Integración continua |
| GitHub Wiki | Documentación |
| GitHub Releases | Distribución del producto |
| Zube | Gestión de actividades |

### Organización de ramas

| Rama | Propósito |
|---|---|
| master | Versión estable |
| develop | Integración de cambios |
| feature/interfaz | Desarrollo de interfaz |
| feature/* | Convención para futuras funcionalidades |
| fix/* | Convención para futuras correcciones |

### Seguimiento del desarrollo

- [Issues](https://github.com/AndreaAN3/Artfolio/issues)
- [Milestones](https://github.com/AndreaAN3/Artfolio/milestones)
- [Commits](https://github.com/AndreaAN3/Artfolio/commits/master/)
- [Ramas](https://github.com/AndreaAN3/Artfolio/branches)
- [Pull Requests](https://github.com/AndreaAN3/Artfolio/pulls)
- [Pull Requests integrados](https://github.com/AndreaAN3/Artfolio/pulls?q=is%3Apr+is%3Amerged)
- [GitHub Actions](https://github.com/AndreaAN3/Artfolio/actions)
- [Releases](https://github.com/AndreaAN3/Artfolio/releases)
- [Tags](https://github.com/AndreaAN3/Artfolio/tags)

El historial del repositorio permite consultar
la evolución del proyecto, las actividades realizadas,
las correcciones y las versiones publicadas.

---

<a id="contribucion"></a>

## 19. Guía de contribución

Las contribuciones deberán respetar la arquitectura,
identidad visual y mecanismos de seguridad del proyecto.

### Paso 1. Clonar el repositorio

```bash
git clone https://github.com/AndreaAN3/Artfolio.git
cd Artfolio
```

Los colaboradores sin permisos de escritura deberán
crear un fork del repositorio y trabajar desde su copia.

### Paso 2. Actualizar develop

```bash
git checkout develop
git pull origin develop
```

### Paso 3. Crear una rama

```bash
git checkout -b feature/nueva-funcionalidad
```

### Paso 4. Implementar cambios

- Respetar la arquitectura.
- Mantener compatibilidad con Java 25.
- Documentar las funcionalidades.
- Evitar publicar credenciales.
- Incorporar pruebas cuando corresponda.

### Paso 5. Ejecutar pruebas

```bash
mvn clean test
```

### Paso 6. Registrar cambios

```bash
git status
git add .
git commit -m "feat: agregar nueva funcionalidad"
```

Revisar los archivos antes de agregarlos al commit.

### Paso 7. Publicar la rama

```bash
git push -u origin feature/nueva-funcionalidad
```

### Paso 8. Crear un Pull Request

1. Abrir GitHub.
2. Seleccionar Pull Requests.
3. Presionar New Pull Request.
4. Seleccionar develop como rama base.
5. Seleccionar la rama de trabajo.
6. Describir los cambios.
7. Relacionar el Issue correspondiente.
8. Enviar el Pull Request.

### Paso 9. Esperar revisión

El colaborador deberá esperar los resultados de
integración continua y la aprobación del responsable.

No deberá realizar el merge sin autorización.

### Paso 10. Integración

Después de la aprobación, los cambios podrán
integrarse en develop.

Las versiones estables podrán integrarse posteriormente
en master mediante Pull Request.

### Convenciones de commits

| Prefijo | Propósito |
|---|---|
| feat | Nueva funcionalidad |
| fix | Corrección |
| docs | Documentación |
| style | Cambios visuales |
| refactor | Reorganización de código |
| test | Pruebas |
| chore | Mantenimiento |
| ci | Integración continua |

[Consultar guía de contribución completa](https://github.com/AndreaAN3/Artfolio/wiki/Guia-de-contribucion)

---

<a id="versiones"></a>

## 20. Versiones y entregables

### v1.0.0 — Primera versión

Primera versión del producto dentro del proceso
de desarrollo de Artfolio.

### v1.0.1 — Final Academic Release

Versión correspondiente a la entrega académica.

Incluye:

- Aplicación web.
- Perfiles artísticos.
- Panel administrativo.
- Editor visual.
- Administración de obras.
- Administración de enlaces.
- Persistencia MySQL.
- Pruebas automatizadas.
- Documentación técnica.
- Manuales de usuario y administrador.
- Guía de contribución.
- Roadmap.
- Archivo WAR.
- Esquema SQL.

### Archivos de entrega

| Archivo | Descripción |
|---|---|
| Artfolio-1.0-SNAPSHOT.war | Aplicación compilada |
| artfoliio_db.sql | Estructura de base de datos |
| README.md | Documentación general |
| Wiki | Manuales técnicos y funcionales |

El nombre interno del WAR conserva la nomenclatura
establecida en Maven.

La etiqueta v1.0.1 identifica la versión de entrega
dentro del repositorio GitHub.

[Descargar Artfolio v1.0.1](https://github.com/AndreaAN3/Artfolio/releases/tag/v1.0.1)

[Consultar todas las versiones](https://github.com/AndreaAN3/Artfolio/releases)

[Consultar etiquetas](https://github.com/AndreaAN3/Artfolio/tags)

---

<a id="roadmap"></a>

## 21. Roadmap

Artfolio fue concebido como una plataforma
con posibilidades de evolución.

### v1.1 — Mejoras funcionales

- [ ] Recuperación de contraseña.
- [ ] Ampliación de pruebas automatizadas.
- [ ] Mejoras de accesibilidad.
- [ ] Optimización de rendimiento.
- [ ] Validaciones adicionales.

### v1.2 — Multimedia y personalización

- [ ] Carga directa de imágenes.
- [ ] Administración de archivos multimedia.
- [ ] Nuevos temas visuales.
- [ ] Mayor personalización de perfiles.
- [ ] Nuevas opciones para páginas de enlaces.

### v2.0 — Plataforma pública

- [ ] Implementación en servidor público.
- [ ] Configuración HTTPS.
- [ ] Dominios personalizados.
- [ ] Estadísticas de visitas.
- [ ] Mayor escalabilidad.
- [ ] Funcionalidades de comunidad artística.

### Evolución propuesta

```mermaid
flowchart LR
    A[v1.0.0 Inicial] --> B[v1.0.1 Entrega academica]
    B --> C[v1.1 Mejoras]
    C --> D[v1.2 Multimedia]
    D --> E[v2.0 Plataforma publica]
```

Las funcionalidades futuras no forman parte
del alcance implementado en la versión actual.

Las versiones propuestas no representan fechas
de lanzamiento comprometidas.

- [Roadmap completo](https://github.com/AndreaAN3/Artfolio/wiki/Roadmap)
- [Seguimiento de mejoras futuras](https://github.com/AndreaAN3/Artfolio/issues)

---

<a id="demo"></a>

## 22. Video de demostración

La demostración audiovisual tiene como finalidad
presentar el funcionamiento de Artfolio dentro
de su ambiente de implementación local.

### Contenido de la demostración

- Presentación general del proyecto.
- Página principal.
- Directorio de artistas.
- Perfiles públicos.
- Registro e inicio de sesión.
- Panel administrativo.
- Editor visual con vista previa.
- Personalización y persistencia.
- Administración de obras.
- Administración de enlaces.
- Diseño adaptable.
- Base de datos MySQL.
- Documentación GitHub.
- Integración continua.
- Archivo WAR y esquema SQL.

### Acceso al video

Pendiente de publicación.

El enlace definitivo se incorporará al concluir
la grabación de la demostración.

---

<a id="resultados"></a>

## 23. Resultados y cumplimiento de la Fase IV

El proyecto Artfolio integra una solución tecnológica
orientada a la administración de portafolios artísticos.

### Resultados del proyecto

- Aplicación web con áreas públicas y privadas.
- Perfiles artísticos personalizables.
- Editor visual con vista previa.
- Administración de obras y enlaces.
- Persistencia mediante MySQL.
- Diseño adaptable.
- Control de versiones.
- Seguimiento de actividades.
- Integración continua.
- Documentación técnica.
- Manuales de usuario y administrador.
- Guía de contribución.
- Distribución mediante archivo WAR.
- Definición de requerimientos futuros.

### Matriz de cumplimiento

| Criterio de evaluación | Puntaje máximo | Evidencia |
|---|---:|---|
| Resumen ejecutivo, requerimientos, instalación y configuración | 20 | README y Wiki |
| Documentación de uso y contribución | 15 | Manuales y guía de contribución |
| Video de demostración | 20 | Sección 22, pendiente de publicación |
| Acceso al producto o WAR/JAR funcional | 20 | Release v1.0.1 con WAR y SQL |
| Issues, commits, Pull Requests, versiones y etiquetas | 25 | Repositorio GitHub |
| Total | 100 | Documentación, producto y evidencias |

Esta matriz relaciona los entregables con los criterios
de evaluación y no representa una calificación asignada.

### Justificación de cumplimiento

La documentación se encuentra centralizada en GitHub
mediante el README y la Wiki oficial.

La implementación local corresponde a una modalidad
permitida por las instrucciones de la actividad.

La entrega del archivo WAR y del esquema SQL,
acompañados de los manuales de instalación y
configuración, permite reproducir la ejecución
del producto.

El historial de desarrollo, las pruebas automatizadas,
los archivos de implementación y la demostración
audiovisual constituyen evidencias del trabajo realizado.

### Recursos principales para evaluación

| Recurso | Acceso |
|---|---|
| Repositorio | [Artfolio](https://github.com/AndreaAN3/Artfolio) |
| Documentación | [README](https://github.com/AndreaAN3/Artfolio/blob/master/README.md) |
| Manuales | [Wiki](https://github.com/AndreaAN3/Artfolio/wiki) |
| Producto compilado | [Release v1.0.1](https://github.com/AndreaAN3/Artfolio/releases/tag/v1.0.1) |
| Actividades | [Issues](https://github.com/AndreaAN3/Artfolio/issues) |
| Pruebas automatizadas | [Actions](https://github.com/AndreaAN3/Artfolio/actions) |
| Historial | [Commits](https://github.com/AndreaAN3/Artfolio/commits/master/) |
| Integraciones | [Pull Requests](https://github.com/AndreaAN3/Artfolio/pulls) |
| Versiones | [Releases](https://github.com/AndreaAN3/Artfolio/releases) |
| Etiquetas | [Tags](https://github.com/AndreaAN3/Artfolio/tags) |

### Conclusión

Artfolio permitió aplicar los conocimientos adquiridos
durante la materia Taller de productividad basada
en herramientas tecnológicas.

El proyecto integra herramientas de desarrollo,
administración, documentación y control de versiones
para construir una solución web orientada a
las necesidades de los artistas digitales.

La implementación local permite demostrar
las funcionalidades desarrolladas sin incorporar
costos adicionales de infraestructura externa.

Artfolio representa una base tecnológica con
posibilidades de crecimiento profesional y creativo,
cuyo desarrollo podrá continuar mediante las
funcionalidades propuestas en el Roadmap.

---

<a id="autora"></a>

## 24. Autora

### a sunny ☀

Artista digital y desarrolladora de Artfolio.

Áreas creativas:

- Ilustración.
- Fotografía.
- Diseño digital.
- Animación.
- Diseño gráfico.

Artfolio nace de la idea de construir un espacio
digital donde cada artista pueda expresarse
con libertad y personalidad.

### Recursos tecnológicos

- [Apache NetBeans](https://netbeans.apache.org/)
- [Apache Maven](https://maven.apache.org/)
- [Jakarta EE](https://jakarta.ee/)
- [GlassFish](https://glassfish.org/)
- [MySQL](https://dev.mysql.com/doc/)
- [OpenJDK](https://jdk.java.net/)
- [GitHub](https://docs.github.com/)
- [JUnit](https://junit.org/junit5/)
- [Zube](https://zube.io/)

---

<div align="center">

### ✳ Artfolio

**Made with ♡ for creative souls.**

Artfolio © 2026 — a sunny

Estudio Creativo Aurora

Taller de productividad basada en herramientas tecnológicas

**v1.0.1 — Final Academic Release**

</div>
