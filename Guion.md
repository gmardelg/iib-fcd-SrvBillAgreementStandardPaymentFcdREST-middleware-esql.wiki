# Tabla de Contenido

- [Descripción de Entrega o Cambio](#descripción-de-entrega-o-cambio)
  - [Glosario](#glosario)
  - [Prerrequisitos](#prerrequisitos)
  - [Configuración de Objetos MQ](#configuración-de-objetos-mq)
  - [Configuración Base de Datos](#configuración-base-de-datos)
  - [Despliegue de Componente de Configuración en WSRR](#despliegue-de-componente-de-configuración-en-wsrr)
  - [Despliegue de los Componentes de la Solución](#despliegue-de-los-componentes-de-la-solución)
  - [Configuración Consumo de Servicios REST](#configuración-consumo-de-servicios-rest)
- [DESCRIPCIÓN DEL PROCEDIMIENTO DE REVERSO](#descripción-del-procedimiento-de-reverso)  
  - [Restauración de los Componentes de la Solución](#restauración-de-los-componentes-de-la-solución)
  - [Restauración de Objetos MQ](#restauración-de-objetos-mq)
  - [Restauración Base de Datos](#restauración-base-de-datos)
  - [Restauración de Componente de Configuración en WSRR](#restauración-de-componente-de-configuración-en-wsrr)

## Descripción de Entrega o Cambio

### Guión de montaje para el paso entre ambientes del Banco Popular para el requerimiento que corresponde a los servicios de SrvBillAgreementStandardPaymentFcdREST:

Servicio fachada diseñado para exponer la funcionalidad de notificar y reversar el pago de conceptos asociados a un convenio.

## Glosario

NOTA: Para la correcta ejecución de los comandos que hacen parte del guión de montaje y sus anexos, se debe realizar el reemplazo de las siguientes palabras clave con el valor adecuado para cada ambiente:

BROKERNAME: Reemplazar por el nombre de la instancia de IBM Integration Bus creada para el ambiente donde se ejecutarán los comandos.

GRUPOEJECUCION: Reemplazar por el nombre del grupo de ejecución donde se desplegaran las aplicaciones.

WSRRURL: Reemplazar por la URL del ambiente de WSRR donde se realizará el despliegue.

WSRRUSER: Reemplazar por nombre de usuario usado para conectarse a WSRR.

QMNAME: Reemplazar por el nombre el Queue Manager creada para el ambiente donde se ejecutarán los comandos.

DBUSER: Reemplazar por el nombre de usuario usado para conectarse a la base de datos.

FOLDERPATH: Reemplazar por la ruta base donde reposa la documentación, scripts y fuentes ubicada en el directorio de SVN: 

## Prerrequisitos

Para el montaje del servicio SrvBillAgreementStandardPaymentFcdREST que cubren los escenarios descritos en el numeral *Descripción de entrega o cambio*, es necesario tener desplegados previamente los componentes comunes descritos a continuación:

|**Componente**|**Descripción**|**Ruta del Guion de instalación**|**Servidor de Integración en el cual desplegar**|
| :---------- | :----------- | :----------------------------- | :-------------------------------------------- |
| GlobalCache | Librerías comunes de la nueva arquitectura | svn://10.200.156.33/REPOSITORIO_SISTEMAS_INTEGRACION/BUS/PROYECTOS/Proyectos/Z_Canales/Recibido de Integración/GlobalCache | CANALES |
| GlobalCacheJava | Librerías comunes de la nueva arquitectura |svn://10.200.156.33/REPOSITORIO_SISTEMAS_INTEGRACION/BUS/PROYECTOS/Proyectos/Z_Canales/Recibido de Integración/GlobalCacheJava | CANALES |
| CommonRestLib | Librerías comunes de la nueva arquitectura | svn://10.200.156.33/REPOSITORIO_SISTEMAS_INTEGRACION/BUS/PROYECTOS/Proyectos/Z_Canales/Lineamientos/Commons_REST | CANALES |

- Cada archivo .bar generado se debe configurar con 25 instancias adicionales.
- Para realizar la instalación se debe validar que el directorio donde se requieran colocar los archivos ejecutables, tenga permisos de ejecución del usuario mqsi.
- El componente se debe desplegar en el grupo de ejecución: CANALES

## Configuración de Objetos MQ

Utilizando una herramienta de transferencia de archivos remota (p.e: WinSCP) conectarse al servidor de IIB con el usuario mqsi y copiar los scripts de configuración de objetos MQ:

MQ-SrvBillAgreementStandardPaymentFcdREST.mq y Verify\_MQ-SrvBillAgreementStandardPaymentFcdREST.mq que se encuentran en el directorio */FOLDERPATH/MQ*.

1. Utilizando la consolaSSH (Putty) asignar permisos (775) sobre los scripts en el servidor.
1. Utilizando la consolaSSH (Putty) ejecutar los siguientes comandos como usuario mqsi:

runmqsc QMNAME  < /FOLDERPATH/MQ-SrvBillAgreementStandardPaymentFcdREST.mq |tee MQ-SrvBillAgreementStandardPaymentFcdREST.log

runmqsc QMNAME  < /FOLDERPATH/Verify\_MQ-SrvBillAgreementStandardPaymentFcdREST.mq |tee Verify\_MQ-SrvBillAgreementStandardPaymentFcdREST.log

1. Verificar que los dos scripts no generen errores.
1. Descargar los archivos MQ-SrvBillAgreementStandardPaymentFcdREST.log y Verify\_MQ-SrvBillAgreementStandardPaymentFcdREST.log que se generan en el punto 2 como soporte de evidencias del despliegue.

## Configuración Base de Datos

N/A

## Despliegue de Componente de Configuración en WSRR

Ingresar a *WSRRURL* con *WSRRUSER* y cargar el documento XML en la opción de Documentos XML en WSRR.

Cargar o realizar upload de los archivos de configuración ubicados en la ruta */FOLDERPATH/Config* y completar la información solicitada con los siguientes datos:

|**Name**|PaymentsAgreement.xml|
| - | - |
|**Description**|Notificación de recaudos Ws estándar Rest|
|**Namespace**|N/A|
|**Version**|1\.0|

|**Name**|PaymentsBill.xml|
| - | - |
|**Description**|Reverso de recaudos Ws estándar Rest|
|**Namespace**|N/A|
|**Version**|1\.0|

Antes de realizar el cargue de **Archivo(s) de Configuración** de cada servicio/operación, se sugiere validar su contenido y remplazar la ***IP*** y ***Puerto*** del ***MPG mpg.convenios.inquiries.lgy.ext*** de acuerdo con el ambiente (QA y Producción).

Para los archivos de configuración ***PaymentsAgreement.xml*** y **PaymentsBill.xml** habría que ajustar las propiedades.

|**Ambiente**|Propiedad|
| - | - |
|**MPG o WSP**|mpg.convenios.inquiries.lgy.ext|
|**Desarrollo**| `https://10.213.81.69:55488` |
|**QA**| `https://10.213.83.83:55488`|
|**PD**| `https://Ip:Puerto` |

## Despliegue de los Componentes de la Solución

*(Aplicar las propiedades del archivo .properties al .bar)*

|***Propiedad en Ambiente DEV***|***Valor***|
| ---------------------------- | --------- |
|co.com.bancopopular.payments.fcd.rest.SrvBillAgreementPaymentFcdREST_REQ#additionalInstances|25|
|co.com.bancopopular.payments.fcd.rest.SrvBillAgreementPaymentFcdREST_RESP#additionalInstances|25|

|***Propiedad en Ambiente QA***|***Valor***|
| ---------------------------- | --------- |
|co.com.bancopopular.payments.fcd.rest.SrvBillAgreementPaymentFcdREST_REQ#additionalInstances|25|
|co.com.bancopopular.payments.fcd.rest.SrvBillAgreementPaymentFcdREST_RESP#additionalInstances|25|

|***Propiedad en Ambiente PD***|***Valor***|
| ---------------------------- | --------- |
|co.com.bancopopular.payments.fcd.rest.SrvBillAgreementPaymentFcdREST_REQ#additionalInstances|25|
|co.com.bancopopular.payments.fcd.rest.SrvBillAgreementPaymentFcdREST_RESP#additionalInstances|25|

<br>

Utilizando una herramienta de transferencia de archivos remota (Ej, WinSCP) conectarse al servidor de IIB con el usuario mqsi y copiar el archivo de despliegue *SrvBillAgreementStandardPaymentFcdREST.bar* que se encuentran en el directorio */FOLDERPATH/BAR*.

Utilizando la consolaSSH (Putty)  asignar permisos (775) sobre cada archivo de despliegue en el servidor.

Utilizando la consola SSH (Putty) ejecutar los siguientes comandos como usuario mqsi: 

mqsideploy *BROKERNAME* -e *GRUPOEJECUCION* -a /FOLDERPATH/SrvBillAgreementStandardPaymentFcdREST.bar -w 200 | tee BAR\_SrvBillAgreementStandardPaymentFcdREST.log

Descargar los archivos *BAR\_SrvBillAgreementStandardPaymentFcdREST.log* y que se generan como soporte de evidencias.

## Configuración Consumo de Servicios REST

La activación del consumo de servicios REST en el Broker viene deshabilitada por defecto, es decir, si se despliega una aplicación REST en un servidor de integración que no tenga cierta configuración previa, esta toma otros puertos diferentes a los que tiene asignados para los nodos SOAP HTTPS. En este orden, será necesario ejecutar los siguientes comandos para que el servicio REST desplegado en cierto servidor de integración tome los mismos puertos utilizados por peticiones SOAP HTTPS. A continuación, los comandos que se deben ejecutar para que la activación del consumo de servicios REST quede habilitada:

mqsichangeproperties *BROKERNAME -e GRUPOEJECUCION -o ExecutionGroup -n httpNodesUseEmbeddedListener -v true*

mqsichangeproperties *BROKERNAME -e GRUPOEJECUCION -o HTTPSConnector -n corsEnabled -v true*

# DESCRIPCIÓN DEL PROCEDIMIENTO DE REVERSO

## Restauración de los Componentes de la Solución

Utilizando la consola SSH (Putty) ejecutar los siguientes comandos como usuario mqsi: 

mqsideploy *BROKERNAME*  -e  *GRUPOEJECUCION* -d SrvBillAgreementStandardPaymentFcdREST -w 200 | tee BAR\_REVERSE\_SrvBillAgreementStandardPaymentFcdREST.log

Descargar los archivos BAR\_REVERSE\_SrvBillAgreementStandardPaymentFcdREST.log que se generan como soporte de evidencia.

## Restauración de Objetos MQ

Utilizando una herramienta de transferencia de archivos remota (Ej, WinSCP) conectarse al servidor de IIB con el usuario mqsi y copiar los scripts de configuración de objetos MQ: Reverse\_MQ-SrvBillAgreementStandardPaymentFcdREST.mq y Verify\_MQ-SrvBillAgreementStandardPaymentFcdREST.mq que se encuentran en el directorio */FOLDERPATH/MQ*.

1. Utilizando la consolaSSH (Putty) asignar permisos (775) sobre los scripts en el servidor.
1. Utilizando la consolaSSH (Putty) ejecutar los siguientes comandos como usuario mqsi:

runmqsc QMNAME  < /FOLDERPATH/Reverse\_MQ-SrvBillAgreementStandardPaymentFcdREST.mq |tee Reverse\_MQ-SrvBillAgreementStandardPaymentFcdREST.log

runmqsc QMNAME  < /FOLDERPATH/Verify\_MQ-SrvBillAgreementStandardPaymentFcdREST.mq |tee Verify\_MQ-SrvBillAgreementStandardPaymentFcdREST.log

1. Verificar que los dos scripts no generen errores.
1. Descargar los archivos Reverse\_MQ-SrvBillAgreementStandardPaymentFcdREST.log y Verify\_MQ-SrvBillAgreementStandardPaymentFcdREST.log que se generan en el punto 2 como soporte de evidencias del despliegue.

## Restauración Base de Datos

N/A

## Restauración de Componente de Configuración en WSRR

Ingresar a *WSRRURL* con *WSRRUSER* y buscar los documentos XML en la opción de Documentos XML en WSRR.

Eliminar los siguientes archivos de tipo XML y con versión 1.0:

- PaymentsAgreement.xml
- PaymentsBill.xml
