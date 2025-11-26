<body>
<h1>Reporte de pruebas operación RollbackbillAgreementPayment</h1>
<h2>Fecha: 09/10/2025</h2>
<h2>Autor: Yesid Adrian Briceño</h2>

## CP01 - EXITOSO

<div class="table-responsive">
<table class="pruebas">
  <thead>
    <tr>
      <th colspan="2">CP01 - EXITOSO</th>
      <th colspan="2">Fecha de Ejecución : 09/10/2025</th>
    </tr>
    <tr>
      <th colspan="2">
        URL de prueba: <b>POST https://10.200.157.5:7859/agreementsManagement/v1/Payments/Bill/Rollback</b>
      </th>
      <th>ESTADO PRUEBA</th>
      <th>OBSERVACIONES</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="1">
      <details>
        <summary>Mensaje inyectado por SoapUI:</summary>
        <b>Headers:</b><br/>
        <pre>Sin headers</pre>
        <b>Body:</b>
        <pre>
{
    "trace": {
        "X-RqUID": "1760041704426",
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
        "X-NextDay": "2025-10-10T15:28:24",
        "X-Reverse": true
    },
    "Period": "2025-10-10T15:28:24",
    "InvoiceInfo": {
        "CodeIAC": "7709998086715",
        "InvoiceNum": "202500105",
        "Amt": 264500,
        "RqUID": "1760041682459"
    }
}
        </pre>
      </details>
      </td>
      <td>
      <details>
        <summary>Mensaje de Respuesta:</summary>
        <b>Headers:</b><br/>
        <pre><b>X-Original-HTTP-Status-Code:</b> 201<br/><b>Server:</b> Apache-Coyote/1.1<br/><b>X-ApprovalId:</b> 2025-261125<br/><b>X-RqUID:</b> 1760041704426<br/><b>#status#:</b> HTTP/1.1 201 Created<br/><b>Content-Length:</b> 227<br/><b>Date:</b> Thu, 09 Oct 2025 20:28:26 GMT<br/><b>Content-Type:</b> application/json; charset=utf-8</pre>
        <b>Body:</b>
        <pre>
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
            "EndDt": "2025-10-09T15:28:25:94"
        }
    }
}
        </pre>
      </details>
      </td>
      <td rowspan="1">Funciona</td>
      <td rowspan="1">Ejecutar el escenario exitoso del proyecto SoapUi.</td>
    </tr>
    <tr>
      <td colspan="7">
      <details>
        <summary>Traza del Servicio:</summary>
        <table border="1" style="width:100%;"><tr><th>Log</th><th>DATE_EVT_TX</th><th>MSG_EVT_TX</th><th>IDE_EMS</th><th>IDE_PROVIDER</th><th>IDE_SERVICE</th><th>OPERATION_NAME</th><th>TYPE_INVOCATION</th><th>DESC_EVT_TX</th></tr><tr><td>1</td><td>20251009152824560</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;trace&quot;: {
        &quot;X-RqUID&quot;: &quot;1760041704426&quot;,
        &quot;X-Channel&quot;: &quot;CANALES&quot;,
        &quot;X-CompanyId&quot;: &quot;0002&quot;,
        &quot;X-GovIssueIdentType&quot;: &quot;CC&quot;,
        &quot;X-IdentSerialNum&quot;: &quot;79845117&quot;,
        &quot;X-Version&quot;: &quot;1.0&quot;,
        &quot;X-BankIdType&quot;: &quot;002&quot;,
        &quot;X-BankId&quot;: &quot;002&quot;,
        &quot;X-BranchId&quot;: &quot;040&quot;,
        &quot;X-BranchName&quot;: &quot;W010956GZQ27&quot;,
        &quot;X-IPAddr&quot;: &quot;192.10.20.123&quot;,
        &quot;X-KeyAcctId&quot;: &quot;2&quot;,
        &quot;X-NextDay&quot;: &quot;2025-10-10T15:28:24&quot;,
        &quot;X-Reverse&quot;: true
    },
    &quot;Period&quot;: &quot;2025-10-10T15:28:24&quot;,
    &quot;InvoiceInfo&quot;: {
        &quot;CodeIAC&quot;: &quot;7709998086715&quot;,
        &quot;InvoiceNum&quot;: &quot;202500105&quot;,
        &quot;Amt&quot;: 264500,
        &quot;RqUID&quot;: &quot;1760041682459&quot;
    }
}</pre></details></td><td>CANALES</td><td>IBUS</td><td>SrvBillAgreementStandardPaymentFcdREST</td><td>RollbackbillAgreementPayment</td><td>WS-REST</td><td>N/A</td></tr><tr><td>2</td><td>20251009152824569</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;Period&quot;: &quot;2025-10-10T15:28:24&quot;,
    &quot;InvoiceInfo&quot;: {
        &quot;CodeIAC&quot;: &quot;7709998086715&quot;,
        &quot;InvoiceNum&quot;: &quot;202500105&quot;,
        &quot;Amt&quot;: 264500,
        &quot;RqUID&quot;: &quot;1760041682459&quot;
    }
}</pre></details></td><td>CANALES</td><td>CONVENIO</td><td>SrvBillAgreementStandardRollbackREST</td><td>RollbackbillAgreementPayment</td><td>REST</td><td>N/A</td></tr><tr><td>3</td><td>20251009152825948</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;MsgRsHdr&quot;: {
        &quot;Status&quot;: {
            &quot;StatusCode&quot;: &quot;0&quot;,
            &quot;Severity&quot;: &quot;Info&quot;,
            &quot;StatusDesc&quot;: &quot;Transacción Exitosa&quot;,
            &quot;AdditionalStatus&quot;: {
                &quot;ServerStatusCode&quot;: &quot;0&quot;,
                &quot;Severity&quot;: &quot;Info&quot;,
                &quot;StatusDesc&quot;: &quot;Transacción Exitosa&quot;
            },
            &quot;EndDt&quot;: &quot;2025-10-09T15:28:25.88592-05:00&quot;
        }
    }
}</pre></details></td><td>CANALES</td><td>CONVENIO</td><td>SrvBillAgreementStandardRollbackREST</td><td>RollbackbillAgreementPayment</td><td>REST</td><td>N/A</td></tr><tr><td>2</td><td>20251009152825959</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_REQ_ENV xmlns=&quot;http://fcubs.ofss.com/service/FCUBSRTService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;CNL&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;76004170442625959306&lt;/MSGID&gt;
         &lt;USERID&gt;CHNLUSER1&lt;/USERID&gt;
         &lt;BRANCH&gt;040&lt;/BRANCH&gt;
         &lt;SERVICE&gt;FCUBSUPService&lt;/SERVICE&gt;
         &lt;OPERATION&gt;ReverseUPTransaction&lt;/OPERATION&gt;
         &lt;SOURCE_OPERATION&gt;ReverseUPTransaction&lt;/SOURCE_OPERATION&gt;
         &lt;SOURCE_USERID&gt;****5117&lt;/SOURCE_USERID&gt;
         &lt;ADDL&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SSUPERVISION&lt;/NAME&gt;
               &lt;VALUE&gt;002&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;CUTOFFSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;2&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;TERMINAL&lt;/NAME&gt;
               &lt;VALUE&gt;192.10.20.123&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;XREF&lt;/NAME&gt;
               &lt;VALUE&gt;1760041704426&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Transaction-Details&gt;
            &lt;XREF&gt;1760041682459&lt;/XREF&gt;
         &lt;/Transaction-Details&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_REQ_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>SrvReverseUPTransactionStandard</td><td>ReverseUPTransaction</td><td>JMS</td><td>N/A</td></tr><tr><td>2</td><td>20251009152825968</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_REQ_ENV xmlns=&quot;http://fcubs.ofss.com/service/FCUBSRTService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;CNL&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;76004170442625959306&lt;/MSGID&gt;
         &lt;CORRELID&gt;414d5120574d42444556425020202020687c6bbd2dc4c507&lt;/CORRELID&gt;
         &lt;USERID&gt;CHNLUSER1&lt;/USERID&gt;
         &lt;BRANCH&gt;040&lt;/BRANCH&gt;
         &lt;SERVICE&gt;FCUBSUPService&lt;/SERVICE&gt;
         &lt;OPERATION&gt;ReverseUPTransaction&lt;/OPERATION&gt;
         &lt;SOURCE_OPERATION&gt;ReverseUPTransaction&lt;/SOURCE_OPERATION&gt;
         &lt;SOURCE_USERID&gt;****5117&lt;/SOURCE_USERID&gt;
         &lt;ADDL&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SSUPERVISION&lt;/NAME&gt;
               &lt;VALUE&gt;002&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;CUTOFFSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;2&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;TERMINAL&lt;/NAME&gt;
               &lt;VALUE&gt;192.10.20.123&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;XREF&lt;/NAME&gt;
               &lt;VALUE&gt;1760041704426&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Transaction-Details&gt;
            &lt;XREF&gt;1760041682459&lt;/XREF&gt;
         &lt;/Transaction-Details&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_REQ_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>AdapterJMSRequest</td><td>AdapterJMS</td><td>JMS</td><td>N/A</td></tr><tr><td>3</td><td>20251009152826347</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_RES_ENV xmlns=&quot;http://fcubs.ofss.com/service/FCUBSUPService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;FLEXCUBE&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;76004170442625959306&lt;/MSGID&gt;
         &lt;CORRELID&gt;414d5120574d42444556425020202020687c6bbd2dc4c507&lt;/CORRELID&gt;
         &lt;USERID&gt;CHNLUSER1&lt;/USERID&gt;
         &lt;BRANCH&gt;040&lt;/BRANCH&gt;
         &lt;SERVICE&gt;FCUBSUPService&lt;/SERVICE&gt;
         &lt;OPERATION&gt;ReverseUPTransaction&lt;/OPERATION&gt;
         &lt;SOURCE_USERID&gt;****5117&lt;/SOURCE_USERID&gt;
         &lt;DESTINATION&gt;CNL&lt;/DESTINATION&gt;
         &lt;MULTITRIPID&gt;6252820008812718&lt;/MULTITRIPID&gt;
         &lt;FUNCTIONID&gt;UPGPYONL&lt;/FUNCTIONID&gt;
         &lt;ACTION&gt;REVERSE&lt;/ACTION&gt;
         &lt;MSGSTAT&gt;SUCCESS&lt;/MSGSTAT&gt;
         &lt;ADDL&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;CUTOFFSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;2&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SERVERSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;HOST&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SSUPERVISION&lt;/NAME&gt;
               &lt;VALUE&gt;002&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;TERMINAL&lt;/NAME&gt;
               &lt;VALUE&gt;192.10.20.123&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;XREF&lt;/NAME&gt;
               &lt;VALUE&gt;1760041704426&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Transaction-Details&gt;
            &lt;XREF&gt;1760041682459&lt;/XREF&gt;
            &lt;FCCREF&gt;040RB00O98044020&lt;/FCCREF&gt;
            &lt;PRD&gt;RB00&lt;/PRD&gt;
            &lt;INSTID&gt;000094118&lt;/INSTID&gt;
            &lt;BILLNO&gt;202500105&lt;/BILLNO&gt;
            &lt;BILLDT&gt;2025-10-09&lt;/BILLDT&gt;
            &lt;BAMT&gt;264500&lt;/BAMT&gt;
            &lt;BCCY&gt;COP&lt;/BCCY&gt;
            &lt;CUSTACNO&gt;980000001&lt;/CUSTACNO&gt;
            &lt;ACCCY&gt;COP&lt;/ACCCY&gt;
            &lt;ACTAMT&gt;264500&lt;/ACTAMT&gt;
            &lt;RATECODE&gt;STANDARD&lt;/RATECODE&gt;
            &lt;TXNCCY&gt;COP&lt;/TXNCCY&gt;
            &lt;OFSACNO&gt;259095909&lt;/OFSACNO&gt;
            &lt;OFSACBRN&gt;733&lt;/OFSACBRN&gt;
            &lt;OFSACCCY&gt;COP&lt;/OFSACCCY&gt;
            &lt;TXNDATE&gt;2025-10-09&lt;/TXNDATE&gt;
            &lt;TXNBRN&gt;040&lt;/TXNBRN&gt;
            &lt;RATETYPE&gt;M&lt;/RATETYPE&gt;
            &lt;MAKERID&gt;SYSTEM&lt;/MAKERID&gt;
            &lt;MAKERSTAMP&gt;2025-10-09 15:28:26&lt;/MAKERSTAMP&gt;
            &lt;CHECKERID&gt;SYSTEM&lt;/CHECKERID&gt;
            &lt;CHECKERSTAMP&gt;2025-10-09 15:28:26&lt;/CHECKERSTAMP&gt;
            &lt;AUTHSTAT&gt;A&lt;/AUTHSTAT&gt;
            &lt;CONTSTAT&gt;V&lt;/CONTSTAT&gt;
            &lt;SERVICEID&gt;F3356&lt;/SERVICEID&gt;
            &lt;TCYTOTCHGAMT&gt;0&lt;/TCYTOTCHGAMT&gt;
            &lt;NETAMT&gt;264500&lt;/NETAMT&gt;
         &lt;/Transaction-Details&gt;
         &lt;FCUBS_WARNING_RESP&gt;
            &lt;WARNING&gt;
               &lt;WCODE&gt;IS-MM-TLR0&lt;/WCODE&gt;
               &lt;WDESC&gt;Reverso Contrato TLR exitoso&lt;/WDESC&gt;
            &lt;/WARNING&gt;
            &lt;WARNING&gt;
               &lt;WCODE&gt;ST-SAVE-075&lt;/WCODE&gt;
               &lt;WDESC&gt;Se ha revertido correctamente&lt;/WDESC&gt;
            &lt;/WARNING&gt;
         &lt;/FCUBS_WARNING_RESP&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_RES_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>AdapterJMSResponse</td><td>AdapterJMS</td><td>JMS</td><td>N/A</td></tr><tr><td>3</td><td>20251009152826379</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_RES_ENV xmlns=&quot;http://fcubs.ofss.com/service/FCUBSUPService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;FLEXCUBE&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;76004170442625959306&lt;/MSGID&gt;
         &lt;CORRELID&gt;414d5120574d42444556425020202020687c6bbd2dc4c507&lt;/CORRELID&gt;
         &lt;USERID&gt;CHNLUSER1&lt;/USERID&gt;
         &lt;BRANCH&gt;040&lt;/BRANCH&gt;
         &lt;SERVICE&gt;FCUBSUPService&lt;/SERVICE&gt;
         &lt;OPERATION&gt;ReverseUPTransaction&lt;/OPERATION&gt;
         &lt;SOURCE_USERID&gt;****5117&lt;/SOURCE_USERID&gt;
         &lt;DESTINATION&gt;CNL&lt;/DESTINATION&gt;
         &lt;MULTITRIPID&gt;6252820008812718&lt;/MULTITRIPID&gt;
         &lt;FUNCTIONID&gt;UPGPYONL&lt;/FUNCTIONID&gt;
         &lt;ACTION&gt;REVERSE&lt;/ACTION&gt;
         &lt;MSGSTAT&gt;SUCCESS&lt;/MSGSTAT&gt;
         &lt;ADDL&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;CUTOFFSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;2&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SERVERSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;HOST&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SSUPERVISION&lt;/NAME&gt;
               &lt;VALUE&gt;002&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;TERMINAL&lt;/NAME&gt;
               &lt;VALUE&gt;192.10.20.123&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;XREF&lt;/NAME&gt;
               &lt;VALUE&gt;1760041704426&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Transaction-Details&gt;
            &lt;XREF&gt;1760041682459&lt;/XREF&gt;
            &lt;FCCREF&gt;040RB00O98044020&lt;/FCCREF&gt;
            &lt;PRD&gt;RB00&lt;/PRD&gt;
            &lt;INSTID&gt;000094118&lt;/INSTID&gt;
            &lt;BILLNO&gt;202500105&lt;/BILLNO&gt;
            &lt;BILLDT&gt;2025-10-09&lt;/BILLDT&gt;
            &lt;BAMT&gt;264500&lt;/BAMT&gt;
            &lt;BCCY&gt;COP&lt;/BCCY&gt;
            &lt;CUSTACNO&gt;980000001&lt;/CUSTACNO&gt;
            &lt;ACCCY&gt;COP&lt;/ACCCY&gt;
            &lt;ACTAMT&gt;264500&lt;/ACTAMT&gt;
            &lt;RATECODE&gt;STANDARD&lt;/RATECODE&gt;
            &lt;TXNCCY&gt;COP&lt;/TXNCCY&gt;
            &lt;OFSACNO&gt;259095909&lt;/OFSACNO&gt;
            &lt;OFSACBRN&gt;733&lt;/OFSACBRN&gt;
            &lt;OFSACCCY&gt;COP&lt;/OFSACCCY&gt;
            &lt;TXNDATE&gt;2025-10-09&lt;/TXNDATE&gt;
            &lt;TXNBRN&gt;040&lt;/TXNBRN&gt;
            &lt;RATETYPE&gt;M&lt;/RATETYPE&gt;
            &lt;MAKERID&gt;SYSTEM&lt;/MAKERID&gt;
            &lt;MAKERSTAMP&gt;2025-10-09 15:28:26&lt;/MAKERSTAMP&gt;
            &lt;CHECKERID&gt;SYSTEM&lt;/CHECKERID&gt;
            &lt;CHECKERSTAMP&gt;2025-10-09 15:28:26&lt;/CHECKERSTAMP&gt;
            &lt;AUTHSTAT&gt;A&lt;/AUTHSTAT&gt;
            &lt;CONTSTAT&gt;V&lt;/CONTSTAT&gt;
            &lt;SERVICEID&gt;F3356&lt;/SERVICEID&gt;
            &lt;TCYTOTCHGAMT&gt;0&lt;/TCYTOTCHGAMT&gt;
            &lt;NETAMT&gt;264500&lt;/NETAMT&gt;
         &lt;/Transaction-Details&gt;
         &lt;FCUBS_WARNING_RESP&gt;
            &lt;WARNING&gt;
               &lt;WCODE&gt;IS-MM-TLR0&lt;/WCODE&gt;
               &lt;WDESC&gt;Reverso Contrato TLR exitoso&lt;/WDESC&gt;
            &lt;/WARNING&gt;
            &lt;WARNING&gt;
               &lt;WCODE&gt;ST-SAVE-075&lt;/WCODE&gt;
               &lt;WDESC&gt;Se ha revertido correctamente&lt;/WDESC&gt;
            &lt;/WARNING&gt;
         &lt;/FCUBS_WARNING_RESP&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_RES_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>SrvReverseUPTransactionStandard</td><td>ReverseUPTransaction</td><td>JMS</td><td>N/A</td></tr><tr><td>4</td><td>20251009152826398</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;MsgRsHdr&quot;: {
        &quot;Status&quot;: {
            &quot;StatusCode&quot;: &quot;0&quot;,
            &quot;Severity&quot;: &quot;Info&quot;,
            &quot;StatusDesc&quot;: &quot;Transacción Exitosa&quot;,
            &quot;AdditionalStatus&quot;: {
                &quot;ServerStatusCode&quot;: &quot;0&quot;,
                &quot;Severity&quot;: &quot;Info&quot;,
                &quot;StatusDesc&quot;: &quot;Transacción Exitosa&quot;
            },
            &quot;EndDt&quot;: &quot;2025-10-09T15:28:25:94&quot;
        }
    }
}</pre></details></td><td>CANALES</td><td>IBUS</td><td>SrvBillAgreementStandardPaymentFcdREST</td><td>RollbackbillAgreementPayment</td><td>WS-REST</td><td>Transacción Exitosa</td></tr></table>
      </details>
      </td>
    </tr>
  </tbody>
