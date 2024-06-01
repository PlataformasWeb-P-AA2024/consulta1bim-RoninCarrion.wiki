# Instalación de Mongo Db
![Imagen del Logo de MongoDb](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-RoninCarrion/blob/main/Imagenes/logoMongo.png?raw=true)

## Definición
MongoDb es una base de datos no relacional denominada de código abierto que permite almacenar una gran cantidad de datos de manera eficiente debido a que trabaja bajo el concepto de datos orientada a documentos, lo cual, a diferencia de las bases de datos tradicionales lo hace diferente, haciendo uso de una estructura similar a un Json, ofreciendo un características favorables para almacenar datos no estructurados o semi-estructurados.

### Características principales de MongoDb
* Orientación a Documentos
* Esquema Flexible
* Escalabilidad Horizontal
* Alta Disponibilidad
* Consultas Ricas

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

### Instalación en macOS

1. Paso 1: Usar Homebrew
Si no se tiene instalado Homebrew instalado, se lo puede descargar a Homebrew siguiendo las instrucciones en [brew.sh](https://brew.sh/).

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

2. Paso 2: Instalar MongoDB

`brew tap mongodb/brew`
`brew install mongodb-community`

3. Paso 3: Iniciar MongoDb

`brew services start mongodb/brew/mongodb-community`

**Verificación**
Para una correcta instalación es necesario verificar la misma, se lo puede realizar fácilmente abriendo una nueva terminal y ejecutando mongo para conectar con el servidor MongoDB y verificar que se ha instalado correctamente.

### Instalación en Linux

1. Paso 1: Importación de clave pública

`wget -qO - https://www.mongodb.org/static/pgp/server-4.4.asc | sudo apt-key add -`

2. Paso 2: Crear del archivo de lista de paquetes

`echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/4.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.4.list`

3. Paso 3: Actualizar e instalar

`sudo apt-get update`

`sudo apt-get install -y mongodb-org`

4. Paso 4: Iniciar MongoDb
`sudo systemctl start mongod`

**Verificación**
Es necesario que después de la instalación, se haga la verificación de esta para asegurarnos de que MongoDb esté corriendo sin problema en el computador. Lo podemos realizar mediante el comando `mongo`.

## Bibliogafía

* MongoDB, Inc. (n.d.). Install MongoDB. Recuperado de [MongoDB Documentation](https://docs.mongodb.com/manual/installation/)
* Brew.sh. (n.d.). The Homebrew Package Manager. Recuperado de [Homebrew](https://brew.sh/)
* DigitalOcean. (n.d.). How to Install MongoDB on Ubuntu. Recuperado de [DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-ubuntu-20-04-es)




