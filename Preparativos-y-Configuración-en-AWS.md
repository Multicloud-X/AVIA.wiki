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
    - TTL: **1h** (a pesar de que la imagen diga "300s")
![image](https://github.com/user-attachments/assets/f76eaf24-1d6f-450e-ab63-7f478c32597c)






#### 3. Solicitar un Certificado SSL:

* Ir a AWS Certificate Manager y solicitar un certificado SSL para:
  - avia.dominio.com
  - *.avia.dominio.com

* Importante generar el registro en Route53

![image](https://github.com/user-attachments/assets/ebb9ff82-956b-4350-813c-093142e71c64)




#### 4. Firma de Modelo en Bedrock

![image](https://github.com/user-attachments/assets/26c3c3d8-ca7e-405d-a8fc-5333d645880d)

- Para la firma de modelos Anthropic, se solicitará rellenar un formulario. Rellenar con datos del cliente.
		- Usar URL del cliente (no del asistente virtual).
		- Habilitar para usuarios externos e internos.
		- En los casos de uso ingresar: **"We want to deploy a chatbot"**

![image](https://github.com/user-attachments/assets/bff34e3f-2025-4156-9c90-d481862c0262)


#### 5. Creación de un Bucket S3 para Terraform

Terraform utilizará un bucket S3 para almacenar el estado de la infraestructura. Crea un bucket S3 siguiendo estos pasos:

- Navega a la consola de [AWS S3](https://s3.console.aws.amazon.com/s3/home).
- Selecciona "Create bucket" (Crear bucket).
- Nombra el bucket utilizando el siguiente formato:
`terraform-iac-ID_CUENTA`



#### Siguiente: [Despliegue con Terraform]()