</table>
</div>


## CP02 - ERROR NEGOCIO

<div class="table-responsive">
<table class="pruebas">
  <thead>
    <tr>
      <th colspan="2">CP02 - ERROR NEGOCIO</th>
      <th colspan="2">Fecha de Ejecución : 09/10/2025</th>
    </tr>
    <tr>
      <th colspan="2">
        URL de prueba: <b>POST https://10.200.157.5:7859/agreementsManagement/v1/Payments/Bill/Rollback</b>
      </th>
      <th>ESTADO PRUEBA</th>
      <th>OBSERVACIONES</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="1">
      <details>
        <summary>Mensaje inyectado por SoapUI:</summary>
        <b>Headers:</b><br/>
        <pre>Sin headers</pre>
        <b>Body:</b>
        <pre>
{
    "trace": {
        "X-RqUID": "1760041752858",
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
        "X-NextDay": "2025-10-10T15:29:12",
        "X-Reverse": true
    },
    "Period": "2025-10-10T15:29:12",
    "InvoiceInfo": {
        "CodeIAC": "7709998086715",
        "InvoiceNum": "6465456",
        "Amt": 654564,
        "RqUID": "54545"
    }
}
        </pre>
      </details>
      </td>
      <td>
      <details>
        <summary>Mensaje de Respuesta:</summary>
        <b>Headers:</b><br/>
        <pre><b>X-Original-HTTP-Status-Code:</b> 206<br/><b>Server:</b> Apache-Coyote/1.1<br/><b>X-ApprovalId:</b> 0<br/><b>X-RqUID:</b> 1760041752858<br/><b>#status#:</b> HTTP/1.1 206 Partial Content<br/><b>Content-Length:</b> 277<br/><b>Date:</b> Thu, 09 Oct 2025 20:29:18 GMT<br/><b>Content-Type:</b> application/json; charset=utf-8</pre>
        <b>Body:</b>
        <pre>
{
    "MsgRsHdr": {
        "Status": {
            "StatusCode": "100",
            "Severity": "Error",
            "StatusDesc": "No es posible procesar la transacción Comuníquese con la Entidad.",
            "AdditionalStatus": {
                "ServerStatusCode": "100",
                "Severity": "Error",
                "StatusDesc": "Factura no existe"
            },
            "EndDt": "2025-10-09T15:29:18:65"
        }
    }
}
        </pre>
      </details>
      </td>
      <td rowspan="1">Funciona</td>
      <td rowspan="1">Ejecutar el escenario error de negocio del proyecto SoapUi.</td>
    </tr>
    <tr>
      <td colspan="7">
      <details>
        <summary>Traza del Servicio:</summary>
        <table border="1" style="width:100%;"><tr><th>Log</th><th>DATE_EVT_TX</th><th>MSG_EVT_TX</th><th>IDE_EMS</th><th>IDE_PROVIDER</th><th>IDE_SERVICE</th><th>OPERATION_NAME</th><th>TYPE_INVOCATION</th><th>DESC_EVT_TX</th></tr><tr><td>1</td><td>20251009152917941</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;trace&quot;: {
        &quot;X-RqUID&quot;: &quot;1760041752858&quot;,
        &quot;X-Channel&quot;: &quot;CANALES&quot;,
        &quot;X-CompanyId&quot;: &quot;0002&quot;,
        &quot;X-GovIssueIdentType&quot;: &quot;CC&quot;,
        &quot;X-IdentSerialNum&quot;: &quot;79845117&quot;,
        &quot;X-Version&quot;: &quot;1.0&quot;,
        &quot;X-BankIdType&quot;: &quot;002&quot;,
        &quot;X-BankId&quot;: &quot;002&quot;,
        &quot;X-BranchId&quot;: &quot;040&quot;,
        &quot;X-BranchName&quot;: &quot;W010956GZQ27&quot;,
        &quot;X-IPAddr&quot;: &quot;192.10.20.123&quot;,
        &quot;X-KeyAcctId&quot;: &quot;2&quot;,
        &quot;X-NextDay&quot;: &quot;2025-10-10T15:29:12&quot;,
        &quot;X-Reverse&quot;: true
    },
    &quot;Period&quot;: &quot;2025-10-10T15:29:12&quot;,
    &quot;InvoiceInfo&quot;: {
        &quot;CodeIAC&quot;: &quot;7709998086715&quot;,
        &quot;InvoiceNum&quot;: &quot;6465456&quot;,
        &quot;Amt&quot;: 654564,
        &quot;RqUID&quot;: &quot;54545&quot;
    }
}</pre></details></td><td>CANALES</td><td>IBUS</td><td>SrvBillAgreementStandardPaymentFcdREST</td><td>RollbackbillAgreementPayment</td><td>WS-REST</td><td>N/A</td></tr><tr><td>2</td><td>20251009152917960</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;Period&quot;: &quot;2025-10-10T15:29:12&quot;,
    &quot;InvoiceInfo&quot;: {
        &quot;CodeIAC&quot;: &quot;7709998086715&quot;,
        &quot;InvoiceNum&quot;: &quot;6465456&quot;,
        &quot;Amt&quot;: 654564,
        &quot;RqUID&quot;: &quot;54545&quot;
    }
}</pre></details></td><td>CANALES</td><td>CONVENIO</td><td>SrvBillAgreementStandardRollbackREST</td><td>RollbackbillAgreementPayment</td><td>REST</td><td>N/A</td></tr><tr><td>3</td><td>20251009152918659</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;MsgRsHdr&quot;: {
        &quot;Status&quot;: {
            &quot;StatusCode&quot;: &quot;100&quot;,
            &quot;Severity&quot;: &quot;Error&quot;,
            &quot;StatusDesc&quot;: &quot;Factura no existe&quot;,
            &quot;AdditionalStatus&quot;: {
                &quot;ServerStatusCode&quot;: &quot;100&quot;,
                &quot;Severity&quot;: &quot;Error&quot;,
                &quot;StatusDesc&quot;: &quot;Factura no existe&quot;
            },
            &quot;EndDt&quot;: &quot;2025-10-09T15:29:18.6173329-05:00&quot;
        }
    }
}</pre></details></td><td>CANALES</td><td>CONVENIO</td><td>SrvBillAgreementStandardRollbackREST</td><td>RollbackbillAgreementPayment</td><td>REST</td><td>N/A</td></tr><tr><td>4</td><td>20251009152918668</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;MsgRsHdr&quot;: {
        &quot;Status&quot;: {
            &quot;StatusCode&quot;: &quot;100&quot;,
            &quot;Severity&quot;: &quot;Error&quot;,
            &quot;StatusDesc&quot;: &quot;No es posible procesar la transacción Comuníquese con la Entidad.&quot;,
            &quot;AdditionalStatus&quot;: {
                &quot;ServerStatusCode&quot;: &quot;100&quot;,
                &quot;Severity&quot;: &quot;Error&quot;,
                &quot;StatusDesc&quot;: &quot;Factura no existe&quot;
            },
            &quot;EndDt&quot;: &quot;2025-10-09T15:29:18:65&quot;
        }
    }
}</pre></details></td><td>CANALES</td><td>IBUS</td><td>SrvBillAgreementStandardPaymentFcdREST</td><td>RollbackbillAgreementPayment</td><td>WS-REST</td><td>No es posible procesar la transacción Comuníquese con la Entidad.</td></tr></table>
      </details>
      </td>
    </tr>
  </tbody>
