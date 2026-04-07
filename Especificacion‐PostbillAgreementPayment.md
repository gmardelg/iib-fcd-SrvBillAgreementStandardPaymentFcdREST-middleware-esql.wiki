# Tabla de Contenido

- [Introduccion](#introduccion)
  - [Informacion General](#informacion-general)

- [Descripcion del Servicio](#descripcion-del-servicio)
  - [Diagrama de Secuencia](#diagrama-de-secuencia)
  - [Diagrama de Componentes](#diagrama-de-componentes)
  - [Descripcion del Diagrama de interaccion de Componentes](#descripcion-del-diagrama-de-interaccion-de-componentes)

- [Especificacion Detallada del Servicio](#especificacion-detallada-del-servicio)
  - [Descripcion Mensaje de Entrada](#descripcion-mensaje-de-entrada)
  - [Ejemplo Mensaje de Entrada](#ejemplo-mensaje-de-entrada)
  - [Descripcion Mensaje de Salida](#descripcion-mensaje-de-salida)
  - [Ejemplo Mensaje de Respuesta Exitosa](#ejemplo-mensaje-de-respuesta-exitosa)
  - [Ejemplo Mensaje de Respuesta Error de Negocio](#ejemplo-mensaje-de-respuesta-error-de-negocio)
  - [Codigos IFX de Respuesta y Error](#codigos-ifx-de-respuesta-y-error)
  - [Codigos HTTP de Respuesta](#codigos-http-de-respuesta)

---

## Introduccion

### Informacion General

| Campo | Valor |
|:------|:------|
| **Nombre Servicio** | SrvCreditCardUpdTermRest |
| **Nombre Técnico** | SrvCreditCardUpdTermFiserv<br>SrvCreditCardUpdTermRest_Fcd|
| **Operaciones del Servicio** | postCreditCardUpdTermRest|
| **Contexto del Servicio** | /cardsManagement/v1/Card/CreditCardUpdTerm |
| **Protocolo** | HTTPS |
| **Proyecto** | Cambio de autogestión de cuotas Fiserv |
| **Consumidor (Frontend)** | ADL (PB, BM) |
| **Proveedor (Backend)** | Fiserv |
| **Contiene Reverso Manual** | No |
| **Contiene Reverso Automático** | No |
| **Contiene Orquestaciones** | No |
| **Tiene más de un componente simple** | No |

---

## Descripcion del Servicio

El servicio **SrvCreditCardUpdTermFiserv** es una API **REST** que permite el cambio de cuotas de una compra en especifico asociada a una tarjeta de crédito de un cliente, este proceso se realiza directamente sobre Fiserv.

---

### Diagrama de Arquitectura

```mermaid

	architecture-beta

    group canal(cloud)[Canal]
    group banco_popular(cloud)[BANCO POPULAR]
    group backends(cloud)[Backends]

    group seguridad_front(internet)[Seguridad Front] in banco_popular
    group integracion(server)[Integracion y Auditoria] in banco_popular
    
    service canal1(server)[ADL] in canal
    service dp_front(internet)[Datapower Externo] in seguridad_front
    service bus(server)[ESB] in integracion
    service auditoria(database)[BD Auditoria] in integracion
    service wsrr(disk)[WSRR] in integracion
    service backend1(cloud)[Fiserv] in backends

    %% Flujo Canal -> Datapower
    canal1:R --> L:dp_front
    dp_front:L --> R:canal1

    %% Datapower -> ESB
    dp_front:B --> T:bus
    bus:T --> B:dp_front

    %% Interacciones ESB
    bus:L --> R:auditoria
    auditoria:R --> L:bus

    bus:R --> L:wsrr
    wsrr:L --> R:bus

    %% Backend
    bus:B --> T:backend1
    backend1:T --> B:bus
```

### Diagrama de Secuencia

```mermaid
sequenceDiagram
    title Secuencia de integracion - ADL > BUS > Fiserv

    actor ADL
    participant Dp as Datapower Externo
    participant Bus as ESB
    participant B1 as Flexcube

    ADL->>Dp: Request
    Dp->>Bus: Request
    Bus->>B1: M.CMS.INST.TERM / R8V2
    B1-->>Bus: M.CMS.INST.TERM / R8V2
    Bus-->>Dp: Response
    Dp-->>ADL: Response
```

### Diagrama de Componentes

```mermaid
graph LR
    %% Definición de componentes por capas
    subgraph Canal["Canal"]
        Client[ADL]
    end

   subgraph Dp_Ext["Seguridad Front"]
      Dp_ext[Datapower Externo]
   end

    subgraph ESB["ACE - Banco Popular"]
        subgraph Fachada["Servicio Fcd"]
            fcd[SrvCreditCardUpdTermRest_Fcd]
        end
        
        subgraph Servicios["Servicio especifico"]
            App_OnBase[SrvCreditCardUpdTermFiserv]
        end
		subgraph Adaptador["Adaptador"]
			ADP[AdapterFirstData]
		end
    end

   subgraph Backends["Backend"]
      OnBase[Fiserv]
   end

    %% Flujo principal
    Client <-->|HTTPS/REST| Dp_ext
    Dp_ext <-->|HTTPS/REST| fcd
    fcd <-->|MQ| App_OnBase
    App_OnBase <-->|MQ| Adaptador
    Adaptador <-->|MQ| OnBase	
```
---

### Descripcion del Diagrama de interaccion de Componentes
| Tipo  | Nombre | Descripcion |
|---|---|---|
| Fachada | SrvCreditCardUpdTermRest_Fcd | Encargada de exponer la funcionalidad de cambio de cuotas |
| Atomico | SrvCreditCardUpdTermFiserv | Encargada de la logica y comunicacion con Fiserv |


## Especificacion Detallada del Servicio

### Descripcion Mensaje de Entrada

Realizar validación con el Swagger.

---

### Ejemplo Mensaje de Entrada
```json
X-RqUID: 1775506584735
X-Channel: MB
X-CompanyId: 002
X-GovIssueIdentType: CC
X-IdentSerialNum: 1049667762
X-IPAddr: 10.0.0.0
X-BankId: 0002
X-BankIdType: 1
X-BranchId: 001
X-ClientDt: 2026-04-01T08:00:00
X-NextDay: 2026-04-02T08:00:00
X-Reverse: false
X-Language: es_CO

{
  "CardAcctId": {
    "AcctId": "5361706004099435299",
    "NumberOfInstalments": "11",
    "RefId": "74040946015008132114593"
  }
}
```
---

### Descripcion Mensaje de Salida

Realizar validación con el Swagger.

---

### Ejemplo Mensaje de Respuesta Exitosa
```json
HTTP/1.1 201 Created
X-Original-HTTP-Status-Code: 201
X-IBM-ACE-Message-Id: (00012938-69D41499-00000003)
X-RqUID: 1775506584735
X-ApprovalId: 0
Content-Type: application/json;charset=utf-8
Server: IBM App Connect Enterprise
Date: Mon, 06 Apr 2026 20:16:25 GMT
Strict-Transport-Security: max-age=31536000
Content-Length: 273

{"MsgRsHdr": {
   "Status":    {
      "StatusCode": "0",
      "ServerStatusCode": "0",
      "Severity": "Info",
      "StatusDesc": "Transacción Exitosa",
      "AdditionalStatus":       {
         "StatusCode": "0000",
         "ServerStatusCode": "0000",
         "Severity": "Info",
         "StatusDesc": "Transacción Exitosa"
      }
   },
   "EndDt": "2026-04-06 15:40:57.090720"
}}
```
---

### Ejemplo Mensaje de Respuesta Error de Negocio

```json
HTTP/1.1 200 OK
X-IBM-ACE-Message-Id: (00012736-69D41AC8-00000003)
X-RqUID: 1775508162386
X-ApprovalId: 0
Content-Type: application/json;charset=utf-8
Server: IBM App Connect Enterprise
Date: Mon, 06 Apr 2026 20:42:48 GMT
Strict-Transport-Security: max-age=31536000
Content-Length: 362

{"MsgRsHdr": {
   "Status":    {
      "StatusCode": "100",
      "ServerStatusCode": "100",
      "Severity": "Error",
      "StatusDesc": "No es posible procesar la transacción. Comuníquese con la Entidad.",
      "AdditionalStatus":       {
         "StatusCode": "VPL5S2122E",
         "ServerStatusCode": "VPL5S2122E",
         "Severity": "Error",
         "StatusDesc": "INPUT TERMS AND REMAINIG TERMS ARE SAME"
      }
   },
   "EndDt": "2026-04-06 15:42:48.127638"
}}
```

### Codigos IFX de respuesta y error

| Código | Severidad | Descripción |
|:-------:|:----------:|-------------|
| 0 | Info | Transacción Exitosa |
| 100 | Error | No es posible procesar la transacción – Comuníquese con la entidad. |
| 300 | Error | No es posible procesar la transacción - Problemas técnicos. Por favor intente más tarde. |

---

### Codigos HTTP de respuesta

| Código | Descripción |
|:-------:|-------------|
| 201 | Transacción Exitosa |
| 206 | Se generó un error de negocio |
| 400 | Petición incorrecta |
| 404 | Recurso no existe |
| 408 | Timeout del backend |
| 412 | RqUID es requerido |
| 420 | Error en el backend |
| 500 | Error interno en el servidor |
| 501 | Operación no implementada |
| 503 | Servidor no disponible |
| 504 | Superó el tiempo de respuesta |