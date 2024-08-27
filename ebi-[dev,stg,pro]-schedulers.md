# Solicitud de Instancias Elastic Cloud Compute (EC2)

* Descripción del propósito de la instancia(s). (Breve, 1 Linea)
    * Intancias para levantar Airflow scheduler encargado de analizar los DAG, verificar su intervalo de programación y (si la programación de los DAG ya pasó) comienza a programar la ejecución de las tareas de los DAG pasándolas a los workers de Airflow.

* Nombre/e-mail de Dueño y Relevo de la instancia(s).
    * Jorge Luis Villanueva Atrisco <jorge.villanueva@atomic32.com>
    * Erick Rodriguez Alcantar <erick.rodriguez@atomic32.com>

* Nombre propuesto para la instancia(s). [1]
    ebi-[dev,stg,pro]-scheduler-i[1,2]

* Numero de instancias a desplegar. (Default 1)
    * 1 en DEV
    * 2 en STG y PRO

* Sistema Operativo. (Default Debian 12)
    * Default

* Tipo de instancia. (Default t3a.nano)
    * [DEV]-t3a.medium
    * [STG]-t3a.medium
    * [PRO]-t3a.medium

* Etapa de la instancia. (Default DEV, STG y PRO)
    * DEV, STG, PRO

* Almacenamiento requerido. (Default 8 GB en EBS para uso del aplicativo)
    * Default

* Requerimiento de Software pre-instalado/cargado. [1]
    * Python: 3.8 o superior
    * Docker
    * Docker-compose
    * Htop
    * Curl
    * Telnet
    * Aws client


* Punto de montaje.(Tipo, destino y montaje) [1][2]
    * Montaje: /SharedData
    * Tipo: EFS
    * Destino: ebi-[dev,stg,pro]-file-system.aws-us-east-1.ebi.i

*Notas:*  
[1] Opcional.  
[2] Enviar en un correo cifrado usuario/contraseña/passphrase del punto de montaje.  

Para más información sobre Amazon Elastic Compute Cloud (EC2) consulta:  
[Overview](https://aws.amazon.com/ec2/)  
[Documentation](https://docs.aws.amazon.com/ec2/index.html)  
[Instance Types](https://aws.amazon.com/ec2/instance-types)  

> Versión 1.6_20230720  