</table>
</div>


## CP03 - ERROR VALIDACION ESTRUCTURA

<div class="table-responsive">
<table class="pruebas">
  <thead>
    <tr>
      <th colspan="2">CP03 - ERROR VALIDACION ESTRUCT</th>
      <th colspan="2">Fecha de Ejecución : 09/10/2025</th>
    </tr>
    <tr>
      <th colspan="2">
        URL de prueba: <b>POST https://10.200.157.5:7859/agreementsManagement/v1/Payments/Bill/Rollback</b>
      </th>
      <th>ESTADO PRUEBA</th>
      <th>OBSERVACIONES</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="1">
      <details>
        <summary>Mensaje inyectado por SoapUI:</summary>
        <b>Headers:</b><br/>
        <pre>Sin headers</pre>
        <b>Body:</b>
        <pre>
{
    "trace": {
        "X-RqUID": "1760041848493",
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
        "X-NextDay": "2025-10-10T15:30:48",
        "X-Reverse": true
    },
    "Period": "2025-10-10T15:30:48",
    "InvoiceInfo": {
        "CodeIAC": "7709998086715",
        "Amt": 654564,
        "RqUID": "54545"
    }
}
        </pre>
      </details>
      </td>
      <td>
      <details>
        <summary>Mensaje de Respuesta:</summary>
        <b>Headers:</b><br/>
        <pre><b>X-Original-HTTP-Status-Code:</b> 206<br/><b>Server:</b> Apache-Coyote/1.1<br/><b>X-ApprovalId:</b> 0<br/><b>X-RqUID:</b> 1760041848493<br/><b>#status#:</b> HTTP/1.1 206 Partial Content<br/><b>Content-Length:</b> 327<br/><b>Date:</b> Thu, 09 Oct 2025 20:30:53 GMT<br/><b>Content-Type:</b> application/json; charset=utf-8</pre>
        <b>Body:</b>
        <pre>
{
    "MsgRsHdr": {
        "Status": {
            "StatusCode": "100",
            "Severity": "Error",
            "StatusDesc": "No es posible procesar la transacción Comuníquese con la Entidad.",
            "AdditionalStatus": {
                "ServerStatusCode": "400",
                "Severity": "Error",
                "StatusDesc": "No es posible procesar la transacción Comuníquese con la Entidad."
            },
            "EndDt": "2025-10-09T15:30:53:70"
        }
    }
}
        </pre>
      </details>
      </td>
      <td rowspan="1">Funciona</td>
      <td rowspan="1">Ejecutar el Error Validación De Estructura del proyecto SoapUi. Tener en cuenta que un MPG en datapower que no valida estructura Json, por lo cual, se eliminó el campo obligatorio InvoiceNum del request, generando un error en el Back-End </td>
    </tr>
    <tr>
      <td colspan="7">
      <details>
        <summary>Traza del Servicio:</summary>
        <table border="1" style="width:100%;"><tr><th>Log</th><th>DATE_EVT_TX</th><th>MSG_EVT_TX</th><th>IDE_EMS</th><th>IDE_PROVIDER</th><th>IDE_SERVICE</th><th>OPERATION_NAME</th><th>TYPE_INVOCATION</th><th>DESC_EVT_TX</th></tr><tr><td>1</td><td>20251009153053349</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;trace&quot;: {
        &quot;X-RqUID&quot;: &quot;1760041848493&quot;,
        &quot;X-Channel&quot;: &quot;CANALES&quot;,
        &quot;X-CompanyId&quot;: &quot;0002&quot;,
        &quot;X-GovIssueIdentType&quot;: &quot;CC&quot;,
        &quot;X-IdentSerialNum&quot;: &quot;79845117&quot;,
        &quot;X-Version&quot;: &quot;1.0&quot;,
        &quot;X-BankIdType&quot;: &quot;002&quot;,
        &quot;X-BankId&quot;: &quot;002&quot;,
        &quot;X-BranchId&quot;: &quot;040&quot;,
        &quot;X-BranchName&quot;: &quot;W010956GZQ27&quot;,
        &quot;X-IPAddr&quot;: &quot;192.10.20.123&quot;,
        &quot;X-KeyAcctId&quot;: &quot;2&quot;,
        &quot;X-NextDay&quot;: &quot;2025-10-10T15:30:48&quot;,
        &quot;X-Reverse&quot;: true
    },
    &quot;Period&quot;: &quot;2025-10-10T15:30:48&quot;,
    &quot;InvoiceInfo&quot;: {
        &quot;CodeIAC&quot;: &quot;7709998086715&quot;,
        &quot;Amt&quot;: 654564,
        &quot;RqUID&quot;: &quot;54545&quot;
    }
}</pre></details></td><td>CANALES</td><td>IBUS</td><td>SrvBillAgreementStandardPaymentFcdREST</td><td>RollbackbillAgreementPayment</td><td>WS-REST</td><td>N/A</td></tr><tr><td>2</td><td>20251009153053371</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;Period&quot;: &quot;2025-10-10T15:30:48&quot;,
    &quot;InvoiceInfo&quot;: {
        &quot;CodeIAC&quot;: &quot;7709998086715&quot;,
        &quot;Amt&quot;: 654564,
        &quot;RqUID&quot;: &quot;54545&quot;
    }
}</pre></details></td><td>CANALES</td><td>CONVENIO</td><td>SrvBillAgreementStandardRollbackREST</td><td>RollbackbillAgreementPayment</td><td>REST</td><td>N/A</td></tr><tr><td>3</td><td>20251009153053700</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;Properties&quot;: {
        &quot;MessageSet&quot;: &quot;&quot;,
        &quot;MessageType&quot;: &quot;&quot;,
        &quot;MessageFormat&quot;: &quot;&quot;,
        &quot;Encoding&quot;: 273,
        &quot;CodedCharSetId&quot;: 1208,
        &quot;Transactional&quot;: false,
        &quot;Persistence&quot;: false,
        &quot;CreationTime&quot;: &quot;2025-10-09 20:30:53.374403&quot;,
        &quot;ExpirationTime&quot;: -1,
        &quot;Priority&quot;: 0,
        &quot;ReplyIdentifier&quot;: &quot;&quot;,
        &quot;ReplyProtocol&quot;: &quot;MQ&quot;,
        &quot;Topic&quot;: null,
        &quot;ContentType&quot;: &quot;application/problem+json&quot;,
        &quot;IdentitySourceType&quot;: &quot;&quot;,
        &quot;IdentitySourceToken&quot;: &quot;&quot;,
        &quot;IdentitySourcePassword&quot;: &quot;&quot;,
        &quot;IdentitySourceIssuedBy&quot;: &quot;&quot;,
        &quot;IdentityMappedType&quot;: &quot;&quot;,
        &quot;IdentityMappedToken&quot;: &quot;&quot;,
        &quot;IdentityMappedPassword&quot;: &quot;&quot;,
        &quot;IdentityMappedIssuedBy&quot;: &quot;&quot;
    },
    &quot;HTTPResponseHeader&quot;: {
        &quot;X-Original-HTTP-Status-Line&quot;: &quot;HTTP/1.1 400 Bad Request&quot;,
        &quot;X-Original-HTTP-Status-Code&quot;: 400,
        &quot;X-Backside-Transport&quot;: &quot;FAIL FAIL&quot;,
        &quot;Connection&quot;: &quot;Keep-Alive&quot;,
        &quot;Transfer-Encoding&quot;: &quot;chunked&quot;,
        &quot;Content-Type&quot;: &quot;application/problem+json&quot;,
        &quot;Server&quot;: &quot;Microsoft-IIS/10.0&quot;,
        &quot;X-Powered-By&quot;: &quot;ASP.NET&quot;,
        &quot;X-Powered-By-Plesk&quot;: &quot;PleskWin&quot;,
        &quot;Date&quot;: &quot;Thu, 09 Oct 2025 20:30:53 GMT&quot;,
        &quot;X-Global-Transaction-ID&quot;: &quot;a7056b6a68e81b7d08d09030&quot;
    },
    &quot;BLOB&quot;: {
        &quot;UnknownParserName&quot;: &quot;NONE&quot;,
        &quot;BLOB&quot;: &quot;7b2274797065223a2268747470733a2f2f746f6f6c732e696574662e6f72672f68746d6c2f726663373233312373656374696f6e2d362e352e31222c227469746c65223a224f6e65206f72206d6f72652076616c69646174696f6e206572726f7273206f636375727265642e222c22737461747573223a3430302c2274726163654964223a2230302d33633264333233623964313435353332313339393561363361326138353362662d666566326666306562313339346530382d3030222c226572726f7273223a7b22496e766f696365496e666f2e496e766f6963654e756d223a5b22496e766f69636549642063616d706f206f626c696761746f72696f225d7d7d&quot;
    }
}</pre></details></td><td>CANALES</td><td>CONVENIO</td><td>SrvBillAgreementStandardRollbackREST</td><td>RollbackbillAgreementPayment</td><td>REST</td><td>N/A</td></tr><tr><td>4</td><td>20251009153053718</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;MsgRsHdr&quot;: {
        &quot;Status&quot;: {
            &quot;StatusCode&quot;: &quot;100&quot;,
            &quot;Severity&quot;: &quot;Error&quot;,
            &quot;StatusDesc&quot;: &quot;No es posible procesar la transacción Comuníquese con la Entidad.&quot;,
            &quot;AdditionalStatus&quot;: {
                &quot;ServerStatusCode&quot;: &quot;400&quot;,
                &quot;Severity&quot;: &quot;Error&quot;,
                &quot;StatusDesc&quot;: &quot;No es posible procesar la transacción Comuníquese con la Entidad.&quot;
            },
            &quot;EndDt&quot;: &quot;2025-10-09T15:30:53:70&quot;
        }
    }
}</pre></details></td><td>CANALES</td><td>IBUS</td><td>SrvBillAgreementStandardPaymentFcdREST</td><td>RollbackbillAgreementPayment</td><td>WS-REST</td><td>No es posible procesar la transacción Comuníquese con la Entidad.</td></tr></table>
      </details>
      </td>
    </tr>
  </tbody>
