## Sección 10 - Security, Identity, and Compliance 🚀



### 🔑 Conceptos Clave Dominados:
- **207. Intro: Security, Identity, and Compliance:** 
- **208. Principle of Least Privilege:** establece que toda identidad o carga de trabajo debe recibir exclusivamente los permisos indispensables para cumplir su función. 
Ciclo de Implementación y Herramientas: Permisos Amplios en Desarrollo. Restricción Granular (Lock Down). Automatización con IAM Access Analyzer (inspeccionar los registros de actividad real y generar automáticamente políticas de mínimo privilegio).

- **209. Data Masking and Anonymization:** protegen la Información Personal Identificable (PII) y otros datos confidenciales durante su almacenamiento, transformación o consulta en plataformas analíticas.
1. Enmascaramiento de Datos (Data Masking): Ofuscación de Valores (ejm * * * * - * * * * - * * * * -1234). Soporte Nativo en AWS (AWS Glue DataBrew, Amazon Redshift)
2. Técnicas de Anonimización (Anonymization Techniques): Replace with random, Shuffle (Barajado), Encrypt (Cifrado) determinística (un valor resulta siendo el mismo valor encriptado) y probabilística (un valor puede resultar varios encriptados con valor distinto), Hashing (ejm SHA-256), Minimización / Eliminación (eliminar el campo sensibile o no importarlo desde el origen)

- **210. Key Salting:** consiste en añadir (al inicio o al final) una cadena de caracteres aleatoria conocida como salt (sal) a un dato sensible justo antes de aplicarle una función de hashing.
1. Propósito y Defensa Criptográfica: Prevención de Ataques con Rainbow Tables, Unicidad de Hashes para Datos Idénticos.
2. Mejores Prácticas de Implementación: Entropía Criptográfica (generadores de valores aleatorios), Unicidad por Usuario (salt único a cada usuario), Rotación Periódica (rotar los salts periódicamente), Orden de Operaciones (aplicar el salt y realizar el hashing antes de almacenar el dato en la base de datos).

- **211. Preventing Backups or Replication to Disallowed AWS Regions:** aborda cómo evitar que backups o replicas transfieran información hacia regiones de AWS no autorizadas por normativas de cumplimiento (compliance).
Mecanismos de Prevención y Monitoreo en AWS: Service Control Policies (SCPs) en AWS Organizations (bloquear llamadas API en regiones prohibidas), Políticas IAM y S3 Bucket Policies (restringen qué regiones están permitidas mediante claves de condición globales), Configuración Cuidadosa de Bases de Datos y Data Warehouses (auditar destinos de respaldos automáticos, snapshots y réplicas de lectura), Monitoreo y Alarmas (AWS CloudTrail para registrar todas las llamadas API relacionadas con copias o transferencias y Amazon CloudWatch para disparar alarmas inmediatas ante intentos de envío hacia regiones no permitidas).

- **212. IAM Introduction: Users, Groups, Policies:** servicio global que permite gestionar de forma centralizada las identidades y el control de acceso seguro hacia todos los servicios y recursos de AWS.
1. Cuenta Root, Usuarios y Grupos (Users & Groups): Root Account (Cuenta Raíz) (Se crea por defecto al abrir una cuenta de AWS, nunca debe utilizarse para tareas cotidianas ni compartirse), IAM Users (Usuarios) (personas o aplicaciones que requieren credenciales propias para interactuar con AWS), IAM Groups (Grupos) (permisos para conjuntos de usuarios, los grupos solo pueden contener usuarios, usuario no está obligado a pertenecer a un grupo, un mismo usuario puede pertenecer a múltiples grupos).
2. Permisos y Políticas JSON (IAM Permissions & Policies): Definición mediante JSON, Aplicación del Principio de Mínimo Privilegio (Least Privilege Principle).

- **215. IAM Policies:** definen los permisos dentro de AWS, en formato JSON. 
1. Herencia de Políticas (IAM Policies Inheritance): Heredabilidad por Grupo, Intersección de Múltiples Grupos, Políticas Directas (Inline Policies).
2. Estructura Interna de una Política (IAM Policies Structure): **Elementos de Nivel Superior** (Version, siempre se debe incluir "2012-10-17"; Id; Statement, compuesto por una o más declaraciones individuales), **Elementos dentro de cada Statement** (Sid; Effect, permite o deniega el acceso; Principal, la cuenta, usuario o rol al que aplica la política; Action, Lista de acciones; Resource, Lista de recursos específicos; Condition, establece condiciones bajo las cuales la política entra en vigor).

