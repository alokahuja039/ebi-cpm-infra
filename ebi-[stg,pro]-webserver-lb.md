# Solicitud de Load Balancer Application/Network/Gateway

* Tipo. (Default Application)
    * Default

* Interno o Externo. (Default Interno)
    * Default

* Puerto(s) HTTP/HTTPS/TCP que expondrá el Load Balancer. (Default HTTPS/443)
    * Default

* Dominio a publicar en el Load Balancer. [1,2]
    * 	ebi-[stg,pro]-webserver.aws-us-east-1.ebi.i
    
* Instancia(s) EC2 a exponer.
    * ebi-[stg,pro]-webserver-i[1,2]

* Puerto(s) HTTP/HTTPS/TCP de las instancia(s) que consumirá el Load Balancer. (Default HTTPS/443)
    * HTTP/8080

* Path de HealthCheck que monitoreará el Elastic Load Balancer para comprobar la disponibilidad del servicio expuesto en las instancias. (Default /healthcheck) [3]
    * /health

* Routing - Host, Path, HTTP header/method, etc. [1,3]

* Atributos. (Atributo:Valor) [1]

* Access Logs. (Bucket S3 y Prefix) [1]

* DNS para alta en Zona DNS Externa. [4]

* Reglas administradas de AWS para WAF. (Regla:Valor) [1]  

Para más información sobre Amazon Elastic Load Balancer (ELB) consulta:  
[Overview](https://aws.amazon.com/elasticloadbalancing/)  
[Documentación](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)  
[What is an Application Load Balancer? - Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)  
[What is a Network Load Balancer? - Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html)  
[What is a Gateway Load Balancer? - Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/introduction.html)  
[Load balancer Attributes - Application Load Balancers - Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html#load-balancer-attributes)  
[AWS Managed Rules rule groups list - AWS WAF, AWS Firewall Manager, and AWS Shield Advanced](https://docs.aws.amazon.com/waf/latest/developerguide/aws-managed-rule-groups-list.html)  

*Notas:*  
[1] Opcional  
[2] Es requerido, si será utilizado con un dominio que no administre Infraestructura.  
[3] No aplica para Network.  
[4] Uso de Infraestructura.  

> Versión 2.3_20220304
