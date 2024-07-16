# Solictud de reglas de comunicación

* Internas (Red local/Mismo Site).

| IP/Red y  Hostname/Dominio Origen         | IP/Red y  Hostname/Dominio Destino        | Puerto Destino | Solicita | Propósito/Servicio                                                |
|-------------------------------------------|-------------------------------------------|----------------|----------|-------------------------------------------------------------------|
| ebi-dev-airflow-worker-i1.[TO_BE_DEFINED] | ebi-dev-config-data.[TO_BE_DEFINED]       | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use the S3 services to store the data for milk group              |
| ebi-dev-airflow-worker-i1.[TO_BE_DEFINED] | ebi-dev-raw-data.[TO_BE_DEFINED]          | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use the S3 services to store the data for milk group              |
| ebi-dev-airflow-worker-i1.[TO_BE_DEFINED] | ebi-dev-master-data.[TO_BE_DEFINED]       | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use the S3 services to store the data for milk group              |
| ebi-stg-airflow-worker-i1.[TO_BE_DEFINED] | ebi-stg-config-data.[TO_BE_DEFINED]       | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use the S3 services to store the data for milk group              |
| ebi-stg-airflow-worker-i2.[TO_BE_DEFINED] | ebi-stg-config-data.[TO_BE_DEFINED]       | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use the S3 services to store the data for milk group              |
| ebi-stg-airflow-worker-i3.[TO_BE_DEFINED] | ebi-stg-config-data.[TO_BE_DEFINED]       | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use the S3 services to store the data for milk group              |
| ebi-stg-airflow-worker-i4.[TO_BE_DEFINED] | ebi-stg-config-data.[TO_BE_DEFINED]       | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use the S3 services to store the data for milk group              |
| ebi-stg-airflow-worker-i1.[TO_BE_DEFINED] | ebi-stg-raw-data.[TO_BE_DEFINED]          | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use the S3 services to store the data for milk group              |
| ebi-stg-airflow-worker-i2.[TO_BE_DEFINED] | ebi-stg-raw-data.[TO_BE_DEFINED]          | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use the S3 services to store the data for milk group              |
| ebi-stg-airflow-worker-i3.[TO_BE_DEFINED] | ebi-stg-raw-data.[TO_BE_DEFINED]          | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use the S3 services to store the data for milk group              |
| ebi-stg-airflow-worker-i4.[TO_BE_DEFINED] | ebi-stg-raw-data.[TO_BE_DEFINED]          | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use the S3 services to store the data for milk group              |
| ebi-stg-airflow-worker-i1.[TO_BE_DEFINED] | ebi-stg-master-data.[TO_BE_DEFINED]       | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use the S3 services to store the data for milk group              |
| ebi-stg-airflow-worker-i2.[TO_BE_DEFINED] | ebi-stg-master-data.[TO_BE_DEFINED]       | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use the S3 services to store the data for milk group              |
| ebi-stg-airflow-worker-i3.[TO_BE_DEFINED] | ebi-stg-master-data.[TO_BE_DEFINED]       | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use the S3 services to store the data for milk group              |
| ebi-stg-airflow-worker-i4.[TO_BE_DEFINED] | ebi-stg-master-data.[TO_BE_DEFINED]       | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use the S3 services to store the data for milk group              |
| ebi-pro-airflow-worker-i1.[TO_BE_DEFINED] | ebi-pro-config-data.[TO_BE_DEFINED]       | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use the S3 services to store the data for milk group              |
| ebi-pro-airflow-worker-i2.[TO_BE_DEFINED] | ebi-pro-config-data.[TO_BE_DEFINED]       | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use the S3 services to store the data for milk group              |
| ebi-pro-airflow-worker-i3.[TO_BE_DEFINED] | ebi-pro-config-data.[TO_BE_DEFINED]       | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use the S3 services to store the data for milk group              |
| ebi-pro-airflow-worker-i4.[TO_BE_DEFINED] | ebi-pro-config-data.[TO_BE_DEFINED]       | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use the S3 services to store the data for milk group              |
| ebi-pro-airflow-worker-i1.[TO_BE_DEFINED] | ebi-pro-raw-data.[TO_BE_DEFINED]          | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use the S3 services to store the data for milk group              |
| ebi-pro-airflow-worker-i2.[TO_BE_DEFINED] | ebi-pro-raw-data.[TO_BE_DEFINED]          | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use the S3 services to store the data for milk group              |
| ebi-pro-airflow-worker-i3.[TO_BE_DEFINED] | ebi-pro-raw-data.[TO_BE_DEFINED]          | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use the S3 services to store the data for milk group              |
| ebi-pro-airflow-worker-i4.[TO_BE_DEFINED] | ebi-pro-raw-data.[TO_BE_DEFINED]          | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use the S3 services to store the data for milk group              |
| ebi-pro-airflow-worker-i1.[TO_BE_DEFINED] | ebi-pro-master-data.[TO_BE_DEFINED]       | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use the S3 services to store the data for milk group              |
| ebi-pro-airflow-worker-i2.[TO_BE_DEFINED] | ebi-pro-master-data.[TO_BE_DEFINED]       | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use the S3 services to store the data for milk group              |
| ebi-pro-airflow-worker-i3.[TO_BE_DEFINED] | ebi-pro-master-data.[TO_BE_DEFINED]       | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use the S3 services to store the data for milk group              |
| ebi-pro-airflow-worker-i4.[TO_BE_DEFINED] | ebi-pro-master-data.[TO_BE_DEFINED]       | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use the S3 services to store the data for milk group              |
| ebi-dev-airflow-worker-i1.[TO_BE_DEFINED] | glue.[TO_BE_DEFINED]                      | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use glue to execute crawlers to discover data, jobs for hard work |
| ebi-stg-airflow-worker-i1.[TO_BE_DEFINED] | glue.[TO_BE_DEFINED]                      | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use glue to execute crawlers to discover data, jobs for hard work |
| ebi-stg-airflow-worker-i2.[TO_BE_DEFINED] | glue.[TO_BE_DEFINED]                      | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use glue to execute crawlers to discover data, jobs for hard work |
| ebi-stg-airflow-worker-i3.[TO_BE_DEFINED] | glue.[TO_BE_DEFINED]                      | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use glue to execute crawlers to discover data, jobs for hard work |
| ebi-stg-airflow-worker-i4.[TO_BE_DEFINED] | glue.[TO_BE_DEFINED]                      | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use glue to execute crawlers to discover data, jobs for hard work |
| ebi-pro-airflow-worker-i1.[TO_BE_DEFINED] | glue.[TO_BE_DEFINED]                      | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use glue to execute crawlers to discover data, jobs for hard work |
| ebi-pro-airflow-worker-i2.[TO_BE_DEFINED] | glue.[TO_BE_DEFINED]                      | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use glue to execute crawlers to discover data, jobs for hard work |
| ebi-pro-airflow-worker-i3.[TO_BE_DEFINED] | glue.[TO_BE_DEFINED]                      | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use glue to execute crawlers to discover data, jobs for hard work |
| ebi-pro-airflow-worker-i4.[TO_BE_DEFINED] | glue.[TO_BE_DEFINED]                      | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Use glue to execute crawlers to discover data, jobs for hard work |
| ebi-dev-airflow-worker-i1.[TO_BE_DEFINED] | athena.[TO_BE_DEFINED]                    | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Query to aws athena to work with the extracted data               |
| ebi-stg-airflow-worker-i1.[TO_BE_DEFINED] | athena.[TO_BE_DEFINED]                    | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Query to aws athena to work with the extracted data               |
| ebi-stg-airflow-worker-i2.[TO_BE_DEFINED] | athena.[TO_BE_DEFINED]                    | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Query to aws athena to work with the extracted data               |
| ebi-stg-airflow-worker-i3.[TO_BE_DEFINED] | athena.[TO_BE_DEFINED]                    | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Query to aws athena to work with the extracted data               |
| ebi-stg-airflow-worker-i4.[TO_BE_DEFINED] | athena.[TO_BE_DEFINED]                    | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Query to aws athena to work with the extracted data               |
| ebi-pro-airflow-worker-i1.[TO_BE_DEFINED] | athena.[TO_BE_DEFINED]                    | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Query to aws athena to work with the extracted data               |
| ebi-pro-airflow-worker-i2.[TO_BE_DEFINED] | athena.[TO_BE_DEFINED]                    | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Query to aws athena to work with the extracted data               |
| ebi-pro-airflow-worker-i3.[TO_BE_DEFINED] | athena.[TO_BE_DEFINED]                    | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Query to aws athena to work with the extracted data               |
| ebi-pro-airflow-worker-i4.[TO_BE_DEFINED] | athena.[TO_BE_DEFINED]                    | 443/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Query to aws athena to work with the extracted data               |
| ebi-dev-airflow-worker-i1.[TO_BE_DEFINED] | ebi-dev-airflow-broker-i1.[TO_BE_DEFINED] | 6379/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Redis as broker to manage the workers                           |
| ebi-stg-airflow-worker-i1.[TO_BE_DEFINED] | ebi-stg-airflow-broker-i1.[TO_BE_DEFINED] | 6379/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Redis as broker to manage the workers                           |
| ebi-stg-airflow-worker-i2.[TO_BE_DEFINED] | ebi-stg-airflow-broker-i1.[TO_BE_DEFINED] | 6379/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Redis as broker to manage the workers                           |
| ebi-stg-airflow-worker-i3.[TO_BE_DEFINED] | ebi-stg-airflow-broker-i1.[TO_BE_DEFINED] | 6379/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Redis as broker to manage the workers                           |
| ebi-stg-airflow-worker-i4.[TO_BE_DEFINED] | ebi-stg-airflow-broker-i1.[TO_BE_DEFINED] | 6379/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Redis as broker to manage the workers                           |
| ebi-pro-airflow-worker-i1.[TO_BE_DEFINED] | ebi-pro-airflow-broker-i1.[TO_BE_DEFINED] | 6379/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Redis as broker to manage the workers                           |
| ebi-pro-airflow-worker-i2.[TO_BE_DEFINED] | ebi-pro-airflow-broker-i1.[TO_BE_DEFINED] | 6379/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Redis as broker to manage the workers                           |
| ebi-pro-airflow-worker-i3.[TO_BE_DEFINED] | ebi-pro-airflow-broker-i1.[TO_BE_DEFINED] | 6379/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Redis as broker to manage the workers                           |
| ebi-pro-airflow-worker-i4.[TO_BE_DEFINED] | ebi-pro-airflow-broker-i1.[TO_BE_DEFINED] | 6379/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | Redis as broker to manage the workers                           |

