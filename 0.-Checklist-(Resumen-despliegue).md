#### Previo:
- Git bash (usuarios windows)
- Terraform (actualizado)
		`$ terraform init -upgrade`
- AWS CLI V2
### Acciones en AWS
1. [ ] Regitrar Dominio (sólo si cliente no tiene dominio .com registrado)
2. [ ] Registrar Subdominio
3. [ ] Solicitar certificado SSL en Certificate Manager
	4.  avia.asdasdasd.com
	5.  * .avia.asdasd.com
4. [ ] Firma modelo en Bedrock
5. [ ] Crear bucket S3 llamado: terraform-iac-ID_CUENTA
### Directorio y consola local
6. [ ] Descargar asistente y extraer localmente.
	- versión `4.0.1-alpha3/
	- https://us-east-1.console.aws.amazon.com/s3/buckets/mo-chat-go-artifacts-905418032146?region=us-east-1&bucketType=general&prefix=cust_installer/&showversions=false
	- IMPORTANTE: No reutilizar el directorio para más de un despliegue. Cada despliegue debe hacerse desde un directorio independiente para evitar problemas con el estado y archivos temporales creados por terraform.
1.   [ ] Renombrar archivo: `build/account-variables/example.tfvars` (cambiar example por ID)
   
8.   [ ] Editar archivo .tfvars según lo indicado en `\build\README_CustomInstaller.txt` (detalle actualizado mas adelante en este documento):
		- [ ] **hosted_zone_id** = identificador de hosted zone en el servicio de Route 53
		- [ ] **ssl_certificate_arn** = ARN del certificado aprobado para el dominio adquirido
		- [ ] **domain**="avia.dominiocliente.com" (cambiar 'dominiocliente' por dominio creado)
		- [ ] **api_domain**="api.avia.dominiocliente.com"
		- [ ] **login_domain**="api.avia.dominiocliente.com"
		- [ ] **ws_domain**="ws.avia.dominiocliente.com"
		- [ ] **environment** = "production" (puede tomar los valores de production/develop/testing)
		- [ ] **create_wsp_bot**=true
		- [ ] **page_title** = título de la aplicación web. Formato: "AVIA - Nombre Cliente"
		- [ ] **project_nickname**="avia" (nickname para etiquetar recursos de la solución (sólo minúsculas)
		- [ ] desde la seccion titulada "## VARIABLES THAT CAN REMAIN WITH DEFAULT VALUES", **cambiar** "**ChatGo**" por "**AVIA**"
		      
9. [ ] Loguear en AWS CLI ( $ aws configure ) y establecer variables de entorno:
		`$ export AWS_ACCESS_KEY_ID = <access-key-id>
		`$ export AWS_SECRET_ACCESS_KEY = <secret-access-key>
		`$ export AWS_SESSION_TOKEN = <session-token>` # Esta variable solo es usada cuando el login es por SSO
		`$ export AWS_REGION=us-east-1
		
10. [ ] Verificar que es posible consultar la información de la cuenta usando. Si todo está correcto, la ID mostrada es la misma que la de la cuenta de despliegue.
		`$ aws sts get-caller-identity
		
11. [ ] Ejecutar script de despliegue desde directorio donde se descomprimió el instalador:
		`$ ./build/deploy_terraform.sh --version_tag 0.4.1-alpha3`
		
12. [ ] Cuando sea solicitado, establecer footer:
	   © 2024 Avia. Multicloud-X.com All rights reserved.

### Personalización de sitio

13. [ ] En la distribución de Cloudfront creada, agregar una excepción nueva para el path '/*' (sin comillas).

13. [ ] Descargar y modificar contenido de carpeta: [Descarga recursos web despliegue](https://mo-chat-go-artifacts-905418032146.s3.amazonaws.com/web-media-custom/web-media-custom.zip)
		
14. [ ] Subir contenido a bucket S3 llamado "chatbot-web-custom-ID_CUENTA".
