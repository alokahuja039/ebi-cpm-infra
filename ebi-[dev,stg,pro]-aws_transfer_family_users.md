# Solicitud de usuario de AWS Transfer Family


| Nombre completo | Correo electrónico | Username[2]         | Etapa       | Transfer Family Server | Tipo de almacenamiento[3] | Recurso AWS[4] | Home directory | AWS Actions | Llave pública RSA  | Vigencia[1]|
|----------------|--------------------|---------------------|-------------|-----------------------|----------------------|----------------|----------------|-------------|--------------------|------------|
| Blake Williams               | bwilliams@itque.net                   | ebi-[dev,stg,pro]-bwilliams | dev,stg,pro | ebi-[dev,stg,pro]-transfer                      | S3   |ebi-[dev,stg,pro]-raw-data                       | /smp/data/core_kpi_files/       | "s3:PutObject"               |---- BEGIN SSH2 PUBLIC KEY ----<br>Comment: "rsa-key-20250414"<br>AAAAB3NzaC1yc2EAAAADAQABAAABAQCxlRPiLxrJgi9R02tssmeK/XU4dzjkhybD<br>u75ONIL9oQ757lGCSXM3fEn57l0Q4M0C21t2a8hGLHRjZlWY3ZEdTP8uIPkvM46Q<br>L9reE0Telf934qUpwAQC8tJO/A6RpyehzBebqEbs+3jNsvCvTQ6H9USpINrgJLQ1<br>pwDS0zaFnSc6b7xdddxqqJ3GLD5XfEZcF4oNFldnPfuVFJfn4ZqDa50cla4u1YO/<br>7hLAsJVnN6GffiVJutiaxqriP/QyuYg1LQp4Oz7MUkyNIq7Ge0Kwbu/TAn4KcYOb<br>b+AfAQ6Y4OgnaLYTcv74ZLOGWtaJ+wJpyuUQCqjgrqgaFEni9cKd<br>---- END SSH2 PUBLIC KEY ----<br>             |             |

*Notas:*  
[1] Opcional.  
[2] Seguir el estándar de nombrado \<projectprefix-stageprefix-username\>  
[3] S3/EFS  
[4] Nombre de bucket S3 o EFS

Para más información sobre usuarios administrados de AWS Transfer Family consulta:  
[Working with service-managed users](https://docs.aws.amazon.com/transfer/latest/userguide/service-managed-users.html)  
[Creating an S3 bucket access policy](https://docs.aws.amazon.com/transfer/latest/userguide/users-policies-all-access.html)  
[AWS Documentation](https://docs.aws.amazon.com/)  

> Versión - 1.0_20250414  
