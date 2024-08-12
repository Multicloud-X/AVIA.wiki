En esta página, se detallan los pasos necesarios para preparar el entorno y configurar los recursos de AWS antes de desplegar el asistente virtual AVIA. Sigue estos pasos cuidadosamente para asegurar un despliegue exitoso.

## 1. Instalación y Configuración de Herramientas
Antes de comenzar con la configuración en AWS, asegúrate de tener las siguientes herramientas instaladas y configuradas en tu sistema:

* **Git Bash (Usuarios de Windows):**
Necesario para ejecutar comandos de Unix en entornos Windows. Puedes descargarlo e instalarlo desde [este enlace](https://gitforwindows.org/).

* **Terraform (Actualizado a la última versión):**
Terraform es una herramienta de infraestructura como código que se utiliza para desplegar y gestionar recursos en AWS. Asegúrate de que esté actualizado ejecutando el siguiente comando en tu terminal **(bash)**:
`$ terraform init -upgrade`

* **AWS CLI V2:**
Descarga e instala la última versión de AWS CLI V2 desde [este enlace](https://docs.aws.amazon.com/es_es/cli/latest/userguide/getting-started-install.html).



## 2. Registro y Configuración de Dominio en AWS
Si el cliente no tiene un dominio .com registrado, sigue estos pasos para registrar y configurar un dominio en AWS:

#### 1. Registrar un Dominio:
##### **IMPORTANTE: Si el cliente ya tiene**
Ve a la consola de [AWS Route 53](https://console.aws.amazon.com/route53/home) y selecciona "Register Domain" (Registrar Dominio).
Sigue las instrucciones para registrar un dominio .com a nombre del cliente (Debe ser un dominio ".com").


[Datos para el registro del dominio](https://drive.google.com/file/d/1cfzgbEqTqXExleR9dTpbvLTb3gnypo2I/view?usp=sharing)


#### 2. Subdominio:

Una vez que el dominio esté registrado, crea un subdominio con el formato avia.dominio.com.

- En Route53, ir a 'Hosted Zones'
- Seleccionar 'Create hosted zone'
  - Nombre:  **avia**.dominiocliente.**com**
- Registro:
  - COPIAR "Name servers" del subdominio recién creado:
![image](https://github.com/user-attachments/assets/95b38fd9-0740-4c67-bff3-b2ca2d081d4a)

  - Ir al 'Hosted Zone' del dominio padre (dominiocliente.com)
  - Seleccionar 'Create Record' o 'Crear Registro'
    - Nombre: **avia.**
    - Tipo de Registro: **NS**
    - Value: **(PEGAR lista de Name servers del subdominio)
![image](https://github.com/user-attachments/assets/f76eaf24-1d6f-450e-ab63-7f478c32597c)






Solicitar un Certificado SSL:

Navega a [AWS Certificate Manager](https://console.aws.amazon.com/acm/home) y solicita un certificado SSL para:
avia.dominio.com
*.avia.dominio.com
Asegúrate de completar la validación del certificado a través de DNS en Route 53.
4. Firma de Modelo en Bedrock
Para habilitar las funciones avanzadas del asistente virtual AVIA, sigue estos pasos para firmar el modelo en Bedrock:

Ve a la consola de [AWS Bedrock](https://console.aws.amazon.com/bedrock/home).
Selecciona el modelo adecuado (por ejemplo, Anthropic).
Completa el formulario de firma utilizando los datos del cliente:
URL: Debe ser la del cliente, no la del asistente virtual.
Habilitar tanto para usuarios externos como internos.
Caso de uso: "We want to deploy a chatbot".

#### Creación de un Bucket S3 para Terraform
Terraform utilizará un bucket S3 para almacenar el estado de la infraestructura. Crea un bucket S3 siguiendo estos pasos:

Navega a la consola de [AWS S3](https://s3.console.aws.amazon.com/s3/home).
Selecciona "Create bucket" (Crear bucket).
Nombra el bucket utilizando el siguiente formato:
terraform-iac-ID_CUENTA
Configura las opciones predeterminadas y selecciona "Create bucket" para finalizar.