- **217. IAM MFA:** la protección de las credenciales de acceso se fundamenta en dos mecanismos complementarios: las Políticas de Contraseñas (Password Policies), que fortalecen la complejidad y rotación de las claves, y la Autenticación Multifactor (Multi-Factor Authentication - MFA), que añade una segunda capa de verificación física o virtual.
1. Política de Contraseñas (IAM Password Policy): Longitud y Complejidad, Gestión y Ciclo de Vida.
2. Autenticación Multifactor (MFA) y Dispositivos Soportados: combina algo que sabes (tu contraseña) con algo que posees (un dispositivo de seguridad). 4 MFA: Virtual MFA Device, Universal 2nd Factor (U2F) Security Key, Hardware Key Fob MFA Device, Hardware Key Fob MFA Device para AWS GovCloud (US).

- **219. IAM Roles:** otorgar permisos temporales y delegados a servicios de AWS para que puedan ejecutar acciones sobre otros recursos de la nube en tu nombre.
1. Funcionamiento de los Roles para Servicios (IAM Roles for Services): Delegación Segura, Roles Más Comunes en AWS (EC2 Instance Roles, Lambda Function Roles, Roles for CloudFormation)

- **221. Encryption 101:** protege la confidencialidad de los datos tanto mientras viajan por la red como cuando permanecen almacenados en disco.
Encryption in Flight (TLS / SSL): Los datos se cifran en el cliente antes de ser enviados por la red y se descifran al llegar al servidor destino. Se apoya en certificados TLS (como en el protocolo HTTPS).
Server-side Encryption at Rest: El cliente envía el objeto por un canal seguro (HTTPS) y es el servidor (por ejemplo, Amazon S3) quien cifra los datos utilizando un Data key, almacenándolos cifrados en disco; cuando un usuario autorizado solicita el archivo, el servidor lo descifra antes de enviarlo de vuelta.
Client-side Encryption: El cliente cifra los datos localmente con su propia clave antes de subirlos a cualquier servicio de almacenamiento. El servidor jamás descifra los datos; únicamente el cliente emisor u otro cliente receptor autorizado con la clave correspondiente puede descifrar el contenido al descargarlo. 

- **222. AWS KMS:** servicio administrado central de AWS encargado de crear, gestionar y controlar el uso de claves criptográficas en casi todos los servicios de la nube (EBS, S3, RDS, SSM, DynamoDB, entre otros). integrado con IAM para la autorización y con AWS CloudTrail para auditar cada llamada. 
1. Tipos de Claves Criptográficas y Propiedad: **Por Algoritmo** (Simétricas (única clave para cifrar y descifrar, usado por todos los servicios de AWS integrados con KMS) vs. Asimétricas (clave pública y clave privada, util para usuarios externos fuera de AWS cifren datos sin tener acceso a la API de KMS)), **Por Modelo de Gestión, Costo y Rotación** (AWS Owned Keys, AWS Managed Key, Customer Managed Keys (CMK), Customer Managed Keys importadas).
2. KMS Key Policies y Operaciones Entre Regiones/Cuentas: KMS Key Policies (Funcionan de manera similar a las S3 Bucket Policies, pero con una diferencia crítica: no es posible controlar el acceso a una clave KMS sin una Key Policy), Copia de Snapshots entre Regiones (Cross-Region) (volver a cifrar el snapshot con una clave válida en la región de destino), Copia de Snapshots entre Cuentas (Cross-Account) (1.Crear el snapshot cifrado con tu propia CMK, 2.KMS Key Policy para darle autorización a la cuenta destino, 3. Compartir el snapshot cifrado,  4. En la cuenta destino crear una copia del snapshot cifrándola con una CMK propia de esa cuenta, 5. Crear el volumen EBS).

- **224. Amazon Macie:** servicio de seguridad y privacidad de datos completamente administrado que emplea Machine Learning y pattern matching para descubrir, clasificar y proteger datos confidenciales almacenados en AWS.
Detección Automatizada de PII: ayuda a descubrir datos como números de tarjetas de crédito, documentos de identidad, claves privadas o datos financieros.
Notificación y Respuesta Automatizada: una vez descubierto, notifica a Amazon EventBridge y este podría estar integrado con otro servicio, para tomar acciones.

