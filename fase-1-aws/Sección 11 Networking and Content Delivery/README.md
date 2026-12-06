## Sección 11 - Networking and Content Delivery 🚀



### 🔑 Conceptos Clave Dominados:
- **232. Intro: Networking and Content Delivery:** 
- **233. VPC, Subnets, Internet Gateway, NAT Gateway:** VPC (Virtual Private Cloud) es tu red virtual privada y lógicamente aislada dentro de AWS donde despliegas tus recursos en la nube, gobernando el direccionamiento IP, la segmentación en subredes (Subnets) y el enrutamiento hacia Internet.
1. Jerarquía y Relación: Región -> Zona de Disponibilidad (AZ) -> VPC -> Subnet
2. Subredes Públicas vs. Privadas y Tablas de Enrutamiento (Route Tables): Public Subnet (Subred Pública), Private Subnet (Subred Privada), Route Tables (Tablas de Enrutamiento) (conjuntos de reglas que determinan hacia dónde se dirige el tráfico de red entre subredes y hacia Internet).
3. Conectividad a Internet: Internet Gateway vs. NAT Gateway: **Internet Gateway** (permite comunicación bidireccional entre Subredes Públicas e Internet), **NAT Gateway** (permitir que las Subredes Privadas puedan salir a Internet)

- **234. NACL, Security Groups, VPC Flow Logs:** Dentro de una Amazon VPC, la defensa perimetral de red y el diagnóstico de tráfico se articulan mediante dos capas de firewall complementarias (Network ACL y Security Groups) junto con una herramienta de auditoría de paquetes IP (VPC Flow Logs).
1. Network ACL (NACL) vs. Security Groups:
Network ACL (NACL): Nivel de operación -> Nivel de subred (Subnet)
					Tipo de reglas	   -> Soporta tanto reglas ALLOW como DENY
					Estado			   -> El tráfico de retorno debe permitirse explícitamente mediante reglas
					Orden de evaluación-> Procesa las reglas en orden numérico (de menor a mayor número)
					Origen/Destino de reglas -> Las reglas solo incluyen direcciones IP
					Aplicación		   -> Aplica automáticamente a todas las instancias dentro de las subredes asociadas

Security Group:     Nivel de operación -> Nivel de instancia
					Tipo de reglas	   -> únicamente reglas ALLOW
					Estado			   -> tráfico de retorno se permite automáticamente sin importar las reglas
					Orden de evaluación-> Evalúa todas las reglas antes de decidir si permite el tráfico
					Origen/Destino de reglas -> Puede referenciar direcciones IP y otros Security Groups
					Aplicación		   -> Solo aplica si se asigna explícitamente al lanzar o asociar la instancia
2. VPC Flow Logs: Captura de Metadatos de Tráfico IP, Monitoreo y Resolución de Problemas (auditar y diagnosticar problemas de conectividad entre subredes e Internet), Cobertura de Servicios Administrados (captura información de red proveniente de interfaces gestionadas por AWS), Destinos de Almacenamiento y Análisis (Los datos generados por VPC Flow Logs pueden enviarse directamente hacia Amazon S3, Amazon CloudWatch Logs y Amazon Kinesis Data Firehose).

- **235. VPC Peering, Endpoints, VPN, Direct Connect:** 
1. VPC Peering (Interconexión Privada entre VPCs)
2. VPC Endpoints (Acceso Privado a Servicios AWS)
3. Site-to-Site VPN vs. AWS Direct Connect (Conectividad Híbrida On-Premises):
	Site-to-Site VPN: 

[ CONECTIVIDAD ENTRE VPCs: VPC PEERING (No Transitivo / Sin CIDR solapado) ]
       ┌─────────┐   Peering A↔B   ┌─────────┐
       │  VPC A  │◄───────────────►│  VPC B  │
       └────▲────┘                 └────▲────┘
            │                           │
            │ Peering A↔C   Peering B↔C │  (Si A quiere hablar con C, requiere A↔C)
            └────────►┌─────────┐◄──────┘
                      │  VPC C  │
                      └─────────┘

  [ ACCESO PRIVADO A SERVICIOS AWS: VPC ENDPOINTS (Solo dentro de la VPC) ]
       ┌─────────────────────────────────────────────────────────────────────────┐
       │ VPC (Private Subnet)                                 					 │
       │  [Instancia EC2] ──► [Gateway Endpoint] ──► S3 / DDB 					 │
       │                  └──► [Interface ENI]    ──► CloudWatch, Kinesis, SQS...│ 
       └─────────────────────────────────────────────────────────────────────────┘

  [ CONECTIVIDAD HÍBRIDA: ON-PREMISES DC ◄──► AWS VPC ]
       ┌─────────────────┐   1. Site-to-Site VPN (Cifrado sobre Internet público)   ┌─────────┐
       │ On-premises DC  │═════════════════════════════════════════════════════════►│ AWS VPC │
       │ (Centro Datos)  │─────────────────────────────────────────────────────────►│         │
       └─────────────────┘   2. Direct Connect DX (Enlace físico privado, +1 mes)   └─────────┘