</table>
</div>


## CP04 - ERROR TIMEOUT BACKEND

<div class="table-responsive">
<table class="pruebas">
  <thead>
    <tr>
      <th colspan="2">CP04 - ERROR TIMEOUT BACKEND</th>
      <th colspan="2">Fecha de Ejecución : 09/10/2025</th>
    </tr>
    <tr>
      <th colspan="2">
        URL de prueba: <b>POST https://10.200.157.5:7859/agreementsManagement/v1/Payments/Bill/Rollback</b>
      </th>
      <th>ESTADO PRUEBA</th>
      <th>OBSERVACIONES</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="1">
      <details>
        <summary>Mensaje inyectado por SoapUI:</summary>
        <b>Headers:</b><br/>
        <pre>Sin headers</pre>
        <b>Body:</b>
        <pre>
{
    "trace": {
        "X-RqUID": "1760042019045",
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
        "X-NextDay": "2025-10-10T15:33:39",
        "X-Reverse": true
    },
    "Period": "2025-10-10T15:33:39",
    "InvoiceInfo": {
        "CodeIAC": "7709998086715",
        "InvoiceNum": "202500105",
        "Amt": 264500,
        "RqUID": "5454"
    }
}
        </pre>
      </details>
      </td>
      <td>
      <details>
        <summary>Mensaje de Respuesta:</summary>
        <b>Headers:</b><br/>
        <pre><b>X-Original-HTTP-Status-Code:</b> 408<br/><b>Server:</b> Apache-Coyote/1.1<br/><b>X-ApprovalId:</b> 0<br/><b>Connection:</b> close<br/><b>X-RqUID:</b> 1760042019045<br/><b>#status#:</b> HTTP/1.1 408 Request Timeout<br/><b>Content-Length:</b> 407<br/><b>Date:</b> Thu, 09 Oct 2025 20:34:12 GMT<br/><b>Content-Type:</b> application/json; charset=utf-8</pre>
        <b>Body:</b>
        <pre>
{
    "MsgRsHdr": {
        "Status": {
            "StatusCode": "300",
            "Severity": "Error",
            "StatusDesc": "No es posible procesar la transaccion - Problemas tecnicos. Por favor intente mas tarde.",
            "AdditionalStatus": {
                "ServerStatusCode": "91",
                "Severity": "Error",
                "StatusDesc": "User exception thrown by throw node :  - Timeout - Esperando respuesta del convenio - SrvBillAgreementStandardRollbackREST - "
            },
            "EndDt": "2025-10-09T15:34:12.7503"
        }
    }
}
        </pre>
      </details>
      </td>
      <td rowspan="1">Funciona</td>
      <td rowspan="1">Ejecutar el escenario exitoso del proyecto SoapUi y en tiempo de ejecución ajustar el puerto del backend para causar un Time out.</td>
    </tr>
    <tr>
      <td colspan="7">
      <details>
        <summary>Traza del Servicio:</summary>
        <table border="1" style="width:100%;"><tr><th>Log</th><th>DATE_EVT_TX</th><th>MSG_EVT_TX</th><th>IDE_EMS</th><th>IDE_PROVIDER</th><th>IDE_SERVICE</th><th>OPERATION_NAME</th><th>TYPE_INVOCATION</th><th>DESC_EVT_TX</th></tr><tr><td>1</td><td>20251009153343840</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;trace&quot;: {
        &quot;X-RqUID&quot;: &quot;1760042019045&quot;,
        &quot;X-Channel&quot;: &quot;CANALES&quot;,
        &quot;X-CompanyId&quot;: &quot;0002&quot;,
        &quot;X-GovIssueIdentType&quot;: &quot;CC&quot;,
        &quot;X-IdentSerialNum&quot;: &quot;79845117&quot;,
        &quot;X-Version&quot;: &quot;1.0&quot;,
        &quot;X-BankIdType&quot;: &quot;002&quot;,
        &quot;X-BankId&quot;: &quot;002&quot;,
        &quot;X-BranchId&quot;: &quot;040&quot;,
        &quot;X-BranchName&quot;: &quot;W010956GZQ27&quot;,
        &quot;X-IPAddr&quot;: &quot;192.10.20.123&quot;,
        &quot;X-KeyAcctId&quot;: &quot;2&quot;,
        &quot;X-NextDay&quot;: &quot;2025-10-10T15:33:39&quot;,
        &quot;X-Reverse&quot;: true
    },
    &quot;Period&quot;: &quot;2025-10-10T15:33:39&quot;,
    &quot;InvoiceInfo&quot;: {
        &quot;CodeIAC&quot;: &quot;7709998086715&quot;,
        &quot;InvoiceNum&quot;: &quot;202500105&quot;,
        &quot;Amt&quot;: 264500,
        &quot;RqUID&quot;: &quot;5454&quot;
    }
}</pre></details></td><td>CANALES</td><td>IBUS</td><td>SrvBillAgreementStandardPaymentFcdREST</td><td>RollbackbillAgreementPayment</td><td>WS-REST</td><td>N/A</td></tr><tr><td>2</td><td>20251009153343861</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;Period&quot;: &quot;2025-10-10T15:33:39&quot;,
    &quot;InvoiceInfo&quot;: {
        &quot;CodeIAC&quot;: &quot;7709998086715&quot;,
        &quot;InvoiceNum&quot;: &quot;202500105&quot;,
        &quot;Amt&quot;: 264500,
        &quot;RqUID&quot;: &quot;5454&quot;
    }
}</pre></details></td><td>CANALES</td><td>CONVENIO</td><td>SrvBillAgreementStandardRollbackREST</td><td>RollbackbillAgreementPayment</td><td>REST</td><td>N/A</td></tr><tr><td>4</td><td>20251009153412760</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;MsgRsHdr&quot;: {
        &quot;Status&quot;: {
            &quot;StatusCode&quot;: &quot;300&quot;,
            &quot;Severity&quot;: &quot;Error&quot;,
            &quot;StatusDesc&quot;: &quot;No es posible procesar la transaccion - Problemas tecnicos. Por favor intente mas tarde.&quot;,
            &quot;AdditionalStatus&quot;: {
                &quot;ServerStatusCode&quot;: &quot;91&quot;,
                &quot;Severity&quot;: &quot;Error&quot;,
                &quot;StatusDesc&quot;: &quot;User exception thrown by throw node :  - Timeout - Esperando respuesta del convenio - SrvBillAgreementStandardRollbackREST - &quot;
            },
            &quot;EndDt&quot;: &quot;2025-10-09T15:34:12.7503&quot;
        }
    }
}</pre></details></td><td>CANALES</td><td>IBUS</td><td>SrvBillAgreementStandardPaymentFcdREST</td><td>RollbackbillAgreementPayment</td><td>WS-REST</td><td>No es posible procesar la transaccion - Problemas tecnicos. Por favor intente mas tarde.</td></tr><tr><td colspan="9"><b>Excepción:</b> 91: User exception thrown by throw node :  - Timeout - Esperando respuesta del convenio - SrvBillAgreementStandardRollbackREST -</td></tr></table>
      </details>
      </td>
    </tr>
  </tbody>
