# Solicitud de usuario de AWS Identity and Access Management (Programmatic access)

* Nombre/e-mail de Dueño y Relevo. [1]  
    * Jorge Luis Villanueva <jorge.villanueva@freshconsulting.com>  
    * Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com>  
  

* Aplicativo/Componente.  
    * ebi-pro-worker-i[1-4]
  

* Etapa. (DEV, STG, PRO)  
    * PRO  

| Servicio AWS | Recurso AWS                                                | AWS Actions                                                                                                                                                                                                                                                                                                   |
|--------------|------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| AWS Glue     | Jobs                                                       | "glue:CreateJob", "glue:DeleteJob", "glue:BatchGetJobs", "glue:GetJob", "glue:GetJobBookmark", "glue:GetJobRun", "glue:GetJobRuns", "glue:GetJobs", "glue:ListJobs", "glue:ResetJobBookmark", "glue:StartJobRun", "glue:UpdateJob"                                                                            |
| AWS Glue     | Crawlers                                                   | "glue:BatchGetCrawlers", "glue:CreateCrawler", "glue:DeleteCrawler", "glue:GetCrawler", "glue:GetCrawlerMetrics", "glue:GetCrawlers", "glue:ListCrawlers", "glue:StartCrawler", "glue:StartCrawlerSchedule", "glue:StopCrawler", "glue:StopCrawlerSchedule", "glue:UpdateCrawler", "glue:UpdateCrawlerSchedule" |
| Amazon Athena | ebi-pro-query-workgroup                                    | "athena:StartQueryExecution", "athena:GetQueryResults", "athena:GetWorkGroup", "athena:StopQueryExecution", "athena:GetQueryExecution"                                                                                                                                                                        |
| Amazon S3 | ebi-pro-config-data, ebi-pro-raw-data, ebi-pro-master-data | "s3:PutObject", "s3:PutObjectAcl", "s3:GetObject", "s3:GetObjectAcl", "s3:DeleteObject", "s3:ListBucket"                                                                                                                                                                                                      |

* IAM Role(EC2) [2,3]
    * ebi-pro-worker-ec2
  

*Notas:*  
[1] El Dueño/Relevo deberá contar con una llave GPG para el envío de sus accesos de manera cifrada. (Adjuntar o enviar por un medio alterno)  
[2] Opcional.  
[3] Uso de infraestructura.

Para más información consulta:  
[Documentation](https://docs.aws.amazon.com/)  
[Actions, resources, and condition keys for AWS services - Service Authorization Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html)  

> Versión - 1.2_202010401
