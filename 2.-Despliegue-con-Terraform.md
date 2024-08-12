En esta sección, se explican los pasos para desplegar el asistente virtual AVIA utilizando Terraform.

### 6. Descargar y Preparar el Instalador

##### IMPORTANTE: Si se realiza más de un despliegue, cada uno debe hacerse en su propia carpeta y con su propio instalador descomprimido.

- Descargar instalador desde su [Bucket S3](https://us-east-1.console.aws.amazon.com/s3/buckets/mo-chat-go-artifacts-905418032146?region=us-east-1&bucketType=general&prefix=cust_installer/&showversions=false).
  - Versión: `0.4.1-alpha3`

- Dirigirse a la ruta `/build/account-variables/example.tfvars`

- Crear una copia de dicho archivo y renombrarlo con el formato: `IDCuenta.tfvars` (ejemplo: `12345678910.tfvars`)

- Editar archivo .tfvars según lo indicado en `\build\README_CustomInstaller.txt` (detalle actualizado mas adelante en este documento):
  - **hosted_zone_id** = identificador de hosted zone en el servicio de Route 53
  - **ssl_certificate_arn** = ARN del certificado aprobado para el dominio adquirido
  - **domain**="avia.dominiocliente.com" (cambiar 'dominiocliente' por dominio creado)
  - **api_domain**="api.avia.dominiocliente.com"
  - **login_domain**="api.avia.dominiocliente.com"
  - **ws_domain**="ws.avia.dominiocliente.com"
  - **environment** = "production" (puede tomar los valores de production/develop/testing)
  - **create_wsp_bot**=true
  - **page_title** = título de la aplicación web. Formato: "AVIA - Nombre Cliente"
  - **project_nickname**="avia" (nickname para etiquetar recursos de la solución (sólo minúsculas)
  - desde la seccion titulada "## VARIABLES THAT CAN REMAIN WITH DEFAULT VALUES", **cambiar** "**ChatGo**" por "**AVIA**"
  - AGREGAR la siguiente variable: `footer="© 2024 Avia. Multicloud-X.com All rights reserved." `


### 7. Despliegue en Terraform
- Abrir un terminal, iniciar sesión en AWS CLI con las credenciales correspondientes del cliente. La forma más directa de hacerlo es utilizar las Access Key de la cuenta los siguientes comandos desde la consola de Git Bash:

  - `$ export AWS_ACCESS_KEY_ID = <access-key-id>`
  - `$ export AWS_SECRET_ACCESS_KEY = <secret-access-key>`
  - `$ export AWS_SESSION_TOKEN = <session-token> # Esta variable solo es usada cuando el login es por SSO`
  - `$ export AWS_REGION=us-east-1`

- Verificar que puede consultar la información de la cuenta ejecutando el siguiente comando en el terminal:
  - `$ aws sts get-caller-identity`
  - El valor "Account" del output deberia ser el ID de la cuenta del despliegue.

- Finalmente, ejecute en el directorio donde se descomprimió, el script de despliegue en el terminal mediante el siguiente comando, pasando el número de versión como parámetro:
  - `$ ./build/deploy_terraform.sh --version_tag 0.4.1-alpha3`

#### El proceso tomará aproximadamente 10 o 15 minutos, de presentarse algún error durante el despliegue, vuelva a ejecutar el anterior script.
