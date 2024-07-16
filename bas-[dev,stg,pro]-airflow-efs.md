# Solicitud de Amazon EFS

* Descripción del propósito de EFS (Breve, 1 Linea)
    * Compartir archivos entre el scheduler de Airflow y los workers, tales como el código de los DAGS, Logs, Plugin, Libs, etc.

* Nombre/e-mail de Dueño y Relevo de EFS.
    * Jorge Luis Villanueva Atrisco <jorge.villanueva@atomic32.com>
    * Erick Rodriguez Alcantar <erick.rodriguez@atomic32.com>

* Nombre propuesto para el recurso EFS. [1]
    * ebi-[dev,stg,pro]-airflow-efs

* File system type. (Default One Zone, Regional recomendado para etapas productivas)
    * DEV: Default
    * STG, PRO: Regional

* Periodo de retención de respaldos. (Default - DEV 1 día, STG 3 días y PRO 7 días) 
    * DEV, STG, PRO: Default

* Lifecycle policy (Default Desactivado) [1]


Para más información sobre Amazon EFS consulta:
[Amazon Elastic File System](https://aws.amazon.com/es/efs/)
[Creating EFS file systems](https://docs.aws.amazon.com/efs/latest/ug/creating-using-create-fs.html)
[EFS Best Practices](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/efs-best-practices.html)

*Notas:*  
[1] Opcional  

> Versión 1.0.0_20240715