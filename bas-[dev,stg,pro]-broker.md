# Solicitud de instancia de Amazon ElastiCache

* Descripción del propósito del ElastiCache. (Breve, 1 Linea)
    * Instancia que funje como intermediraio que reenvía mensajes del scheduler al worker de Airflow.

* Nombre/e-mail de Dueño y Relevo del ElastiCache.
    * Jorge Luis Villanueva Atrisco <jorge.villanueva@atomic32.com>
    * Erick Rodriguez Alcantar <erick.rodriguez@atomic32.com>

* Nombre propuesto para el ElastiCache. (Opcional)
    * ebi-[dev,stg,pro]-broker

* Etapa del ElastiCache. (Default DEV, STG y PRO)
    * Default

* Engine. (Redis/Memcached)
    * Redis

* Engine Version. (Compatibility - Opcional)
    * 7.0

* Tipo de nodo. (Default cache.t3.micro)
    * DEV: cache.t4g.micro
    * STG: cache.t4g.small
    * PRO: cache.t4g.medium

* Habiltar modo Cluster. (Solo en Redis. Default Desactivado)  
Solo para [stg,pro]
  * Número de Shards.
    * 2

  * Número de replicas por Shards.
    * 1

* Multi AZ. (Default Desactivado - Recomendado en instancias productivas.)
    * DEV: Default
    * STG, PRO: Activado

* Encryption at-rest. (Default Desactivado - Recomendado en instancias productivas.)
    * DEV: Default
    * STG, PRO: Activado

* Encryption in-transit. (Default Desactivado - Recomendado en instancias productivas.)
    * DEV: Default
    * STG, PRO: Activado

* Redis AUTH. (Default Desactivado - Recomendado en instancias productivas.)
    * DEV: Default
    * STG, PRO: Activado

* Periodo de retención de Backups/Snapshots. (Default - DEV 1 día, STG 3 días y PRO 7 días)
    * Default

* Configuración adicional- Parámetros de instancia. [1]
* Endpoint. (Entrega) [2]
    * DEV: ebi-dev-broker.aws-us-east-1.ebi.i
    * STG: ebi-stg-broker.aws-us-east-1.ebi.i
    * PRO: ebi-pro-broker.aws-us-east-1.ebi.i

*Notas:*  
[1] Opcional.  
[2] Uso interno de Infraestructura.  

Para más información sobre Amazon ElastiCache consulta:  
[Overview](https://aws.amazon.com/elasticache/)  
[Documentation](https://docs.aws.amazon.com/AmazonElastiCache/latest/red-ug/WhatIs.html)  
[Node types](https://aws.amazon.com/elasticache/pricing/?nc=sn&loc=5)  
[Redis-specific parameters - Amazon ElastiCache for Redis](https://docs.aws.amazon.com/AmazonElastiCache/latest/red-ug/ParameterGroups.Redis.html)  


> Versión 1.2_20220218
