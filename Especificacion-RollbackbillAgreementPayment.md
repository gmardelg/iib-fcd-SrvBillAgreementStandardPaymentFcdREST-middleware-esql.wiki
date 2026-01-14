# Tabla de Contenido

- [Introducción](#introducción)

  - [Información General](#información-general)

- [Descripción del Servicio](#descripción-del-servicio)

  - [Diagrama de Integración](#diagrama-de-integración)
  - [Diagrama de Secuencia](#diagrama-de-secuencia)
  - [Diagrama de Secuencia Reverso](#diagrama-de-secuencia-reverso)
  - [Diagrama de Componentes](#diagrama-de-componentes)
  - [Descripcion del Diagrama de interaccion de Componentes](#descripcion-del-diagrama-de-interaccion-de-componentes)

- [Especificación Detallada del Servicio](#especificación-detalada-del-servicio)
  - [Descripción Mensaje de Entrada](#descripción-mensaje-de-entrada)
  - [Ejemplo Mensaje de Entrada](#ejemplo-mensaje-de-entrada)
  - [Descripción Mensaje de Salida](#descripción-mensaje-de-salida)
  - [Ejemplo Mensaje de Respuesta Exitosa](#ejemplo-mensaje-de-respuesta-exitosa)
  - [Ejemplo Mensaje de Respuesta Error de Negocio](#ejemplo-mensaje-de-respuesta-error-de-negocio)
  - [Códigos IFX de respuesta y error](#códigos-ifx-de-respuesta-y-error)

## Introducción

### Información General

| Nombre Servicio                   | BillAgreementStandardPayment                                                               |
| :-------------------------------- | :----------------------------------------------------------------------------------------- |
| Nombre Técnico                    | SrvBillAgreementStandardPaymentFcdREST <br>  SrvReverseUPTransactionStandard <br> SrvBillAgreementStandardRollbackREST <br> SrvBillAgreementStandardPaymentOrqREST |
| Operaciones del Servicio          | RollbackbillAgreementPayment |
| Contexto del Servicio             | /agreementsManagement/v1/Payments/Bill/Rollback |
| Proyecto                          | WS propio Tipo Rest |
| Consumidor (Frontend)             | Sofia |
| Proveedor (Backend)               | Convenio - Flexcube |
| Contiene Reverso Manual           | Si |
| Contiene Reverso Automático       | No |
| Contiene Orquestaciones           | Si |
| Tiene más de un componente simple | Si |

## Descripción del Servicio

Servicio diseñado para reversar el pago o notificación de conceptos asociados a un convenio. El método ``POST /Rollback`` debita la notificación de un recaudo desde el canal de oficinas (Sofia).

### Diagrama de Arquitectura

```mermaid
architecture-beta
    group canal(cloud)[Canal]
    group banco_popular(cloud)[BANCO POPULAR]
    group backends(cloud)[Backends]
    group seguridad_front(internet)[Seguridad Front] in banco_popular
    group seguridad_back(internet)[Seguridad Backend] in banco_popular
    group integracion(server)[Integracion y Auditoria] in banco_popular
    
    service canal1(server)[SOFIA] in canal
    service dp_front(internet)[Datapower Front] in seguridad_front
    service dp_back(internet)[Datapower Legacy] in seguridad_back
    service bus(server)[ESB] in integracion
    service auditoria(database)[DB Auditoria] in integracion
    service wsrr(disk)[WSRR] in integracion
    service backend1(cloud)[Flexcube] in backends
    service backend2(cloud)[Convenio] in backends

    canal1:R --> L:dp_front
    dp_front:R --> T:bus
    bus:L --> T:auditoria
    bus:B --> T:wsrr
    bus:R --> L:backend1
    bus:R --> L:dp_back
    dp_back:R --> L:backend2
```

### Diagrama de Secuencia

```mermaid
---
config:
  theme: redux
  look: neo
---
sequenceDiagram
title Secuencia de integración Ws - Propio método POST /Rollback

  actor Sofia as Sofia
  participant DP1 as Datapower Int
  participant Bus as ESB
  participant DP2 as Datapower Ext
  participant B2 as Convenio
  participant B1 as Flexcube

  Sofia ->> DP1: Request
  DP1 ->> Bus: RollbackbillAgreementPayment
  Bus ->> DP2: Reversar notificación
  DP2 ->> B2:Request Metodo POST/Rollback
  B2 -->> DP2: Response
  DP2 -->> Bus: Response

  alt
    Bus ->> B1: ReverseUPTransaction
    B1 -->> Bus:  Response
    Bus -->> DP1: Response
    DP1 -->> Sofia: Response
   Note over Sofia, B1: IF Reverso es exitoso para el convenio 
 else 
    Bus -->> DP1: Response
    DP1 -->> Sofia: Response
    Note over Sofia, B1: ELSE Retorna respuesta de error del  convenio 
 end
```

### Diagrama de Componentes

```mermaid
---
config:
  theme: redux
  look: neo
---
graph LR
    FC[FlexCube]
    Client[Sofia]
    Server[Datapower]
    App_1[SrvBillAgreementStandardRollbackREST]
    App_2[SrvReverseUPTransactionStandard] 
    orch[SrvBillAgreementStandardPaymentOrqREST]
    App_Fc[SrvBillAgreementStandardPaymentFcdREST]

    Client -->|HTTPS/REST| Server
    Server -->|Request| App_Fc
    App_Fc -->|MQ| orch
    orch -->|MQ| App_1
    orch -->|MQ| App_2
    App_1 -->|Request/response|Datapower
    App_2 -->|Request/response| FC
    Datapower -->|Request/response|Convenio

    subgraph ESB
       orch
       App_1
       App_2
       App_Fc
    end
```

### Descripcion del Diagrama de interaccion de Componentes

| Tipo | Nombre| Descripcion|
| ---- | ----- | ---------- |
| Fachada | SrvBillAgreementStandardPaymentFcdREST |Aplicación para exponer la funcionalidad.|
| Atómico | SrvBillAgreementStandardPaymentOrqREST | Servicio responsable de la lógica de orquestación. |
| Atómico | SrvReverseUPTransactionStandard | Aplicación específica para reversar la notificación a FlexCube. |
| Atómico | SrvBillAgreementStandardRollbackREST | Aplicación específica para reversar la notificación al convenio. |

## Especificación Detallada del Servicio

### Descripción Mensaje de Entrada

Para servicios Rest validar el contrato del servicio [RollbackbillAgreementPayment.yaml](https://github.com/BancoPopular/iib-fcd-SrvBillAgreementStandardPaymentFcdREST-middleware-esql/tree/develop/Resource/Contract/RollbackbillAgreementPayment.yaml).

### Ejemplo Mensaje de Entrada

```
{
    "trace": {
        "X-RqUID": "1760041704426",
        "X-ClientDt": "2025-10-10T15:28:24Z",
        "X-GovIssueIdentType": "CC",
        "X-Version": "1.0",
        "X-BranchName": "W010956GZQ27",
        "X-IPAddr": "192.10.20.123",
        "X-KeyAcctId": "2"
    },
    "InvoiceInfo": {
        "Amt": 264500,
        "AgrmId": "AGRM001",
        "SvcId": "SVC1"
    },
    "CustId": {
        "CustIdentType": "CC",
        "CustIdentNum": "79845117"
    },
    "PersonInfo": {
        "FirstName": "Juan",
        "LastName": "Pérez"
    }
}
```

### Descripción Mensaje de Salida

Para servicios Rest validar el contrato del servicio [RollbackbillAgreementPayment.yaml](https://github.com/BancoPopular/iib-fcd-SrvBillAgreementStandardPaymentFcdREST-middleware-esql/tree/develop/Resource/Contract/RollbackbillAgreementPayment.yaml).

### Ejemplo Mensaje de Respuesta Exitosa

```
{
    "TransactionId": "TXN20250115001",
    "Status": "SUCCESS",
    "Message": "Reverso procesado exitosamente",
    "RollbackAmount": 264500.0,
    "ProcessedDateTime": "2025-01-15T10:35:00Z"
}
```

### Ejemplo Mensaje de Respuesta Error de Negocio

```
{
    "TransactionId": "TXN20250115002",
    "Status": "ERROR",
    "Message": "No es posible procesar la transacción",
    "RollbackAmount": 0.0,
    "ProcessedDateTime": "2025-01-15T10:36:00Z"
}
```

### Códigos IFX de respuesta y error

| Código | Severidad | Descripción                                                       |
| :----: | :-------: | ----------------------------------------------------------------- |
|   0    |   Info    | Transacción Exitosa                                               |
|  100   |   Error   | No es posible procesar la transacción. Comuniquese con la entidad |
|  300   |   Error   | No es posible procesar la transacción - Problemas técnicos. Por favor intente más tarde |

### Códigos HTTP de respuesta

| Código | Descripción                            |
| :----: | -------------------------------------- |
|  201   | Transacción Exitosa                    |
|  206   | Se generó un error de negocio          |
|  400   | Petición incorrecta                    |
|  408   | Timeout del backend                    |
|  412   | RqUID requerido                        |
|  420   | Error en el backend                    |
|  500   | Error interno en el servidor           |
|  508   | Timeout                                |