- **225. AWS Secrets Manager:** almacenar, gestionar y rotar de forma segura credenciales confidenciales (como contraseñas de bases de datos, claves de API y tokens), evitando tener que codificarlas en texto plano dentro de las aplicaciones.
1. Capacidades Principales e Integración con Bases de Datos: Rotación Automática de Secretos, Generación mediante AWS Lambda, Integración Nativa con Amazon RDS, Cifrado con AWS KMS.
2. Secretos Multi-Región (Multi-Region Secrets): Replicación entre Regiones, Sincronización y Promoción, Casos de Uso (aplicaciones multi-región, estrategias de recuperación ante desastres y bases de datos distribuidas en varias regiones).

- **227. AWS WAF:** proteger aplicaciones web y APIs frente a vulnerabilidades y ataques comunes operando exclusivamente en la Capa 7 (HTTP)
1. Servicios Soportados y Alcance: se puede asociar directamente a Application Load Balancer (ALB), Amazon API Gateway, Amazon CloudFront, AWS AppSync GraphQL API y Amazon Cognito User Pool. Web ACLson recursos regionales, con la única excepción de Amazon CloudFront, donde la Web ACL es global.
2. Reglas de Web ACL (Web Access Control List) y Rule Groups: IP Set (bloquear o permitir hasta 10,000 direcciones IP por conjunto), Inspección de HTTP headers, HTTP body y URI (para proteger contra SQL Injection y Cross-Site Scripting (XSS)), Restricciones de Tamaño y Geolocalización (Permite filtrar peticiones), Rate-based Rules (mitigar ataques de denegación de servicio distribuido (DDoS)).
3. Patrón de IP Fija con Balanceador de Carga y WAF: Dado que AWS WAF opera en Capa 7, no soporta NLB - Capa 4. Cuando una arquitectura requiere simultáneamente direcciones IP estáticas (fijas) y protección con AWS WAF, la solución consiste en colocar AWS Global Accelerator (que proporciona IPs fijas Anycast) delante de un Application Load Balancer (ALB) que tenga adjunta la Web ACL de AWS WAF en la misma región.

- **228. AWS Shield:** protección contra ataques DDoS (Distributed Denial of Service), Capa 3/4.
1. Niveles de Protección de AWS Shield: AWS Shield Standard (Servicio gratuito), AWS Shield Advanced (protege contra ataques DDoS mucho más sofisticados, acceso 24/7 al equipo de respuesta DDoS, protección financiera, crea, evalúa y despliega automáticamente reglas en AWS WAF para bloquear ataques dirigidos a la capa HTTP)

- **229. AWS Services Security Deep Dive - Part 1:** cada servicio de datos, mensajería, almacenamiento e IoT implementa su propia combinación de cifrado en tránsito, cifrado en reposo (KMS), políticas de control de acceso y aislamiento de red mediante VPC Endpoints:

