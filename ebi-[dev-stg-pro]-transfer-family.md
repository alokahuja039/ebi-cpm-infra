# Solicitud AWS Transfer Family

* Descripción del propósito de AWS Transfer Family (Breve, 1 Linea)
    * Permitir la transferencia de archivos a través de SFTP y almacenar dichos archivos en un bucket S3
* Nombre/e-mail de Dueño y Relevo de AWS Transfer Family.
    * Jorge Luis Villanueva Atrisco <jorge.villanueva@atomic32.com>
    * Erick Rodriguez Alcantar <erick.rodriguez@atomic32.com>
* Nombre propuesto para el servidor. [1]
    * ebi-[dev,stg,pro]-transfer   
* Etapa. (Default DEV, STG y PRO)
    * DEV, STG y PRO
* Protocolos a habilitar (SFTP, AS2, FTPS, FTP. Default SFTP).
    * SFTP
* Proveedor de identidad (Servicio gestionado, AWS Directory Service, Custom Identity Provider. Default Servicio
  gestionado).
    * Servicio gestionado
* Configuración de Endpoint(Público accesible en internet, Privado. Default privado).
    * Privado
* Endpoint y zonas de diponibilidad (Aplica únicamente para endpoints privados. Default VPC Alojada, zona de
  disponibilidad 1a).
    * VPC Alojada, zona de disponibilidad 1a
* Almacenamiento de los datos (S3, EFS).
    * S3
        * ebi-[dev,stg,pro]-raw-data/smp/data/core_kpi_files/
* Endpoint. (Entrega) [2]
    * ebi-transfer-server.aws-us-east-1.ebi.i

Para más información sobre Amazon Transfer Family consulta:
[AWS Transfer Family](https://aws.amazon.com/es/aws-transfer-family/)
[Configuring an SFTP, FTPS, or FTP server endpoint](https://docs.aws.amazon.com/transfer/latest/userguide/sftp-for-transfer-family.html)


*Notas:*  
[1] Opcional.  
[2] Uso interno de Infraestructura. 

> Versión 1.0.0_20250328