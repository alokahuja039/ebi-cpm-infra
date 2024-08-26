# Solicitud de AWS Glue

* Nombre/e-mail de Dueño y Relevo del recurso(s).
    * Jorge Luis Villanueva <jorge.villanueva@freshconsulting.com>
    * Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com>

* Permisos (Seleccionar 1 o más)
    * Databases and Tables.  
    * Crawlers and Classifiers.  
    * Workflows  
    * Jobs.  
    * Triggers.
    * Security configurations.  

* Conexiones (Seleccionar 1 o más)

* Almacenamiento de Datos. (Seleccionar 1 o más)
    * Amazon S3.
        * ebi-dev-config-data
        * ebi-dev-raw-data
        * ebi-dev-master-data
        * ebi-stg-config-data
        * ebi-stg-raw-data
        * ebi-stg-master-data            
        * ebi-pro-config-data
        * ebi-pro-raw-data
        * ebi-pro-master-data

* IAM Role [2]
    * ebi-[dev,stg,pro]-glue-role
* IAM Group [2]
    * ebi-developers-glue-[dev,stg,pro]

*Notas:*  
Para el caso de:
    * ML Transforms, Dev Endpoints y Notebooks deberá de adicionarse una breve justificación para la habilitación de Roles IAM.  
    * Conexión JDBC se generará la conexión en la consola. Una vez generada actualizar Usuario y Contraseña.  
[1] Opcional.  
[2] Uso de infraestructura.  

Para más información sobre Amazon Glue consulta:  
[What Is AWS Glue? - AWS Glue](https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html)  

> Versión 2.1_20220210. 
