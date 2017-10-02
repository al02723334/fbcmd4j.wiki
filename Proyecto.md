El funcionamiento del proyecto se basa en el siguiente diagrama de flujo:

[[https://github.com/al02723334/assets/blob/master/diagrama-app.png|alt=diagrama]]

Y a su ves esta compuesto por las siguientes clases:

## Main
Esta clase es en punto de entrada a la aplicacion, en ella se ejecuta principalmente todo lo relacionado con el menu en consola.

### variables.
- **log**. Es utilizada para hacer el registro de los sucesos.

## Generic Error
Esta clase es usada en caso de que se ocupe generar un error en la aplicación.

## SettingsManager.
Es el encargado de gestionar y actualizar el archivo de propiedades del proyecto en donde se guardarn las configuaciones.

### Funciones.
- **getAppSecret**. Obtiene el parámetro de las propiedades
- **getAccessToken**. Obtiene el parámetro de las propiedades
- **getAppId**. Obtiene el parámetro de las propiedades
- **getPermissions**. Devuelve los permisos necesarios de facebook
- **getUrlForTOken**. Construye la url para obtener el codigo de fb
- **LoginProccess**. Asiste al usuario en consola para poderse autenticar.
- **setAppSecret**. Guarda el nuevo parámetro en las propiedades
- **setAccessToken**. Guarda el nuevo parámetro en las propiedades
- **setAppId**. Guarda el nuevo parámetro en las propiedades

## FbAdapter
Esta clase se encarga de realizar todas las acciones directamente con fb

### Variables
- **appId**. Identificador de la app de facebook
- **appSecret**. Secreto de la app de facebook
- **userToken**. Token de acceso del usuario
- **conn**. Se utiliza para interactuar con el API de facebook

### Funciones
- **imprimitPost**. Esta función privada imprime en consola el contenido del post que se pasa como argumento
- **verNewsFeed**. Esta función sirve para imprimir en consola el newsFeed
- **verWall**. Esta función sirve para imprimir en consola el Wall
- **publicar**. Esta función sirve para publicar un nuevo estado
- **publicarLink**. Esta función sirve para publicar un nuevo link