</table>
</div>


## CP05 - ERROR CONEXION

<div class="table-responsive">
<table class="pruebas">
  <thead>
    <tr>
      <th colspan="2">CP05 - ERROR CONEXION</th>
      <th colspan="2">Fecha de Ejecución : 09/10/2025</th>
    </tr>
    <tr>
      <th colspan="2">
        URL de prueba: <b>POST https://10.200.157.5:7859/agreementsManagement/v1/Payments/Bill/Rollback</b>
      </th>
      <th>ESTADO PRUEBA</th>
      <th>OBSERVACIONES</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="1">
      <details>
        <summary>Mensaje inyectado por SoapUI:</summary>
        <b>Headers:</b><br/>
        <pre>Sin headers</pre>
        <b>Body:</b>
        <pre>
{
    "trace": {
        "X-RqUID": "1760042240324",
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
        "X-NextDay": "2025-10-10T15:37:20",
        "X-Reverse": true
    },
    "Period": "2025-10-10T15:37:20",
    "InvoiceInfo": {
        "CodeIAC": "7709998086715",
        "InvoiceNum": "202500105",
        "Amt": 264500,
        "RqUID": "5454"
    }
}
        </pre>
      </details>
      </td>
      <td>
      <details>
        <summary>Mensaje de Respuesta:</summary>
        <b>Headers:</b><br/>
        <pre><b>X-Original-HTTP-Status-Code:</b> 500<br/><b>Server:</b> Apache-Coyote/1.1<br/><b>X-ApprovalId:</b> 0<br/><b>Connection:</b> close<br/><b>X-RqUID:</b> 1760042240324<br/><b>#status#:</b> HTTP/1.1 500 Internal Server Error<br/><b>Content-Length:</b> 735<br/><b>Date:</b> Thu, 09 Oct 2025 20:37:25 GMT<br/><b>Content-Type:</b> application/json; charset=utf-8</pre>
        <b>Body:</b>
        <pre>
{
    "MsgRsHdr": {
        "Status": {
            "StatusCode": "100",
            "Severity": "Error",
            "StatusDesc": "No es posible procesar la transacción. Comuníquese con la Entidad.",
            "AdditionalStatus": {
                "ServerStatusCode": "2667",
                "Severity": "Error",
                "StatusDesc": "Failed to put message :  - co.com.bancopopular.payments.services.orq.BillAgreementStandardPayment_Orq01.MQINP.SRV.REQ -  - Single error whilst putting to a queue -  - co.com.bancopopular.payments.services.orq.BillAgreementStandardPayment_Orq01.MQINP.SRV.REQ -  - Failed to put message -  - -1 -  - MQW102 -  - 2051 -  - WMBDEVBP -  - MQINP.BILAGREEMENTSTANDARD.REV.CNV.REQ -  - co.com.bancopopular.payments.services.orq.BillAgreementStandardPayment_Orq01.MQINP.SRV.REQ - "
            },
            "EndDt": "2025-10-09T15:37:25.7726"
        }
    }
}
        </pre>
      </details>
      </td>
      <td rowspan="1">Funciona</td>
      <td rowspan="1">Ejecutar el escenario exitoso del proyecto SoapUi después de haber inhibido la cola  MQINP.BILAGREEMENTSTANDARD.REV.CNV.REQ del especifico SrvBillAgreementStandardRollbackREST.</td>
    </tr>
    <tr>
      <td colspan="7">
      <details>
        <summary>Traza del Servicio:</summary>
        <table border="1" style="width:100%;"><tr><th>Log</th><th>DATE_EVT_TX</th><th>MSG_EVT_TX</th><th>IDE_EMS</th><th>IDE_PROVIDER</th><th>IDE_SERVICE</th><th>OPERATION_NAME</th><th>TYPE_INVOCATION</th><th>DESC_EVT_TX</th></tr><tr><td>1</td><td>20251009153725010</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;trace&quot;: {
        &quot;X-RqUID&quot;: &quot;1760042240324&quot;,
        &quot;X-Channel&quot;: &quot;CANALES&quot;,
        &quot;X-CompanyId&quot;: &quot;0002&quot;,
        &quot;X-GovIssueIdentType&quot;: &quot;CC&quot;,
        &quot;X-IdentSerialNum&quot;: &quot;79845117&quot;,
        &quot;X-Version&quot;: &quot;1.0&quot;,
        &quot;X-BankIdType&quot;: &quot;002&quot;,
        &quot;X-BankId&quot;: &quot;002&quot;,
        &quot;X-BranchId&quot;: &quot;040&quot;,
        &quot;X-BranchName&quot;: &quot;W010956GZQ27&quot;,
        &quot;X-IPAddr&quot;: &quot;192.10.20.123&quot;,
        &quot;X-KeyAcctId&quot;: &quot;2&quot;,
        &quot;X-NextDay&quot;: &quot;2025-10-10T15:37:20&quot;,
        &quot;X-Reverse&quot;: true
    },
    &quot;Period&quot;: &quot;2025-10-10T15:37:20&quot;,
    &quot;InvoiceInfo&quot;: {
        &quot;CodeIAC&quot;: &quot;7709998086715&quot;,
        &quot;InvoiceNum&quot;: &quot;202500105&quot;,
        &quot;Amt&quot;: 264500,
        &quot;RqUID&quot;: &quot;5454&quot;
    }
}</pre></details></td><td>CANALES</td><td>IBUS</td><td>SrvBillAgreementStandardPaymentFcdREST</td><td>RollbackbillAgreementPayment</td><td>WS-REST</td><td>N/A</td></tr><tr><td>4</td><td>20251009153725781</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;MsgRsHdr&quot;: {
        &quot;Status&quot;: {
            &quot;StatusCode&quot;: &quot;100&quot;,
            &quot;Severity&quot;: &quot;Error&quot;,
            &quot;StatusDesc&quot;: &quot;No es posible procesar la transacción. Comuníquese con la Entidad.&quot;,
            &quot;AdditionalStatus&quot;: {
                &quot;ServerStatusCode&quot;: &quot;2667&quot;,
                &quot;Severity&quot;: &quot;Error&quot;,
                &quot;StatusDesc&quot;: &quot;Failed to put message :  - co.com.bancopopular.payments.services.orq.BillAgreementStandardPayment_Orq01.MQINP.SRV.REQ -  - Single error whilst putting to a queue -  - co.com.bancopopular.payments.services.orq.BillAgreementStandardPayment_Orq01.MQINP.SRV.REQ -  - Failed to put message -  - -1 -  - MQW102 -  - 2051 -  - WMBDEVBP -  - MQINP.BILAGREEMENTSTANDARD.REV.CNV.REQ -  - co.com.bancopopular.payments.services.orq.BillAgreementStandardPayment_Orq01.MQINP.SRV.REQ - &quot;
            },
            &quot;EndDt&quot;: &quot;2025-10-09T15:37:25.7726&quot;
        }
    }
}</pre></details></td><td>CANALES</td><td>IBUS</td><td>SrvBillAgreementStandardPaymentFcdREST</td><td>RollbackbillAgreementPayment</td><td>WS-REST</td><td>No es posible procesar la transacción. Comuníquese con la Entidad.</td></tr><tr><td colspan="9"><b>Excepción:</b> 2667: Failed to put message :  - co.com.bancopopular.payments.services.orq.BillAgreementStandardPayment_Orq01.MQINP.SRV.REQ -  - Single error whilst putting to a queue -  - co.com.bancopopular.payments.services.orq.BillAgreementStandardPayment_Orq01.MQINP.SRV.REQ -  - Failed to put message -  - -1 -  - MQW102 -  - 2051 -  - WMBDEVBP -  - MQINP.BILAGREEMENTSTANDARD.REV.CNV.REQ -  - co.com.bancopopular.payments.services.orq.BillAgreementStandardPayment_Orq01.MQINP.SRV.REQ -</td></tr></table>
      </details>
      </td>
    </tr>
  </tbody>
