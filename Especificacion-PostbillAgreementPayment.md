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
| Nombre Técnico                    | SrvBillAgreementStandardPaymentFcdREST <br> SrvCreateMMCollectionStandard <br> SrvReverseUPTransactionStandard <br> SrvBillAgreementStandardPaymentREST <br>  SrvBillAgreementStandardPaymentOrqREST |
| Operaciones del Servicio          | PostbillAgreementPayment |
| Contexto del Servicio             | /agreementsManagement/v1/Payments/Agreement/Notify |
| Proyecto                          | WS propio Tipo Rest |
| Consumidor (Frontend)             | Sofia |
| Proveedor (Backend)               | Convenio - Flexcube |
| Contiene Reverso Manual           | No |
| Contiene Reverso Automático       | Si |
| Contiene Orquestaciones           | Si |
| Tiene más de un componente simple | Si |

## Descripción del Servicio

Servicio diseñado para notificar el pago de conceptos asociados a un convenio. El método ``POST /Notify`` habilita el recaudo desde el canal de oficinas a nivel nacional (Sofia), por medio de la lectura del código de barras.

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
title Secuencia de integración Ws - Propio método POST /Notify

  actor Sofia as Sofia
  participant DP1 as Datapower Int
  participant Bus as ESB
  participant DP2 as Datapower Ext
  participant B1 as Flexcube
  participant B2 as Convenio

  Sofia ->> DP1: Request
  DP1 ->> Bus: PostbillAgreementPayment
  Bus ->> B1: CreateMMCollection
  B1 -->> Bus: Response

  alt
    Bus ->> DP2: Notificar al convenio
    DP2 ->> B2:  Request Metodo POST /Notify
    B2 -->> DP2: Response convenio
    DP2 -->> Bus: Response
   Note over Bus,B2: Abono exitoso en Flexcube
 else 
    Bus ->> B1: ReverseUPTransaction
    B1 -->> Bus: Response
        Note over Bus,B2: Error Abono no exitoso en Flexcube o convenio
 end
  
  Bus -->> DP1: Response
  DP1 -->> Sofia: Respons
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
    App_1[SrvCreateMMCollectionStandard]
    App_2[SrvReverseUPTransactionStandard]
    App_3[SrvBillAgreementStandardPaymentREST] 
    orch[SrvBillAgreementStandardPaymentOrqREST]
    App_Fc[SrvBillAgreementStandardPaymentFcdREST]

    Client -->|HTTPS/REST| Server
    Server -->|Request| App_Fc
    App_Fc -->|MQ| orch
    orch -->|MQ| App_1
    orch -->|MQ| App_2
    orch -->|MQ| App_3
    App_1 -->|Request/response|FC
    App_2 -->|Request/response|FC
    App_3 -->|Request/response|Datapower
    Datapower -->|Request/response|Convenio
    
    subgraph ESB
       orch
       App_1
       App_2
       App_3
       App_Fc
    end
```

### Descripcion del Diagrama de interaccion de Componentes

| Tipo | Nombre| Descripcion|
| ---- | ----- | ---------- |
| Fachada | SrvBillAgreementStandardPaymentFcdREST |Aplicación para exponer la funcionalidad.|
| Atómico | SrvBillAgreementStandardPaymentOrqREST | Servicio responsable de la lógica de orquestación. |
| Atómico | SrvCreateMMCollectionStandard | Aplicación específica para notificar a FlexCube. |
| Atómico | SrvReverseUPTransactionStandard | Aplicación específica para reversar la notificación a FlexCube. |
| Atómico | SrvBillAgreementStandardPaymentREST | Aplicación específica para notificar al convenio. |

## Especificación Detallada del Servicio

### Descripción Mensaje de Entrada

Para servicios Rest validar el contrato del servicio [PostbillAgreementPayment.yaml](https://github.com/BancoPopular/iib-fcd-SrvBillAgreementStandardPaymentFcdREST-middleware-esql/tree/develop/Resource/Contract/PostbillAgreementPayment.yaml).

### Ejemplo Mensaje de Entrada

```
POST <https://10.200.157.5:7859/agreementsManagement/v1/Payments/Agreement/Notify HTTP/1.1>
Accept-Encoding: gzip,deflate
Content-Type: application/json;charset=UTF-8
Content-Length: 1672
Host: 10.200.157.5:7859
Connection: Keep-Alive
User-Agent: Apache-HttpClient/4.5.5 (Java/15)

