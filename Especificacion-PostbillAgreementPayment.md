# Tabla de Contenido
 
- [Introducción](#introducción)
  - [Información General](#información-general)
 
- [Descripción del Servicio](#descripción-del-servicio)
  - [Diagrama de Integración](#diagrama-de-integración)
  - [Diagrama de Secuencia](#diagrama-de-secuencia)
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
 
| Nombre Servicio  | SrvOverdraftLine_CreateOverdraftLine |
|---|---|
| Nombre Técnico | SrvCreateOverdraftLineFlexcube<br>SrvCreateOverdraftLineSoap_Fcd |
| Operaciones del Servicio | CreateOverdraftLine  |
| Contexto del Servicio | prodschnsmngt/SSL/CreateOverdraftLine |
| Proyecto  | Lineas de Sobregiro |
| Consumidor (Frontend)  | Sofia |
| Proveedor (Backend) | Flexcube  |
| Contiene Reverso Manual | No  |
| Contiene Reverso Automático | No |
| Contiene Orquestaciones | No |
| Tiene más de un componente simple | No |
 
## Descripción del Servicio
 
Servicio encargado de la creación de linea de sobre giro desde el canal Sofia
 
### Diagrama de Arquitectura
 
```mermaid
architecture-beta
 
   
    group banco_popular(cloud)[BANCO POPULAR]
    group backends(cloud)[Backend] in banco_popular
    group canal(cloud)[Canal] in banco_popular
    group seguridad_front(internet)[Seguridad Front] in banco_popular
    group integracion(server)[Integracion y Auditoria] in banco_popular
    service canal1(server)[Sofia] in canal
    service dp_front(internet)[Datapower Front] in seguridad_front
    service bus(server)[ESB] in integracion
    service auditoria(database)[BD Auditoria] in integracion
    service wsrr(disk)[WSRR] in integracion
    service backend1(cloud)[Flexcube] in backends
 
    canal1:R --> L:dp_front
    dp_front:B --> T:bus
    bus:L --> R:auditoria
    bus:B --> T:wsrr
    bus:R --> L:backend1
```
 
### Diagrama de Secuencia
 
```mermaid
sequenceDiagram
    title Secuencia de integración - Sofia > BUS > Flexcube
 
    actor Sofia
    participant Dp as Datapower
    participant Bus as ESB
    participant B1 as Flexcube
 
    Sofia->>Dp: Request
    Dp->>Bus: Request
    Bus->>B1: Request
    B1-->>Bus: Response
    Bus-->>Dp: Response
    Dp-->>Sofia: Response
```
 
### Diagrama de Componentes
 
```mermaid
graph LR
    Client[Sofia]
    Server[Datapower]
    Client -->| HTTPS/Soap | Server
    Server -->|SSL| SrvCreateOverdraftLineSoap_Fcd
    SrvCreateOverdraftLineSoap_Fcd -->|MQ| App1[SrvCreateOverdraftLineFlexcube]
    App1 -->|JMS| Flexcube
 
    subgraph ESB
        SrvCreateOverdraftLineSoap_Fcd
        App1
    end
```
 
### Descripcion del Diagrama de interaccion de Componentes
 
| Tipo  | Nombre | Descripcion |
|---|---|---|
| Fachada | SrvCreateOverdraftLineSoap_Fcd | Encarga de exponer la Servicio que permite la creación de linea de sobre giro desde el canal Sofia |
| Atomico | SrvCreateOverdraftLineFlexcube | Encarga de la logica y comunicacion con Flexcube |
 
 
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
| Código  | Severidad | Descripción  |
|:-------------:|:-------------:|-------------|
| 0     | info     | Transacción Exitosa |
| 100      | error     | No es posible procesar la transacción. Comuniquese con la entidad |
 
### Códigos HTTP de respuesta
| Código  | Descripción  |
|:-------------:|-------------|
| 200     | Transacción Exitosa |
| 500      | Error interno en el servidor |