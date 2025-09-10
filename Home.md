# 🥳 Bienvenid@s a La Esperanza App Wiki
Aquí se pondrá toda la documentación generada, creada y ayuda que se requiera para el desarrollo y crecimiento del proyecto.

## 📝 Puntos importantes a considerar
### 👤 Secretos de usuario
 Los secretos de usuario han sido eliminados, esto para poder usarlos con proveedores Key Vault, aunque se encuentren en el historial estos ya no son válidos.

### 🖥️ Configuraciones iniciales
 Como toda aplicación o sistema, requiere de configuraciones inciales para poder funcionar correctamente.
 Al igual que cierto conjunto de programas que se requieren.

## 🎛️ Requerimientos
- Visual Studio Code o Visual Studio 2022
- Microsoft SQL Server (Express o Express with Advanced Tools o superior)
- Xcode 16
- .NET 8 (derivado del cambio de Framework, hay algunos ensamblados que marcan vulnerabilidades, esto se corregerirá con forme se vaya migrando el proyecto en su totalidad)
- Android Studio (opcional)
- IIS 10 (opcional)

## 🕹️ Configuraciones de `appsettings.json`
Como ambos proyectos de la solución La Esperanza App son similares, la configuración requerida es igual.

### 🌎 La Esperanza Web

**`ConnectionStrings`**
Cadenas de conexión
- **`ConnectionStrings:LaEsperanzaConnection`** Esta es la cadena de conexión a la base datos, es requerida para poder generar la base datos en automático si no existiera gracias a Entity Framework.

***

**`VapidKeys`** 
Estas son las keys para registrar los dispositivos Android para notificaciones Web Push, se pueden generar desde cualquier sitio que permita la generación de dichas llaves.
- **`VapidKeys:PublicKey`** Llave pública
- **`VapidKeys:PrivateKey`** Llave privada

***

**`ApplePush`** 
Estas son las configuraciones para habilitar las notificaciones para dispositivos Apple
- **`ApplePush:P8`** Es el path físico del archivo **`.p8`** que apple provee con las claves
- **`ApplePush:Key`** Es la clave de apertura
- **`ApplePush:Team`** Es el equipo de aplicaciones a las que pertenece el servicio de **Apple Push** 
- **`ApplePush:Bundle`** Es el bundle o identificador de la aplicación en el **AppStore**
Todas estas configuraciones se realizan en la cuenta de Desarrollador de Apple, para emitir los certicados y dar de alta las aplicaciones al igual que sus servicios Push.

***

### ⚙️ La Esperanza Api

**`ConnectionStrings`**
Cadenas de Conexión
- **`ConnectionStrings:EsperanzaServer`** Es la conexión a la base de datos, que sería la misma de `LaEsperanzaConnection`

***

**`JWT`** 
Configuraciones para el Json Web Token, que se usa para conectar al API la aplicación iOS Nativa y brindar seguridad
- **`JWT:Issuer`** Configura el emisor del JWT
- **`JWT:Audience`** Configura el receptor del JWT autorizado
- **`JWT:Key`** Es una clave especial para validar que la app es una aplicación autorizada para consumir el API
- **`JWT:Expiration`** Es el tiempo en minutos que el token será válido antes de solicitar uno nuevo.

### 📲 La Esperanza iOS
**`AppDelegate.swift`**
Archivo delegado la aplicación
- **`serverURL`** Cadena Url de **"La Esperanza Api"** p.e "https://localhost:5001"
- **`suiteName`** Cadena de identificador del bundle de Apple de la aplicación

***

**`WebApi.swift`**
WebApi Helper para realizar las operaciones hacia el API de manera sencilla
- **`suiteName`** Cadena de identificador del bundle de Apple de la aplicación
- **`baseURL`** Se usa para definir la dirección base del API p.e **`serverURL` + "/api/v1/"**

***

**`Widget.swift`**
Este es el widget para mostrar el status de las ordenes
- **`serverURL`** Cadena Url de **"La Esperanza Api"** p.e "https://localhost:5001"
- **`suiteName`** Cadena de identificador del bundle de Apple de la aplicación

***

Una vez establecidos todos estos valores en sus respectivas configuraciones entonces, ya se podrá correr cualquiera de los 3 proyectos.