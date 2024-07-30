# Solicitud de Bucket S3

* Descripción del propósito del Bucket. (Breve, 1 Linea)
    * To save the Airflow process logs, Airflow plugins, Glue job code
  
* Nombre/e-mail de Dueño y Relevo del Bucket.
    * Jorge Luis Villanueva <jorge.villanueva@freshconsulting.com>
    * Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com>

* Nombre propuesto para el Bucket. [1]  
    * ebi-[dev,stg,pro]-config-data

* Etapa del Bucket. (Default DEV, STG y PRO)
    * Default

* Propiedades del Bucket. [1]  
  * Activar versionamiento. (Default Desactivado)  
  * Activar bitacoras. (Default Desactivado)  
  * Público (Visibilidad) (Default Privado)  
  * Website (Default Desactivado) [4]  
    * Index Document (Default index.html)  
    * Error Docuemnt (Default 404.html)  
  * Transfer Acelerator. (Default Desactivado)  

*Notas:*  
[1] Opcional.  
[2] Uso interno de Infraestructura.  
[3] [Accessing a bucket - Working with Amazon S3 Buckets - Amazon Simple Storage Service](https://docs.aws.amazon.com/AmazonS3/latest/dev/UsingBucket.html#access-bucket-intro)  
[4] [Website endpoints - Amazon Simple Storage Service](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteEndpoints.html)
[5] [Virtual hosting of buckets - Amazon Simple Storage Service](https://docs.aws.amazon.com/AmazonS3/latest/userguide/VirtualHosting.html)

Para más información sobre Amazon S3 consulta:  
[Overview](https://aws.amazon.com/s3/)  
[Documentation](https://docs.aws.amazon.com/AmazonS3/latest/dev/Welcome.html)  

> Versión 1.5_20210226
