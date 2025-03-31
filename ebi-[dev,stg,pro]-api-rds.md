Solicitud de Instancia Amazon Relational Database Service (RDS)
========================================================

* Descripción del propósito de la instancia(s). (Breve, 1 Linea)
    * RDS Para la permanencia de datos en el backend del proyecto.
  
* Nombre/e-mail de Dueño y Relevo de la instancia(s).
  
  Rol|Nombre|E-Mail
  ---|---|---
  Dueño|Jorge Villanueva|<jorge.villanueva@freshconsulting.com>
  Relevo|Victor Franco|<victor.franco@freshconsulting.com>

* Nombre propuesto para la instancia(s). [1]
    * ebi-[dev,stg,pro]-api-db

* Nombre propuesto para schema de base de datos. [2]
    * ebi
    * keycloak

* Motor de base de datos. (Default MySQL/Lastest)
    * Postgres 16

* Tipo de instancia. (Default db.t3.micro)
    * db.t3.micro

* Multi AZ. (Default Desactivado - Recomendado en instancias productivas.)
    * DEV, STG - Desactivado
    * PRO - Activado

* Etapa de la instancia. (Default DEV, STG y PRO)
    * dev, stg, pro

* Almacenamiento requerido. (Default 20 GB en EBS)
    * 20 GB

* Periodo de retención de Backups/Snapshots. (Default - DEV 1 día, STG 3 días y PRO 7 días)
    * DEV 1 día, STG 3 días y PRO 7 días

* Configuración adicional- Parametros de base de datos. [1]
* Replica. [1]
  * Nombre de instancia origen.
  * Replicar inter-región. [1]

Para más información sobre instancias RDS consulta:  
[Overview](https://aws.amazon.com/rds/)  
[Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)  
[Instance Types](https://aws.amazon.com/rds/instance-types/)  
[MySQL on Amazon RDS Versions](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_MySQL.html#MySQL.Concepts.VersionMgmt)  
[MariaDB on Amazon RDS Versions](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_MariaDB.html#MariaDB.Concepts.VersionMgmt)  
[Microsoft SQL Server Versions on Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_SQLServer.html#SQLServer.Concepts.General.VersionSupport)  
[Oracle on Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_Oracle.html)  
[Supported PostgreSQL Database Versions](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_PostgreSQL.html#PostgreSQL.Concepts.General.DBVersions)

*Notas:*  
[1] Opcional.  
[2] Opcional, no requerido. Por defecto no se genera "schema".  
