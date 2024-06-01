# Instalación de Mongo Db
![Imagen del Logo de MongoDb]()

## Definición
MongoDb es una base de datos no relacional denominada de código abierto que permite almacenar una gran cantidad de datos de manera eficiente debido a que trabaja bajo el concepto de datos orientada a documentos, lo cual, a diferencia de las bases de datos tradicionales lo hace diferente, haciendo uso de una estructura similar a un Json, ofreciendo un características favorables para almacenar datos no estructurados o semi-estructurados.

### Características principales de MongoDb
* Orientación a Documentos: Los datos se almacenan en documentos BSON (Binary JSON), lo que facilita la representación de estructuras de datos complejas de una manera intuitiva y alineada con los objetos en los lenguajes de programación modernos.

* Esquema Flexible: MongoDB no impone un esquema fijo, permitiendo que los documentos en una misma colección puedan tener diferentes campos y estructuras, lo que facilita la evolución de las aplicaciones y la adaptación a nuevos requisitos.

* Escalabilidad Horizontal: MongoDB está diseñado para ser distribuido, permitiendo el sharding (particionamiento de datos) y la replicación para soportar grandes volúmenes de datos y alta disponibilidad.

* Alta Disponibilidad: Mediante el uso de réplicas y mecanismos de failover, MongoDB garantiza la continuidad del servicio incluso en caso de fallos de hardware.

* Consultas Ricas: Soporta consultas ad hoc, índices secundarios, búsquedas de texto, agregaciones y operaciones geoespaciales.

## Instalación de MongoDb
MongoDb está disponible para los diferentes sistemas operativos que existen actualmente, en esta wiki nos vamos a enfocar en los sistemas operativos más utilizados.

### Instalación en Windows 
1. Paso 1: Descargar el Instalador
* Visita el [sitio oficial de MongoDB](https://www.mongodb.com/try/download/community).
* Selecciona la versión compatible con tu sistema operativo.
* Descarga el instalador .msi.

2. Paso 2: Ejecutar el Instalador
* Abre el archivo descargado.
* Sigue las instrucciones del instalador:
* Acepta los términos de la licencia.
* Selecciona el tipo de instalación (Completa o Personalizada).
* Configura el servicio de MongoDB.
3. Paso 3: Configuración Post-Instalación
* Agrega el directorio bin de MongoDB a la variable de entorno PATH.
* Crea las carpetas data\db en la raíz de tu disco (C:\).
* Ejecuta mongod.exe desde la línea de comandos para iniciar el servidor.

**Verificación**
Es importante verificar la correcta instalación de MongoDb en el computador. Para poder comprobar se debe abrir una nueva terminal y ejecutar mongo para conectar con el servidor MongoDB y verificar que se ha instalado correctamente.

Instalación en macOS

1. Paso 1: Usar Homebrew
Si no se tiene instalado Homebrew instalado, se lo puede descargar a Homebrew siguiendo las instrucciones en [brew.sh](https://brew.sh/).

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

