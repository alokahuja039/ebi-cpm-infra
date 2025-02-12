# Solicitud de Instancias Elastic Cloud Compute (EC2)

* Descripción del propósito de la instancia(s). (Breve, 1 Linea)
    * Instancias que desplegarán aplicaciones web para la gestión de los KPIS de Select Insights.

* Nombre/e-mail de Dueño y Relevo de la instancia(s).
    * Jorge Luis Villanueva <jorge.villanueva@freshconsulting.com>
    * Jennifer López <jenifer.lopez@freshconsulting.com>

* Nombre propuesto para la instancia(s). [1]
    * ebi-[dev,stg,pro]-selectinsight-web-i[1,2]

* Numero de instancias a desplegar. (Default 1)
    * DEV: 1
    * STG: 2
    * PRO: 2

* Sistema Operativo. (Default Debian 12)
    * Debian 12

* Tipo de instancia. (Default t3a.nano)
    * t3a.nano

* Etapa de la instancia. (Default DEV, STG y PRO)
    * DEV, STG y PRO

* Almacenamiento requerido. (Default 8 GB en EBS para uso del aplicativo)
    * 8 GB en EBS para uso del aplicativo

* Requerimiento de Software pre-instalado/cargado. [1]
    * Npm v11.1.0
    * React v18.3.1
    * Vite v6.0.1
    * Docker
    * Docker-compose
    * Htop
    * Curl
    * Telnet
    * Aws client

* Punto de montaje.(Tipo, destino y montaje) [1][2]


*Notas:*  
[1] Opcional.  
[2] Enviar en un correo cifrado usuario/contraseña/passphrase del punto de montaje.  

Para más información sobre Amazon Elastic Compute Cloud (EC2) consulta:  
[Overview](https://aws.amazon.com/ec2/)  
[Documentation](https://docs.aws.amazon.com/ec2/index.html)  
[Instance Types](https://aws.amazon.com/ec2/instance-types)  

> Versión 1.6_20230720  