- **237. AWS PrivateLink:** exponer un servicio propio o de terceros hacia miles de VPCs de consumidores de manera completamente privada, manteniendo todo el tráfico dentro de la red interna de AWS sin atravesar Internet público.

[ 3rd PARTY VPC / SERVICE VPC ]                     [ YOUR VPC / CUSTOMER VPC ]
  ┌─────────────────────────────┐                     ┌─────────────────────────────┐
  │                             │    AWS Private      │                             │
  │  ┌───────────┐   ┌───────┐  │      Network        │  ┌───────┐   ┌───────────┐  │
  │  │Application├──►│  NLB  ├──┼─────────────────────┼─►│  ENI  ├──►│ Consumer  │  │
  │  │  Service  │   │       │  │   (AWS PrivateLink) │  │       │   │Application│  │
  │  └───────────┘   └───────┘  │                     │  └───────┘   └───────────┘  │
  │                             │                     │                             │
  └─────────────────────────────┘                     └─────────────────────────────┘
        • Sin VPC Peering           • Tráfico 100% privado        • Escala a miles
        • Sin Internet Gateway      • Sin NAT ni Route Tables de VPCs clientes

- **238. What is DNS?:** traduce nombres de dominio legibles por humanos en direcciones IP comprensibles por las máquinas
1. Terminología Fundamental de DNS (DNS Terminologies)
	Domain Registrar (por ejemplo, Amazon Route 53, GoDaddy)
	DNS Records (cómo enrutar el tráfico)
	Zone File (contiene todos los registros DNS de una zona o dominio)
	Name Server (encargado de resolver consultas DNS)
	Root (.) y Top Level Domain (TLD): El punto final representa la raíz del árbol DNS (Root), seguido por el dominio de nivel superior (TLD) como .com, .us, .in, .gov o .org.
	Second Level Domain (SLD): El nombre registrado justo debajo del TLD (por ejemplo, amazon.com, google.com, example.com).
	Sub Domain y FQDN: Los niveles adicionales a la izquierda conforman los subdominios ([www.example.com](https://www.example.com), api.www.example.com), mientras que el conjunto completo desde el host hasta el punto raíz recibe el nombre de FQDN (Fully Qualified Domain Name).
2. ¿Cómo Funciona la Resolución DNS?: 
	Local DNS Server (proveedor de Internet ISP)
	Root DNS Server (Administrado por ICANN) (servidor raíz, responde indicando la dirección IP del servidor de nombres (NS) encargado del TLD)
	TLD DNS Server (Administrado por IANA, rama de ICANN) (responde con la dirección IP del servidor de nombres autoritativo)
	SLD DNS Server (Administrado por el Domain Registrar, ej. Amazon Registrar, Inc.) (dirección IP real del servidor web)
	Respuesta, Caché (TTL) y Conexión (devuelve la IP 9.10.11.12 al navegador (que también la guarda en caché) y el navegador establece conexión directa con el Web Server.)
	
[ ESTRUCTURA JERÁRQUICA DE UNA URL / FQDN ]
  http://   api . www . example . com .
  └──┬──┘   └───┬───┘   └───┬───┘ └┬┘ └► Root
  Protocol  Subdomain      SLD    TLD
            └─────────── FQDN ────────┘

  [ FLUJO DE RESOLUCIÓN DNS (example.com -> 9.10.11.12) ]
                                                    ┌────────────────────────┐
                                          ┌────────►│ 2. Root DNS Server     │
                                          │         │    (ICANN) -> .com NS  │
  ┌──────────────┐  1. example.com? ┌─────┴──────┐  └────────────────────────┘
  │ Web Browser  ├─────────────────►│ Local DNS  │  ┌────────────────────────┐
  │ [Cache/TTL]  │◄─────────────────┤ Server     ├─►│ 3. TLD DNS Server      │
  └──────┬───────┘  5. 9.10.11.12   │[Cache/TTL] │  │    (IANA) -> SLD NS    │
         │                          └─────┬──────┘  └────────────────────────┘
         │ 6. Conexión HTTP               │         ┌────────────────────────┐
         ▼                                └────────►│ 4. SLD DNS Server      │
  ┌──────────────┐                                  │    (Registrar)-> IP    │
  │ Web Server   │                                  └────────────────────────┘
  │(9.10.11.12)  │
  └──────────────┘
  
- **239. Amazon Route 53:** servicio de DNS (Domain Name System) altamente disponible, escalable, completamente administrado y autoritativo (lo que significa que tú como cliente puedes crear y actualizar directamente sus registros DNS), cuyo nombre hace referencia al puerto tradicional 53 utilizado por el protocolo DNS.
1. Estructura y Tipos de Registros DNS (Records & Record Types): Cada registro dentro de Route 53 define **cómo enrutar el tráfico para un dominio** y contiene cinco atributos: 
	Domain/Subdomain Name (ej. example.com), 
	Record Type, 
	Value (ej. 12.34.56.78), 
	Routing Policy (cómo responde Route 53 a las consultas) y 
	TTL (tiempo en segundos que los resolvers DNS almacenan el registro en caché)
Registros Esenciales (Must Know):
	A: Mapea un nombre de host hacia una dirección IPv4.
	AAAA: Mapea un nombre de host hacia una dirección IPv6.
	CNAME: Mapea un nombre de host hacia otro nombre de host (el destino debe ser un dominio que posea un registro A o AAAA). Regla crítica: No se puede crear un registro CNAME para el nodo superior del espacio de nombres DNS (Zone Apex), es decir, no puedes crearlo para example.com, pero sí para [www.example.com](https://www.example.com).
	NS (Name Servers): Define los servidores de nombres autoritativos para la Hosted Zone, controlando cómo se enruta el tráfico del dominio.
	Registros Avanzados Soportados: CAA, DS, MX, NAPTR, PTR, SOA, TXT, SPF y SRV.
2. Hosted Zones: contenedor de registros DNS que define cómo enrutar el tráfico hacia un dominio y sus subdominios.
	Public Hosted Zones (cómo enrutar el tráfico en Internet público hacia recursos como S3)
	Private Hosted Zones (cómo enrutar el tráfico internamente dentro de una o más VPCs utilizando nombres de dominio privados)
	
- **242. Amazon CloudFront:** red de entrega de contenido (CDN - Content Delivery Network) administrada que mejora el rendimiento de lectura y la experiencia del usuario al almacenar el contenido en caché cerca de los usuarios a través de Edge Locations. Ofrece protección contra ataques DDoS y se integra directamente con AWS Shield y AWS WAF.
1. Flujo de Funcionamiento y Orígenes (CloudFront Origins): Cuando un cliente realiza una petición HTTP, esta llega a la CloudFront Edge Location más cercana. Si el archivo está en su Local Cache, se entrega inmediatamente; si no lo está, CloudFront reenvía la solicitud hacia el Origin configurado a través de la red privada de AWS (Private AWS). Los orígenes soportados son: S3 Bucket, VPC Origin, Custom Origin (HTTP)
2. Amazon CloudFront vs. S3 Cross-Region Replication (CRR): CloudFront está optimizado para distribuir contenido estático globalmente mediante caché por TTL, mientras que la replicación entre regiones de S3 sincroniza contenido dinámico en tiempo casi real entre regiones específicas.
	
- **244. Amazon CloudFront - ALB/EC2 as an Origin:** Cuando utilizas instancias Amazon EC2 o balanceadores de carga (ALB / NLB) como origen (Origin) detrás de Amazon CloudFront, existen dos arquitecturas principales según el nivel de exposición de red que requiera tu infraestructura:
1. Enfoque Privado y Moderno: Using VPC Origins (Permite entregar contenido desde aplicaciones alojadas dentro de subredes privadas de una VPC)
2. Enfoque Tradicional: Using Public Network (Cuando no se utiliza un VPC Origin y el tráfico entre las Edge Locations de CloudFront y tu origen viaja a través de la red pública, es indispensable restringir los Security Groups para evitar que los usuarios evadan CloudFront y accedan directamente a tu backend):
	EC2 Instance Directa como Origen: La instancia EC2 debe ser pública (Must be Public), y su Security Group debe permitir tráfico entrante únicamente desde las IPs públicas de las Edge Locations de CloudFront
	Application Load Balancer (ALB) como Origen: El ALB debe ser público (Must be Public) y su Security Group debe permitir únicamente las IPs públicas de las Edge Locations de CloudFront, mientras que las instancias EC2 detrás del ALB pueden ser privadas
	
- **245. Amazon CloudFront - Cache Invalidation:** Cuando actualizas archivos o contenido en el servidor origen (backend origin, como un bucket de S3 o un servidor HTTP) detrás de Amazon CloudFront, la red de entrega de contenido no detecta automáticamente ese cambio de forma inmediata: por defecto, las Edge Locations seguirán entregando la versión antigua almacenada en su caché hasta que expire su tiempo de vida (TTL - Time To Live).
Funcionamiento de CloudFront Cache Invalidations: 
	Actualización Forzada (Bypassing TTL) -> se ejecuta una CloudFront Invalidation para actualizar contenido
	Alcance Global en Edge Locations -> si se da lo anterior, CloudFront propaga la orden hacia todas las Edge Locations del mundo, eliminando esos objetos de sus cachés locales para que la próxima petición de un usuario
	Granularidad mediante Rutas y Comodines -> Puedes invalidar archivos individuales específicos (como /index.html), rutas o directorios completos mediante comodines (como /images/*) o la totalidad de los archivos cacheados en la distribución utilizando *.
