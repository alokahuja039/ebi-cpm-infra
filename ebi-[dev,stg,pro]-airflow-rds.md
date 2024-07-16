# Solicitud de Instancia Amazon Relational Database Service (RDS)

* Descripción del propósito de la instancia(s). (Breve, 1 Linea)
    * Instancia para almacenar la metadata de Airflow

* Nombre/e-mail de Dueño y Relevo de la instancia(s).
    * Jorge Luis Villanueva Atrisco <jorge.villanueva@atomic32.com>
    * Erick Rodriguez Alcantar <erick.rodriguez@atomic32.com>

* Nombre propuesto para la instancia(s). [1]
    * ebi-[dev,stg,pro]-airflow-metadata-i1

* Nombre propuesto para schema de base de datos. [2]
    * ebi_airflowdb

* Motor de base de datos. (Default MySQL/Lastest)
    * PostgreSQL 16.3

* Tipo de instancia. (Default db.t4g.micro)
    * DEV: db.t4g.small
    * STG, PRO: db.t4g.medium

* Multi AZ. (Default Desactivado - Recomendado en instancias productivas.)
    * DEV: Default
    * STG, PRO: Activado

* Etapa de la instancia. (Default DEV, STG y PRO)
    * Default

* Almacenamiento requerido. (Default 20 GB en EBS)
    * DEV: Default
    * STG, PRO: 50 GB

* Periodo de retención de Backups/Snapshots. (Default - DEV 1 día, STG 3 días y PRO 7 días)
    * Default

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

> Versión - 1.1_20230523  
