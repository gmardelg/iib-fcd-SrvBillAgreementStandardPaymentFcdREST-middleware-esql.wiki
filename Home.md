# Servicio

### SrvBillAgreementStandardPaymentFcdREST

## Funcionalidad

Servicio diseñado para notificar y reversar el pago de conceptos asociados a un convenio.
El método ``POST /Notify`` operación ``PostbillAgreementPayment`` habilita el recaudo desde el canal de oficinas a nivel nacional (Sofia), por medio de la lectura del código de barras.
El método ```POST /Rollback``` operación ``RollbackbillAgreementPayment`` debita la notificación de un recaudo desde el canal de oficinas (Sofia).

## Ruta contrato de exposicion

*Operación de notificación o pago*

- [PostbillAgreementPayment.yaml](https://github.com/BancoPopular/iib-fcd-SrvBillAgreementStandardPaymentFcdREST-middleware-esql/tree/develop/Resource/Contract/PostbillAgreementPayment.yaml).

*Operación de reverso*

- [RollbackbillAgreementPayment.yaml](https://github.com/BancoPopular/iib-fcd-SrvBillAgreementStandardPaymentFcdREST-middleware-esql/tree/develop/Resource/Contract/RollbackbillAgreementPayment.yaml).

## Protocolo

HTTPS/REST

## Respositorios servicios atomicos de la funcionalidad

- [SrvCreateMMCollectionStandard](https://github.com/BancoPopular/iib-srv-SrvCreateMMCollectionStandard-middleware-esql)
- [SrvReverseUPTransactionStandard](https://github.com/BancoPopular/iib-srv-SrvReverseUPTransactionStandard-middleware-esql)
- [SrvBillAgreementStandardPaymentREST](https://github.com/BancoPopular/iib-srv-SrvBillAgreementStandardPaymentREST-middleware-esql)
- [SrvBillAgreementStandardRollbackREST](https://github.com/BancoPopular/iib-srv-SrvBillAgreementStandardRollbackREST-middleware-esql)
- [SrvBillAgreementStandardPaymentOrqREST](https://github.com/BancoPopular/iib-orch-SrvBillAgreementStandardPaymentOrqREST-middleware-esql)
- SrvBillAgreementStandardPaymentFcdREST

## Fecha Elaboracion

2025-10-07
