En esta sección, se explican los pasos para desplegar el asistente virtual AVIA utilizando Terraform.

#### 1. Descargar y Preparar el Instalador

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