</table>
</div>


## CP06 - ERROR APLICACION

<div class="table-responsive">
<table class="pruebas">
  <thead>
    <tr>
      <th colspan="2">CP06 - ERROR APLICACION</th>
      <th colspan="2">Fecha de Ejecución : 09/10/2025</th>
    </tr>
    <tr>
      <th colspan="2">
        URL de prueba: <b>POST https://10.200.157.5:7859/agreementsManagement/v1/Payments/Bill/Rollback</b>
      </th>
      <th>ESTADO PRUEBA</th>
      <th>OBSERVACIONES</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="1">
      <details>
        <summary>Mensaje inyectado por SoapUI:</summary>
        <b>Headers:</b><br/>
        <pre>Sin headers</pre>
        <b>Body:</b>
        <pre>
{
    "trace": {
        "X-RqUID": "1760042685482",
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
        "X-NextDay": "2025-10-10T15:44:45",
        "X-Reverse": true
    },
    "Period": "2025-10-10T15:44:45",
    "InvoiceInfo": {
        "CodeIAC": "7709998086715",
        "InvoiceNum": "202500105",
        "Amt": 264500,
        "RqUID": "5454"
    }
}
        </pre>
      </details>
      </td>
      <td>
      <details>
        <summary>Mensaje de Respuesta:</summary>
        <b>Headers:</b><br/>
        <pre><b>X-Original-HTTP-Status-Code:</b> 501<br/><b>Server:</b> Apache-Coyote/1.1<br/><b>X-ApprovalId:</b> 0<br/><b>Connection:</b> close<br/><b>X-RqUID:</b> 1760042685482<br/><b>#status#:</b> HTTP/1.1 501 Not Implemented<br/><b>Content-Length:</b> 520<br/><b>Date:</b> Thu, 09 Oct 2025 20:44:53 GMT<br/><b>Content-Type:</b> application/json; charset=utf-8</pre>
        <b>Body:</b>
        <pre>
{
    "MsgRsHdr": {
        "Status": {
            "StatusCode": "300",
            "Severity": "Error",
            "StatusDesc": "No es posible procesar la transaccion - Problemas tecnicos. Por favor intente mas tarde.",
            "AdditionalStatus": {
                "ServerStatusCode": "3",
                "Severity": "Error",
                "StatusDesc": "User exception thrown by throw node :  - co.com.bancopopular.payments.fcd.rest.SrvBillAgreementPaymentFcdREST_REQ.RLGetConfigParams -  - User exception thrown by throw node -  - No hay archivo de configuración en WSRR para aplicación. - "
            },
            "EndDt": "2025-10-09T15:44:53.0240"
        }
    }
}
        </pre>
      </details>
      </td>
      <td rowspan="1">Funciona</td>
      <td rowspan="1">Ejecutar el escenario exitoso o de error del proyecto SoapUi, sin archivo de configuración en WSRR.</td>
    </tr>
    <tr>
      <td colspan="7">
      <details>
        <summary>Traza del Servicio:</summary>
        <table border="1" style="width:100%;"><tr><th>Log</th><th>DATE_EVT_TX</th><th>MSG_EVT_TX</th><th>IDE_EMS</th><th>IDE_PROVIDER</th><th>IDE_SERVICE</th><th>OPERATION_NAME</th><th>TYPE_INVOCATION</th><th>DESC_EVT_TX</th></tr><tr><td colspan="9"><b>Excepción:</b> 3: User exception thrown by throw node :  - co.com.bancopopular.payments.fcd.rest.SrvBillAgreementPaymentFcdREST_REQ.RLGetConfigParams -  - User exception thrown by throw node -  - No hay archivo de configuración en WSRR para aplicación. -</td></tr></table>
      </details>
      </td>
    </tr>
  </tbody>
</table>
</div>

</body>
</html>