[ CONECTIVIDAD PRIVADA (VPC ENDPOINTS) ]
  ├── Gateway Endpoints (Solo 2 servicios) ──► Amazon S3  |  Amazon DynamoDB
  └── Interface Endpoints (PrivateLink)    ──► Kinesis    |  Amazon SQS

  [ CAPAS DE SEGURIDAD POR SERVICIO ]
  ┌──────────────────┬─────────────────────────────┬───────────────────────────────┐
  │ Servicio         │ Cifrado (Tránsito / Reposo) │ Control de Acceso / Extra     │
  ├──────────────────┼─────────────────────────────┼───────────────────────────────┤
  │ Kinesis          │ HTTPS / KMS (Client manual) │ IAM Roles + KCL en DynamoDB   │
  │ SQS              │ HTTPS / KMS (Client manual) │ IAM Policy + Queue Policy     │
  │ AWS IoT          │ TLS Mutuo (X.509)           │ IoT Policy (Revocable) + IAM  │
  │ S3               │ HTTPS / SSE-(S3/KMS/C)      │ Bucket Policy, MFA Delete,WORM│
  │ DynamoDB         │ TLS / KMS (Owned/AWS/CMK)   │ IAM (Tablas, API, DAX, Streams│
  │ RDS              │ SSL / KMS (+ TDE SQL/Oracle)│ VPC, SG, IAM Auth + DB Users  │
  └──────────────────┴─────────────────────────────┴───────────────────────────────┘

- **230. AWS Services Security Deep Dive - Part 2:** revisamos cómo se protegen las bases de datos nativas de alto rendimiento (Amazon Aurora), el cómputo serverless orientado a eventos (AWS Lambda) y los flujos de integración y catalogación ETL (AWS Glue).

  ┌───────────────────────────────────────────────────────────────────────────┐
  │                 CAPAS DE SEGURIDAD POR SERVICIO (PARTE 2)                 │
  ├──────────────────┬─────────────────────────────┬──────────────────────────┤
  │ Servicio         │ Cifrado (Tránsito / Reposo) │ Control y Red            │
  ├──────────────────┼─────────────────────────────┼──────────────────────────┤
  │ Amazon Aurora    │ SSL / AWS KMS               │ VPC + Security Groups    │
  │                  │                             │ IAM Auth (MySQL/Postgres)│
  │                  │                             │ + Permisos internos BD   │
  ├──────────────────┼─────────────────────────────┼──────────────────────────┤
  │ AWS Lambda       │ KMS (Secretos/Env Vars)     │ IAM Execution Role       │
  │                  │ + SSM Parameter Store       │ Sources/Targets + Logs   │
  │                  │                             │ Despliegue en VPC        │
  ├──────────────────┼─────────────────────────────┼──────────────────────────┤
  │ AWS Glue         │ JDBC solo vía SSL           │ IAM Policies             │
  │                  │ KMS (Data Catalog + Claves) │ Security Configs:        │
  │                  │                             │ • S3 (SSE-S3 / SSE-KMS)  │
  │                  │                             │ • CloudWatch Encryption  │
  │                  │                             │ • Job Bookmark Encryption│
  └──────────────────┴─────────────────────────────┴──────────────────────────┘

- **231. AWS Services Security Deep Dive - Part 3:** revisamos cómo se protegen los motores de procesamiento distribuido Big Data, búsqueda analítica, almacenamiento de datos empresariales, consultas serverless y visualización BI.

  ┌───────────────────┬─────────────────────────────┬─────────────────────────────────────┐
  │ Servicio AWS      │ Cifrado (Tránsito / Reposo) │ Identidad, Red y Control Granular   │
  ├───────────────────┼─────────────────────────────┼─────────────────────────────────────┤
  │ Amazon EMR        │ TLS (Nodos / EMRFS)         │ EC2 Key Pair + IAM Roles (S3/Hive)  │
  │                   │ S3: SSE-S3/KMS/Client-Side  │ 2 Security Groups (Master vs Nodes) │
  │                   │ Disk: HDFS, NVMe, EBS(KMS), │ Kerberos (AD) + Apache Ranger (RBAC)│
  │                   │ LUKS (No funciona en root)  │                                     │
  ├───────────────────┼─────────────────────────────┼─────────────────────────────────────┤
  │ OpenSearch        │ HTTPS (TLS) / AWS KMS       │ VPC + OpenSearch Policy             │
  │                   │                             │ IAM o Cognito (SAML / Active Dir.)  │
  ├───────────────────┼─────────────────────────────┼─────────────────────────────────────┤
  │ Amazon Redshift   │ JDBC con SSL / KMS o HSM    │ VPC + Cluster Security Groups       │
  │                   │ Soporta S3 SSE              │ IAM Roles en comandos COPY / UNLOAD │
  ├───────────────────┼─────────────────────────────┼─────────────────────────────────────┤
  │ Amazon Athena     │ TLS (Athena-S3-JDBC)        │ IAM + S3 Bucket Policies / ACLs     │
  │                   │ SSE-S3, SSE-KMS, CSE-KMS    │ Control granular con Glue Catalog   │
  ├───────────────────┼─────────────────────────────┼─────────────────────────────────────┤
  │ Amazon QuickSight │ Cifrado en reposo y SPICE   │ Standard: IAM / Email               │
  │                   │                             │ Enterprise: AD, Federated, MFA      │
  │                   │                             │ Row-Level & Column-Level Security   │
  └───────────────────┴─────────────────────────────┴─────────────────────────────────────┘