{
    "trace": {
        "X-RqUID": "1760032602754",
        "X-Channel": "CANALES",
        "X-CompanyId": "0002",
        "X-GovIssueIdentType": "CC",
        "X-IdentSerialNum": "79845117",
        "X-Version": "1.0",
        "X-BankIdType": "002",
        "X-BankId": "002",
        "X-BranchId": "040",
        "X-BranchName": "W010956GZQ27",
        "X-IPAddr": "192.10.20.123",
        "X-KeyAcctId": "2",
        "X-NextDay": "2025-10-10T12:56:42"
    },
    "Period": "2025-10-10T12:56:42",
    "InvoiceInfo": {
        "AgrmId": "3356",
        "SvcId": "RB00",
        "InvoiceNum": "202500105",
        "Amt": 264500,
        "CodeIAC": "7709998086715",
        "ExpDt": "2025-01-24",
        "PmtType": "EF",
        "ChType": "BPOP"
    },
    "PmtReferences": [
        {
            "Reference1": "202500105",
            "Reference2": "Prueba2",
            "Reference3": "Prueba3",
            "Reference4": "Prueba4",
            "Reference5": "Prueba5"
        }
    ],
    "CustId": {
        "CustIdentType": "1",
        "CustIdentNum": "106246212"
    },
    "PersonInfo": {
        "CustId": {
            "CustIdentType": "1",
            "CustIdentNum": "106246212"
        },
        "CustName": {
            "FirstName": "Andres",
            "MiddleName": "Felipe",
            "LastName": "Arias",
            "SecondLastName": "Gonzalez"
        },
        "Addr1": "Car. 3#12-28",
        "Desc": "Cuenta de nomina"
    },
    "AdditionalData": {
        "CustId": {
            "CustIdentType": "0",
            "CustIdentNum": "139712658713"
        },
        "CustName": {
            "Names": "Empresa",
            "Surnames": "Empresa"
        },
        "Addr1": "Car. 3A#17-28"
    }
}
```

### Descripción Mensaje de Salida

Para servicios Rest validar el contrato del servicio [PostbillAgreementPayment.yaml](https://github.com/BancoPopular/iib-fcd-SrvBillAgreementStandardPaymentFcdREST-middleware-esql/tree/develop/Resource/Contract/PostbillAgreementPayment.yaml).

### Ejemplo Mensaje de Respuesta Exitosa

```
X-Original-HTTP-Status-Code: 201
Server: Apache-Coyote/1.1
X-ApprovalId: 2025-690936
X-RqUID: 1760032602754
#status#: HTTP/1.1 201 Created
Content-Length: 227
Date: Thu, 09 Oct 2025 17:56:49 GMT
Content-Type: application/json; charset=utf-8

{
    "MsgRsHdr": {
        "Status": {
            "StatusCode": "0",
            "Severity": "Info",
            "StatusDesc": "Transacción Exitosa",
            "AdditionalStatus": {
                "ServerStatusCode": "0",
                "Severity": "Info",
                "StatusDesc": "Transacción Exitosa"
            },
            "EndDt": "2025-10-09T12:56:49:14"
        }
    }
}
```

### Ejemplo Mensaje de Respuesta Error de Negocio

```
X-Original-HTTP-Status-Code: 206
Server: Apache-Coyote/1.1
X-ApprovalId: 0
X-RqUID: 1760036361858
#status#: HTTP/1.1 206 Partial Content
Content-Length: 277
Date: Thu, 09 Oct 2025 18:59:29 GMT
Content-Type: application/json; charset=utf-8

{
    "MsgRsHdr": {
        "Status": {
            "StatusCode": "100",
            "Severity": "Error",
            "StatusDesc": "No es posible procesar la transacción Comuníquese con la Entidad.",
            "AdditionalStatus": {
                "ServerStatusCode": "100",
                "Severity": "Error",
                "StatusDesc": "Factura ya pagada"
            },
            "EndDt": "2025-10-09T13:59:28:81"
        }
    }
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
