# Circuito DevOps con IaC y Despliegue Cloud

Repositorio de Infraestructura como Codigo (IaC), observabilidad, pruebas de carga y pipelines CI/CD correspondiente a la Evaluacion Final de la Unidad III (*Proceso de liberacion y monitoreo*) de la asignatura **Gestion del Proceso de Desarrollo de Software**.

* **Estudiante:** Santiago Ronaldo Chavez Pinon
* **Numero de Control:** 1223100851
* **Grupo:** GIDS6103-E
* **Institucion:** Universidad Tecnologica del Norte de Guanajuato (UTNG)

---

## Arquitectura Cloud Desacoplada (3 Capas Independientes)

* **Frontend Web (`Ejercicio5Cliente` en Render Cloud):** https://ejercicio5cliente-4o86.onrender.com
* **Backend API REST (`Ejercicio5MyAPIGestor` en Render Cloud, Java 21 puro):** https://ejercicio5myapigestor-k9qg.onrender.com
* **Base de Datos Administrada (`dbgestor-cloud` en TiDB Cloud Starter, AWS `us-east-1`):** MySQL-compatible con TLS (`sslMode=verify-ca`) y esquema `dbgestor`
* **Health Checks:** `/actuator/health` en ambos microservicios
* **Metricas Prometheus:** `/actuator/prometheus` en ambos microservicios

### Repositorios, CI/CD y Calidad en la Nube

* **Backend:** https://github.com/RonaldoChavez76/Ejercicio5MyAPIGestor ([GitHub Actions](https://github.com/RonaldoChavez76/Ejercicio5MyAPIGestor/actions) | [SonarCloud](https://sonarcloud.io/project/overview?id=RonaldoChavez76_Ejercicio5MyAPIGestor))
* **Frontend:** https://github.com/RonaldoChavez76/Ejercicio5Cliente ([GitHub Actions](https://github.com/RonaldoChavez76/Ejercicio5Cliente/actions) | [SonarCloud](https://sonarcloud.io/project/overview?id=RonaldoChavez76_Ejercicio5Cliente))
* **IaC y Observabilidad:** https://github.com/RonaldoChavez76/circuito-devops-iac ([GitHub Actions](https://github.com/RonaldoChavez76/circuito-devops-iac/actions))

---

## Estructura del Repositorio

```text
circuito-devops-iac/
├── .github/workflows/
│   └── ci-iac.yml                      # Workflow en GitHub Actions (Terraform, Semgrep IaC, Render)
├── render/
│   └── render.yaml                     # Blueprint declarativo para Render Cloud (BD externa)
├── terraform/
│   ├── versions.tf                     # Proveedor Docker (kreuzwerker/docker ~> 3.0.2)
│   ├── variables.tf                    # Parametros, host_monitoring_dir y variables sensibles
│   ├── main.tf                         # Red, alias DNS prometheus y contenedores Prometheus + Grafana
│   ├── outputs.tf                      # Salidas de endpoints aprovisionados
│   └── .terraform.lock.hcl             # Archivo de bloqueo de dependencias
├── ansible/
│   ├── inventory.ini                   # Inventario local y hosts Render Cloud
│   └── playbook.yml                    # Validacion de servicios y endpoints Actuator
├── monitoreo/
│   ├── docker-compose.monitoring.yml   # Orquestacion alternativa de Prometheus + Grafana
│   ├── prometheus/
│   │   ├── prometheus.yml              # Scrape dual: local (:8081/:8082) y Render Cloud HTTPS
│   │   └── alert_rules.yml             # Reglas de alerta por entorno (local y render-cloud)
│   └── grafana/provisioning/           # Datasource y Dashboard aprovisionados como codigo
├── rendimiento-k6/
│   └── load_test.js                    # Prueba de carga controlada con umbrales (p95 < 500 ms)
├── reportes/                           # Evidencias exportadas (Terraform apply, Semgrep IaC, k6)
├── Jenkinsfile                         # Cuarto pipeline CI/CD local (CircuitoDevOps-IaC)
├── config.xml                          # Definicion del job en Jenkins
├── .gitignore
└── README.md
```

---

## Configuracion Segura e Instrucciones de Reproduccion

Ninguna contrasena, token o llave privada se almacena en este repositorio. Todas las credenciales requeridas se inyectan mediante variables de entorno o secretos:

* `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`: configuradas en el panel de Render (`sync: false` en `render.yaml`) apuntando a TiDB Cloud (`dbgestor-cloud`).
* `SONAR_TOKEN`: secreto almacenado en GitHub Actions para analizar Backend y Frontend en SonarCloud.
* `TF_VAR_db_password`: variable sensible requerida por Terraform cuando se parametriza acceso a base de datos.

### 1. Validacion y Aprovisionamiento con Terraform

```bash
docker run --rm -v "$(pwd):/work" -w /work/terraform hashicorp/terraform:latest init -backend=false
docker run --rm -v "$(pwd):/work" -w /work/terraform hashicorp/terraform:latest fmt -check
docker run --rm -v "$(pwd):/work" -w /work/terraform hashicorp/terraform:latest validate
```

### 2. Ejecucion de Prueba de Carga Controlada (Grafana k6)

```bash
docker run --rm --add-host=host.docker.internal:host-gateway \
  -v "$(pwd)/rendimiento-k6:/scripts" \
  -v "$(pwd)/reportes:/reportes" \
  grafana/k6:latest run /scripts/load_test.js
```

### 3. Verificacion Automatizada con Ansible

```bash
ansible-playbook -i ansible/inventory.ini ansible/playbook.yml
```