| ebi-dev-airflow-worker-i1.[TO_BE_DEFINED] | ebi-dev-file-system.[TO_BE_DEFINED] | 2049/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | EFS directory to have the dag source code                           |
| ebi-stg-airflow-worker-i1.[TO_BE_DEFINED] | ebi-stg-file-system.[TO_BE_DEFINED] | 2049/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | EFS directory to have the dag source code                           |
| ebi-stg-airflow-worker-i2.[TO_BE_DEFINED] | ebi-stg-file-system.[TO_BE_DEFINED] | 2049/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | EFS directory to have the dag source code                           |
| ebi-stg-airflow-worker-i3.[TO_BE_DEFINED] | ebi-stg-file-system.[TO_BE_DEFINED] | 2049/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | EFS directory to have the dag source code                           |
| ebi-stg-airflow-worker-i4.[TO_BE_DEFINED] | ebi-stg-file-system.[TO_BE_DEFINED] | 2049/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | EFS directory to have the dag source code                           |
| ebi-pro-airflow-worker-i1.[TO_BE_DEFINED] | ebi-pro-file-system.[TO_BE_DEFINED] | 2049/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | EFS directory to have the dag source code                           |
| ebi-pro-airflow-worker-i2.[TO_BE_DEFINED] | ebi-pro-file-system.[TO_BE_DEFINED] | 2049/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | EFS directory to have the dag source code                           |
| ebi-pro-airflow-worker-i3.[TO_BE_DEFINED] | ebi-pro-file-system.[TO_BE_DEFINED] | 2049/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | EFS directory to have the dag source code                           |
| ebi-pro-airflow-worker-i4.[TO_BE_DEFINED] | ebi-pro-file-system.[TO_BE_DEFINED] | 2049/tcp               | Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com> | EFS directory to have the dag source code                           |



* Externas. (Internet, VPN, VPC Peering o Direct Connect)

| IP/Red y  Hostname/Dominio Origen | IP/Red y Hostname/Dominio Destino | Puerto Destino | Proxy(URL o Activo) [1] | Solicita | Propósito/Servicio | Dueño/ Relevo | Locación |
|-----------------------------------|-----------------------------------|----------------|-------------------------|----------|--------------------|---------------|----------|
|                                   |                                   |                |                         |          |                    |               |          |

*Notas:*  
[1] Uso de Infraestructura.  


> Versión 1.2_202100505
