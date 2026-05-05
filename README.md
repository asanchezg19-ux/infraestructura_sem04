# infraestructura_sem04
AWS Lambda Integration - Semana 4 - IaC

## Objetivo
Implementación de una arquitectura serverless escalable en AWS, diseñada mediante Infraestructura como Código para soportar un ciclo de vida de desarrollo completo.

## Alcance
La infraestructura permite el despliegue en tres etapas mediante Terraform Workspaces:
* **DEV:** Pruebas iniciales.
* **QA:** Validación de calidad y espejo de producción.
* **PROD:** Entorno final.

## Pasos de Ejecución
Para cada entorno (dev, qa, prod), se siguió este flujo de comandos:

```bash
# 1. Preparación
cd terraform
terraform init

# 2. Selección o Creación de Entorno
terraform workspace select dev 
terraform workspace new dev

# 3. Despliegue
terraform apply -auto-approve

# 4. Prueba de la API
curl -i -X POST <URL_DEL_OUTPUT> \
  -H "Content-Type: image/png" \
  --data-binary "@../imagen.png"

# 5. Limpieza Obligatoria
terraform destroy -auto-approve
```