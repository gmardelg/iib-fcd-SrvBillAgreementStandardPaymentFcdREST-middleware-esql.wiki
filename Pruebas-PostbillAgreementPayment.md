<body>
<h1>Reporte de pruebas operación PostbillAgreementPayment</h1>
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
        URL de prueba: <b>POST https://10.200.157.6:7860/agreementsManagement/v1/Payments/Agreement/Notify</b>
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
        </pre>
      </details>
      </td>
      <td>
      <details>
        <summary>Mensaje de Respuesta:</summary>
        <b>Headers:</b><br/>
        <pre><b>X-Original-HTTP-Status-Code:</b> 201<br/><b>Server:</b> Apache-Coyote/1.1<br/><b>X-ApprovalId:</b> 2025-690936<br/><b>X-RqUID:</b> 1760032602754<br/><b>#status#:</b> HTTP/1.1 201 Created<br/><b>Content-Length:</b> 227<br/><b>Date:</b> Thu, 09 Oct 2025 17:56:49 GMT<br/><b>Content-Type:</b> application/json; charset=utf-8</pre>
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
            "EndDt": "2025-10-09T12:56:49:14"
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
        <table border="1" style="width:100%;"><tr><th>Log</th><th>DATE_EVT_TX</th><th>MSG_EVT_TX</th><th>IDE_EMS</th><th>IDE_PROVIDER</th><th>IDE_SERVICE</th><th>OPERATION_NAME</th><th>TYPE_INVOCATION</th><th>DESC_EVT_TX</th></tr><tr><td>1</td><td>20251009125642815</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;trace&quot;: {
        &quot;X-RqUID&quot;: &quot;1760032602754&quot;,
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
        &quot;X-NextDay&quot;: &quot;2025-10-10T12:56:42&quot;
    },
    &quot;Period&quot;: &quot;2025-10-10T12:56:42&quot;,
    &quot;InvoiceInfo&quot;: {
        &quot;AgrmId&quot;: &quot;3356&quot;,
        &quot;SvcId&quot;: &quot;RB00&quot;,
        &quot;InvoiceNum&quot;: &quot;202500105&quot;,
        &quot;Amt&quot;: 264500,
        &quot;CodeIAC&quot;: &quot;7709998086715&quot;,
        &quot;ExpDt&quot;: &quot;2025-01-24&quot;,
        &quot;PmtType&quot;: &quot;EF&quot;,
        &quot;ChType&quot;: &quot;BPOP&quot;
    },
    &quot;PmtReferences&quot;: [
        {
            &quot;Reference1&quot;: &quot;202500105&quot;,
            &quot;Reference2&quot;: &quot;Prueba2&quot;,
            &quot;Reference3&quot;: &quot;Prueba3&quot;,
            &quot;Reference4&quot;: &quot;Prueba4&quot;,
            &quot;Reference5&quot;: &quot;Prueba5&quot;
        }
    ],
    &quot;CustId&quot;: {
        &quot;CustIdentType&quot;: &quot;1&quot;,
        &quot;CustIdentNum&quot;: &quot;*****6212&quot;
    },
    &quot;PersonInfo&quot;: {
        &quot;CustId&quot;: {
            &quot;CustIdentType&quot;: &quot;1&quot;,
            &quot;CustIdentNum&quot;: &quot;*****6212&quot;
        },
        &quot;CustName&quot;: {
            &quot;FirstName&quot;: &quot;Andres&quot;,
            &quot;MiddleName&quot;: &quot;Felipe&quot;,
            &quot;LastName&quot;: &quot;Arias&quot;,
            &quot;SecondLastName&quot;: &quot;Gonzalez&quot;
        },
        &quot;Addr1&quot;: &quot;Car. 3#12-28&quot;,
        &quot;Desc&quot;: &quot;Cuenta de nomina&quot;
    },
    &quot;AdditionalData&quot;: {
        &quot;CustId&quot;: {
            &quot;CustIdentType&quot;: &quot;0&quot;,
            &quot;CustIdentNum&quot;: &quot;********8713&quot;
        },
        &quot;CustName&quot;: {
            &quot;Names&quot;: &quot;Empresa&quot;,
            &quot;Surnames&quot;: &quot;Empresa&quot;
        },
        &quot;Addr1&quot;: &quot;Car. 3A#17-28&quot;
    }
}</pre></details></td><td>CANALES</td><td>IBUS</td><td>SrvBillAgreementStandardPaymentFcdREST</td><td>PostbillAgreementPayment</td><td>WS-REST</td><td>N/A</td></tr><tr><td>2</td><td>20251009125642825</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_REQ_ENV fcub=&quot;http://fcubs.ofss.com/service/FCUBSRTService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;CNL&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;1760032602754&lt;/MSGID&gt;
         &lt;USERID&gt;CHNLUSER1&lt;/USERID&gt;
         &lt;BRANCH&gt;040&lt;/BRANCH&gt;
         &lt;SERVICE&gt;FCUBSUPService&lt;/SERVICE&gt;
         &lt;OPERATION&gt;CreateMMCollection&lt;/OPERATION&gt;
         &lt;SOURCE_OPERATION&gt;CreateMMCollection&lt;/SOURCE_OPERATION&gt;
         &lt;SOURCE_USERID&gt;****5117&lt;/SOURCE_USERID&gt;
         &lt;ADDL&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;CUTOFFSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;002&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SSUPERVISION&lt;/NAME&gt;
               &lt;VALUE&gt;2&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;TERMINAL&lt;/NAME&gt;
               &lt;VALUE&gt;192.10.20.123&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;XREF&lt;/NAME&gt;
               &lt;VALUE&gt;1760032602754&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Coll-Services-Master&gt;
            &lt;XREF&gt;1760032602754&lt;/XREF&gt;
            &lt;PRDCODE&gt;RB00&lt;/PRDCODE&gt;
            &lt;Coll-Services&gt;
               &lt;AGMNTID&gt;3356&lt;/AGMNTID&gt;
               &lt;BILLNO&gt;202500105&lt;/BILLNO&gt;
               &lt;BILLCCY&gt;COP&lt;/BILLCCY&gt;
               &lt;BILDUEDT&gt;2025-10-10&lt;/BILDUEDT&gt;
               &lt;CONSUMERNO/&gt;
               &lt;BILLAMT&gt;264500&lt;/BILLAMT&gt;
               &lt;AMTPD&gt;264500&lt;/AMTPD&gt;
            &lt;/Coll-Services&gt;
            &lt;Msettlement-Details&gt;
               &lt;STTLMODE&gt;TLR&lt;/STTLMODE&gt;
               &lt;STTLCCY&gt;COP&lt;/STTLCCY&gt;
               &lt;STTLAMT&gt;264500&lt;/STTLAMT&gt;
            &lt;/Msettlement-Details&gt;
            &lt;Reference-Details&gt;
               &lt;REFERENCE1&gt;202500105&lt;/REFERENCE1&gt;
               &lt;REFERENCE2&gt;Prueba2&lt;/REFERENCE2&gt;
               &lt;REFERENCE3&gt;Prueba3&lt;/REFERENCE3&gt;
               &lt;REFERENCE4&gt;Prueba4&lt;/REFERENCE4&gt;
               &lt;REFERENCE5&gt;Prueba5&lt;/REFERENCE5&gt;
            &lt;/Reference-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;FECHA_LIMITE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;2025-01-24&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_DOC_CONTRIBUYENTE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;1&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DOCUMENTO_CONTRIBUYENTE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;*****6212&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_IDENTIFICACION&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;1&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NUMERO_IDENTIFICACION&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;*****6212&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;PRIMER_NOMBRE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Andres&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;SEGUNDO_NOMBRE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Felipe&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;PRIMER_APELLIDO&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Arias&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;SEGUNDO_APELLIDO&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Gonzalez&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DIRECCION_DEPOSITANTE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Car. 3#12-28&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;ORIGEN_FONDOS&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Cuenta de nomina&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_ID_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;0&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NUMERO_ID_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;********8713&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NOMBRES_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Empresa&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;APELLIDOS_DE_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Empresa&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DIRECCION_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Car. 3A#17-28&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
         &lt;/Coll-Services-Master&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_REQ_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>SrvCreateMMCollectionStandard</td><td>CreateMMCollection</td><td>JMS</td><td>N/A</td></tr><tr><td>2</td><td>20251009125642831</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_REQ_ENV fcub=&quot;http://fcubs.ofss.com/service/FCUBSRTService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;CNL&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;1760032602754&lt;/MSGID&gt;
         &lt;CORRELID&gt;414d5120574d42444556425020202020687c6bbd2db9eb09&lt;/CORRELID&gt;
         &lt;USERID&gt;CHNLUSER1&lt;/USERID&gt;
         &lt;BRANCH&gt;040&lt;/BRANCH&gt;
         &lt;SERVICE&gt;FCUBSUPService&lt;/SERVICE&gt;
         &lt;OPERATION&gt;CreateMMCollection&lt;/OPERATION&gt;
         &lt;SOURCE_OPERATION&gt;CreateMMCollection&lt;/SOURCE_OPERATION&gt;
         &lt;SOURCE_USERID&gt;****5117&lt;/SOURCE_USERID&gt;
         &lt;ADDL&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;CUTOFFSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;002&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SSUPERVISION&lt;/NAME&gt;
               &lt;VALUE&gt;2&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;TERMINAL&lt;/NAME&gt;
               &lt;VALUE&gt;192.10.20.123&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;XREF&lt;/NAME&gt;
               &lt;VALUE&gt;1760032602754&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Coll-Services-Master&gt;
            &lt;XREF&gt;1760032602754&lt;/XREF&gt;
            &lt;PRDCODE&gt;RB00&lt;/PRDCODE&gt;
            &lt;Coll-Services&gt;
               &lt;AGMNTID&gt;3356&lt;/AGMNTID&gt;
               &lt;BILLNO&gt;202500105&lt;/BILLNO&gt;
               &lt;BILLCCY&gt;COP&lt;/BILLCCY&gt;
               &lt;BILDUEDT&gt;2025-10-10&lt;/BILDUEDT&gt;
               &lt;CONSUMERNO/&gt;
               &lt;BILLAMT&gt;264500&lt;/BILLAMT&gt;
               &lt;AMTPD&gt;264500&lt;/AMTPD&gt;
            &lt;/Coll-Services&gt;
            &lt;Msettlement-Details&gt;
               &lt;STTLMODE&gt;TLR&lt;/STTLMODE&gt;
               &lt;STTLCCY&gt;COP&lt;/STTLCCY&gt;
               &lt;STTLAMT&gt;264500&lt;/STTLAMT&gt;
            &lt;/Msettlement-Details&gt;
            &lt;Reference-Details&gt;
               &lt;REFERENCE1&gt;202500105&lt;/REFERENCE1&gt;
               &lt;REFERENCE2&gt;Prueba2&lt;/REFERENCE2&gt;
               &lt;REFERENCE3&gt;Prueba3&lt;/REFERENCE3&gt;
               &lt;REFERENCE4&gt;Prueba4&lt;/REFERENCE4&gt;
               &lt;REFERENCE5&gt;Prueba5&lt;/REFERENCE5&gt;
            &lt;/Reference-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;FECHA_LIMITE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;2025-01-24&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_DOC_CONTRIBUYENTE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;1&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DOCUMENTO_CONTRIBUYENTE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;*****6212&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_IDENTIFICACION&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;1&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NUMERO_IDENTIFICACION&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;*****6212&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;PRIMER_NOMBRE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Andres&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;SEGUNDO_NOMBRE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Felipe&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;PRIMER_APELLIDO&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Arias&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;SEGUNDO_APELLIDO&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Gonzalez&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DIRECCION_DEPOSITANTE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Car. 3#12-28&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;ORIGEN_FONDOS&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Cuenta de nomina&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_ID_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;0&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NUMERO_ID_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;********8713&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NOMBRES_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Empresa&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;APELLIDOS_DE_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Empresa&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DIRECCION_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Car. 3A#17-28&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
         &lt;/Coll-Services-Master&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_REQ_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>AdapterJMSRequest</td><td>AdapterJMS</td><td>JMS</td><td>N/A</td></tr><tr><td>3</td><td>20251009125643335</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_RES_ENV xmlns=&quot;http://fcubs.ofss.com/service/FCUBSUPService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;FLEXCUBE&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;1760032602754&lt;/MSGID&gt;
         &lt;CORRELID&gt;414d5120574d42444556425020202020687c6bbd2db9eb09&lt;/CORRELID&gt;
         &lt;USERID&gt;CHNLUSER1&lt;/USERID&gt;
         &lt;BRANCH&gt;040&lt;/BRANCH&gt;
         &lt;SERVICE&gt;FCUBSUPService&lt;/SERVICE&gt;
         &lt;OPERATION&gt;CreateMMCollection&lt;/OPERATION&gt;
         &lt;SOURCE_USERID&gt;****5117&lt;/SOURCE_USERID&gt;
         &lt;DESTINATION&gt;CNL&lt;/DESTINATION&gt;
         &lt;MULTITRIPID&gt;6252820008812607&lt;/MULTITRIPID&gt;
         &lt;FUNCTIONID&gt;UPGMLSTL&lt;/FUNCTIONID&gt;
         &lt;ACTION&gt;NEW&lt;/ACTION&gt;
         &lt;MSGSTAT&gt;SUCCESS&lt;/MSGSTAT&gt;
         &lt;ADDL&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;CUTOFFSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;002&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SERVERSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;HOST&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SSUPERVISION&lt;/NAME&gt;
               &lt;VALUE&gt;2&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;TERMINAL&lt;/NAME&gt;
               &lt;VALUE&gt;192.10.20.123&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;XREF&lt;/NAME&gt;
               &lt;VALUE&gt;1760032602754&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Coll-Services-Master&gt;
            &lt;CONTREFNO&gt;040RB00O98044005&lt;/CONTREFNO&gt;
            &lt;PRDCODE&gt;RB00&lt;/PRDCODE&gt;
            &lt;XREF&gt;1760032602754&lt;/XREF&gt;
            &lt;MAKERID&gt;CHNLUSER1&lt;/MAKERID&gt;
            &lt;MAKERSTAMP&gt;2025-10-09 12:56:43&lt;/MAKERSTAMP&gt;
            &lt;CHECKERID&gt;CHNLUSER1&lt;/CHECKERID&gt;
            &lt;CHECKERSTAMP&gt;2025-10-09 12:56:43&lt;/CHECKERSTAMP&gt;
            &lt;AUTHSTAT&gt;A&lt;/AUTHSTAT&gt;
            &lt;CONTSTAT&gt;A&lt;/CONTSTAT&gt;
            &lt;BILLCCY&gt;COP&lt;/BILLCCY&gt;
            &lt;DENOMAMT&gt;264500&lt;/DENOMAMT&gt;
            &lt;Coll-Services&gt;
               &lt;COLLSTAT&gt;P&lt;/COLLSTAT&gt;
               &lt;CONTREFNO&gt;040RB00O98044005&lt;/CONTREFNO&gt;
               &lt;AGMNTID&gt;3356&lt;/AGMNTID&gt;
               &lt;MODEOFACCESS&gt;F&lt;/MODEOFACCESS&gt;
               &lt;BILDUEDT&gt;2025-10-10&lt;/BILDUEDT&gt;
               &lt;BILLCCY&gt;COP&lt;/BILLCCY&gt;
               &lt;BILLAMT&gt;264500&lt;/BILLAMT&gt;
               &lt;BILLNO&gt;202500105&lt;/BILLNO&gt;
               &lt;LCYAMT&gt;264500&lt;/LCYAMT&gt;
               &lt;NETAMT&gt;264500&lt;/NETAMT&gt;
               &lt;READJAMT&gt;0&lt;/READJAMT&gt;
               &lt;CUSTACNO&gt;259095909&lt;/CUSTACNO&gt;
               &lt;CUSTACNCCY&gt;COP&lt;/CUSTACNCCY&gt;
               &lt;CUSTNO&gt;000094118&lt;/CUSTNO&gt;
               &lt;CUSTACNBRN&gt;733&lt;/CUSTACNBRN&gt;
               &lt;AMTPD&gt;264500&lt;/AMTPD&gt;
               &lt;CHAR_FIELD11&gt;CR 44 No 38 11&lt;/CHAR_FIELD11&gt;
               &lt;CHAR_FIELD13&gt;38901020061&lt;/CHAR_FIELD13&gt;
            &lt;/Coll-Services&gt;
            &lt;Details&gt;
               &lt;STTLMODE&gt;TLR&lt;/STTLMODE&gt;
               &lt;STTLCCY&gt;COP&lt;/STTLCCY&gt;
               &lt;STTLAMT&gt;264500&lt;/STTLAMT&gt;
               &lt;STTLBRN&gt;040&lt;/STTLBRN&gt;
            &lt;/Details&gt;
         &lt;/Coll-Services-Master&gt;
         &lt;FCUBS_WARNING_RESP&gt;
            &lt;WARNING&gt;
               &lt;WCODE&gt;ST-ACC-BRN&lt;/WCODE&gt;
               &lt;WDESC&gt;040&lt;/WDESC&gt;
            &lt;/WARNING&gt;
            &lt;WARNING&gt;
               &lt;WCODE&gt;WF-2011&lt;/WCODE&gt;
               &lt;WDESC&gt;La transacción se ha completado correctamente&lt;/WDESC&gt;
            &lt;/WARNING&gt;
         &lt;/FCUBS_WARNING_RESP&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_RES_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>AdapterJMSResponse</td><td>AdapterJMS</td><td>JMS</td><td>N/A</td></tr><tr><td>3</td><td>20251009125643344</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_RES_ENV xmlns=&quot;http://fcubs.ofss.com/service/FCUBSUPService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;FLEXCUBE&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;1760032602754&lt;/MSGID&gt;
         &lt;CORRELID&gt;414d5120574d42444556425020202020687c6bbd2db9eb09&lt;/CORRELID&gt;
         &lt;USERID&gt;CHNLUSER1&lt;/USERID&gt;
         &lt;BRANCH&gt;040&lt;/BRANCH&gt;
         &lt;SERVICE&gt;FCUBSUPService&lt;/SERVICE&gt;
         &lt;OPERATION&gt;CreateMMCollection&lt;/OPERATION&gt;
         &lt;SOURCE_USERID&gt;****5117&lt;/SOURCE_USERID&gt;
         &lt;DESTINATION&gt;CNL&lt;/DESTINATION&gt;
         &lt;MULTITRIPID&gt;6252820008812607&lt;/MULTITRIPID&gt;
         &lt;FUNCTIONID&gt;UPGMLSTL&lt;/FUNCTIONID&gt;
         &lt;ACTION&gt;NEW&lt;/ACTION&gt;
         &lt;MSGSTAT&gt;SUCCESS&lt;/MSGSTAT&gt;
         &lt;ADDL&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;CUTOFFSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;002&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SERVERSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;HOST&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SSUPERVISION&lt;/NAME&gt;
               &lt;VALUE&gt;2&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;TERMINAL&lt;/NAME&gt;
               &lt;VALUE&gt;192.10.20.123&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;XREF&lt;/NAME&gt;
               &lt;VALUE&gt;1760032602754&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Coll-Services-Master&gt;
            &lt;CONTREFNO&gt;040RB00O98044005&lt;/CONTREFNO&gt;
            &lt;PRDCODE&gt;RB00&lt;/PRDCODE&gt;
            &lt;XREF&gt;1760032602754&lt;/XREF&gt;
            &lt;MAKERID&gt;CHNLUSER1&lt;/MAKERID&gt;
            &lt;MAKERSTAMP&gt;2025-10-09 12:56:43&lt;/MAKERSTAMP&gt;
            &lt;CHECKERID&gt;CHNLUSER1&lt;/CHECKERID&gt;
            &lt;CHECKERSTAMP&gt;2025-10-09 12:56:43&lt;/CHECKERSTAMP&gt;
            &lt;AUTHSTAT&gt;A&lt;/AUTHSTAT&gt;
            &lt;CONTSTAT&gt;A&lt;/CONTSTAT&gt;
            &lt;BILLCCY&gt;COP&lt;/BILLCCY&gt;
            &lt;DENOMAMT&gt;264500&lt;/DENOMAMT&gt;
            &lt;Coll-Services&gt;
               &lt;COLLSTAT&gt;P&lt;/COLLSTAT&gt;
               &lt;CONTREFNO&gt;040RB00O98044005&lt;/CONTREFNO&gt;
               &lt;AGMNTID&gt;3356&lt;/AGMNTID&gt;
               &lt;MODEOFACCESS&gt;F&lt;/MODEOFACCESS&gt;
               &lt;BILDUEDT&gt;2025-10-10&lt;/BILDUEDT&gt;
               &lt;BILLCCY&gt;COP&lt;/BILLCCY&gt;
               &lt;BILLAMT&gt;264500&lt;/BILLAMT&gt;
               &lt;BILLNO&gt;202500105&lt;/BILLNO&gt;
               &lt;LCYAMT&gt;264500&lt;/LCYAMT&gt;
               &lt;NETAMT&gt;264500&lt;/NETAMT&gt;
               &lt;READJAMT&gt;0&lt;/READJAMT&gt;
               &lt;CUSTACNO&gt;259095909&lt;/CUSTACNO&gt;
               &lt;CUSTACNCCY&gt;COP&lt;/CUSTACNCCY&gt;
               &lt;CUSTNO&gt;000094118&lt;/CUSTNO&gt;
               &lt;CUSTACNBRN&gt;733&lt;/CUSTACNBRN&gt;
               &lt;AMTPD&gt;264500&lt;/AMTPD&gt;
               &lt;CHAR_FIELD11&gt;CR 44 No 38 11&lt;/CHAR_FIELD11&gt;
               &lt;CHAR_FIELD13&gt;38901020061&lt;/CHAR_FIELD13&gt;
            &lt;/Coll-Services&gt;
            &lt;Details&gt;
               &lt;STTLMODE&gt;TLR&lt;/STTLMODE&gt;
               &lt;STTLCCY&gt;COP&lt;/STTLCCY&gt;
               &lt;STTLAMT&gt;264500&lt;/STTLAMT&gt;
               &lt;STTLBRN&gt;040&lt;/STTLBRN&gt;
            &lt;/Details&gt;
         &lt;/Coll-Services-Master&gt;
         &lt;FCUBS_WARNING_RESP&gt;
            &lt;WARNING&gt;
               &lt;WCODE&gt;ST-ACC-BRN&lt;/WCODE&gt;
               &lt;WDESC&gt;040&lt;/WDESC&gt;
            &lt;/WARNING&gt;
            &lt;WARNING&gt;
               &lt;WCODE&gt;WF-2011&lt;/WCODE&gt;
               &lt;WDESC&gt;La transacción se ha completado correctamente&lt;/WDESC&gt;
            &lt;/WARNING&gt;
         &lt;/FCUBS_WARNING_RESP&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_RES_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>SrvCreateMMCollectionStandard</td><td>CreateMMCollection</td><td>JMS</td><td>N/A</td></tr><tr><td>2</td><td>20251009125644342</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;Period&quot;: &quot;2025-10-10T12:56:42&quot;,
    &quot;InvoiceInfo&quot;: {
        &quot;AgrmId&quot;: &quot;3356&quot;,
        &quot;SvcId&quot;: &quot;RB00&quot;,
        &quot;InvoiceNum&quot;: &quot;202500105&quot;,
        &quot;Amt&quot;: 264500,
        &quot;CodeIAC&quot;: &quot;7709998086715&quot;,
        &quot;ExpDt&quot;: &quot;2025-01-24&quot;,
        &quot;PmtType&quot;: &quot;EF&quot;,
        &quot;ChType&quot;: &quot;BPOP&quot;
    },
    &quot;PmtReferences&quot;: [
        {
            &quot;Reference1&quot;: &quot;202500105&quot;,
            &quot;Reference2&quot;: &quot;Prueba2&quot;,
            &quot;Reference3&quot;: &quot;Prueba3&quot;,
            &quot;Reference4&quot;: &quot;Prueba4&quot;,
            &quot;Reference5&quot;: &quot;Prueba5&quot;
        }
    ],
    &quot;CustId&quot;: {
        &quot;CustIdentType&quot;: &quot;1&quot;,
        &quot;CustIdentNum&quot;: &quot;*****6212&quot;
    },
    &quot;PersonInfo&quot;: {
        &quot;CustId&quot;: {
            &quot;CustIdentType&quot;: &quot;1&quot;,
            &quot;CustIdentNum&quot;: &quot;*****6212&quot;
        },
        &quot;CustName&quot;: {
            &quot;FirstName&quot;: &quot;Andres&quot;,
            &quot;MiddleName&quot;: &quot;Felipe&quot;,
            &quot;LastName&quot;: &quot;Arias&quot;,
            &quot;SecondLastName&quot;: &quot;Gonzalez&quot;
        },
        &quot;Addr1&quot;: &quot;Car. 3#12-28&quot;,
        &quot;Desc&quot;: &quot;Cuenta de nomina&quot;
    },
    &quot;AdditionalData&quot;: {
        &quot;CustId&quot;: {
            &quot;CustIdentType&quot;: &quot;0&quot;,
            &quot;CustIdentNum&quot;: &quot;********8713&quot;
        },
        &quot;CustName&quot;: {
            &quot;Names&quot;: &quot;Empresa&quot;,
            &quot;Surnames&quot;: &quot;Empresa&quot;
        },
        &quot;Addr1&quot;: &quot;Car. 3A#17-28&quot;
    }
}</pre></details></td><td>CANALES</td><td>CONVENIO</td><td>SrvBillAgreementStandardPaymentREST</td><td>PostbillAgreementPayment</td><td>REST</td><td>N/A</td></tr><tr><td>3</td><td>20251009125649144</td><td><details><summary>Ver Traza</summary><pre>{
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
            &quot;EndDt&quot;: &quot;2025-10-09T12:56:49.0344549-05:00&quot;
        }
    }
}</pre></details></td><td>CANALES</td><td>CONVENIO</td><td>SrvBillAgreementStandardPaymentREST</td><td>PostbillAgreementPayment</td><td>REST</td><td>N/A</td></tr><tr><td>4</td><td>20251009125649149</td><td><details><summary>Ver Traza</summary><pre>{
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
            &quot;EndDt&quot;: &quot;2025-10-09T12:56:49:14&quot;
        }
    }
}</pre></details></td><td>CANALES</td><td>IBUS</td><td>SrvBillAgreementStandardPaymentFcdREST</td><td>PostbillAgreementPayment</td><td>WS-REST</td><td>Transacción Exitosa</td></tr></table>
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
        URL de prueba: <b>POST https://10.200.157.5:7859/agreementsManagement/v1/Payments/Agreement/Notify</b>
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
        "X-RqUID": "1760036361858",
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
        "X-NextDay": "2025-10-10T13:59:21"
    },
    "Period": "2025-10-10T13:59:21",
    "InvoiceInfo": {
        "AgrmId": "3356",
        "SvcId": "RB00",
        "InvoiceNum": "202422421",
        "Amt": 25100,
        "CodeIAC": "7709998086715",
        "ExpDt": "2025-01-24",
        "PmtType": "CH"
    },
    "PmtReferences": [
        {
            "Reference1": "202422421"
        }
    ]
}
        </pre>
      </details>
      </td>
      <td>
      <details>
        <summary>Mensaje de Respuesta:</summary>
        <b>Headers:</b><br/>
        <pre><b>X-Original-HTTP-Status-Code:</b> 206<br/><b>Server:</b> Apache-Coyote/1.1<br/><b>X-ApprovalId:</b> 0<br/><b>X-RqUID:</b> 1760036361858<br/><b>#status#:</b> HTTP/1.1 206 Partial Content<br/><b>Content-Length:</b> 277<br/><b>Date:</b> Thu, 09 Oct 2025 18:59:29 GMT<br/><b>Content-Type:</b> application/json; charset=utf-8</pre>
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
                "StatusDesc": "Factura ya pagada"
            },
            "EndDt": "2025-10-09T13:59:28:81"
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
        <table border="1" style="width:100%;"><tr><th>Log</th><th>DATE_EVT_TX</th><th>MSG_EVT_TX</th><th>IDE_EMS</th><th>IDE_PROVIDER</th><th>IDE_SERVICE</th><th>OPERATION_NAME</th><th>TYPE_INVOCATION</th><th>DESC_EVT_TX</th></tr><tr><td>1</td><td>20251009135926681</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;trace&quot;: {
        &quot;X-RqUID&quot;: &quot;1760036361858&quot;,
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
        &quot;X-NextDay&quot;: &quot;2025-10-10T13:59:21&quot;
    },
    &quot;Period&quot;: &quot;2025-10-10T13:59:21&quot;,
    &quot;InvoiceInfo&quot;: {
        &quot;AgrmId&quot;: &quot;3356&quot;,
        &quot;SvcId&quot;: &quot;RB00&quot;,
        &quot;InvoiceNum&quot;: &quot;202422421&quot;,
        &quot;Amt&quot;: 25100,
        &quot;CodeIAC&quot;: &quot;7709998086715&quot;,
        &quot;ExpDt&quot;: &quot;2025-01-24&quot;,
        &quot;PmtType&quot;: &quot;CH&quot;
    },
    &quot;PmtReferences&quot;: [
        {
            &quot;Reference1&quot;: &quot;202422421&quot;
        }
    ]
}</pre></details></td><td>CANALES</td><td>IBUS</td><td>SrvBillAgreementStandardPaymentFcdREST</td><td>PostbillAgreementPayment</td><td>WS-REST</td><td>N/A</td></tr><tr><td>2</td><td>20251009135926697</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_REQ_ENV fcub=&quot;http://fcubs.ofss.com/service/FCUBSRTService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;CNL&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;1760036361858&lt;/MSGID&gt;
         &lt;USERID&gt;CHNLUSER1&lt;/USERID&gt;
         &lt;BRANCH&gt;040&lt;/BRANCH&gt;
         &lt;SERVICE&gt;FCUBSUPService&lt;/SERVICE&gt;
         &lt;OPERATION&gt;CreateMMCollection&lt;/OPERATION&gt;
         &lt;SOURCE_OPERATION&gt;CreateMMCollection&lt;/SOURCE_OPERATION&gt;
         &lt;SOURCE_USERID&gt;****5117&lt;/SOURCE_USERID&gt;
         &lt;ADDL&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;CUTOFFSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;002&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SSUPERVISION&lt;/NAME&gt;
               &lt;VALUE&gt;2&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;TERMINAL&lt;/NAME&gt;
               &lt;VALUE&gt;192.10.20.123&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;XREF&lt;/NAME&gt;
               &lt;VALUE&gt;1760036361858&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Coll-Services-Master&gt;
            &lt;XREF&gt;1760036361858&lt;/XREF&gt;
            &lt;PRDCODE&gt;RB00&lt;/PRDCODE&gt;
            &lt;Coll-Services&gt;
               &lt;AGMNTID&gt;3356&lt;/AGMNTID&gt;
               &lt;BILLNO&gt;202422421&lt;/BILLNO&gt;
               &lt;BILLCCY&gt;COP&lt;/BILLCCY&gt;
               &lt;BILDUEDT&gt;2025-10-10&lt;/BILDUEDT&gt;
               &lt;CONSUMERNO/&gt;
               &lt;BILLAMT&gt;25100&lt;/BILLAMT&gt;
               &lt;AMTPD&gt;25100&lt;/AMTPD&gt;
            &lt;/Coll-Services&gt;
            &lt;Msettlement-Details&gt;
               &lt;STTLMODE&gt;CLG&lt;/STTLMODE&gt;
               &lt;STTLCCY&gt;COP&lt;/STTLCCY&gt;
               &lt;STTLAMT&gt;25100&lt;/STTLAMT&gt;
               &lt;INSTRNO&gt;0001&lt;/INSTRNO&gt;
               &lt;CLGBANK&gt;002&lt;/CLGBANK&gt;
               &lt;CLGBRN&gt;939&lt;/CLGBRN&gt;
            &lt;/Msettlement-Details&gt;
            &lt;Reference-Details&gt;
               &lt;REFERENCE1&gt;202422421&lt;/REFERENCE1&gt;
            &lt;/Reference-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;FECHA_LIMITE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;2025-01-24&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_DOC_CONTRIBUYENTE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DOCUMENTO_CONTRIBUYENTE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_IDENTIFICACION&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NUMERO_IDENTIFICACION&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;PRIMER_NOMBRE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;SEGUNDO_NOMBRE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;PRIMER_APELLIDO&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;SEGUNDO_APELLIDO&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DIRECCION_DEPOSITANTE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;ORIGEN_FONDOS&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_ID_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NUMERO_ID_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NOMBRES_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;APELLIDOS_DE_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DIRECCION_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
         &lt;/Coll-Services-Master&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_REQ_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>SrvCreateMMCollectionStandard</td><td>CreateMMCollection</td><td>JMS</td><td>N/A</td></tr><tr><td>2</td><td>20251009135926713</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_REQ_ENV fcub=&quot;http://fcubs.ofss.com/service/FCUBSRTService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;CNL&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;1760036361858&lt;/MSGID&gt;
         &lt;CORRELID&gt;414d5120574d42444556425020202020687c6bbd2db9eb0a&lt;/CORRELID&gt;
         &lt;USERID&gt;CHNLUSER1&lt;/USERID&gt;
         &lt;BRANCH&gt;040&lt;/BRANCH&gt;
         &lt;SERVICE&gt;FCUBSUPService&lt;/SERVICE&gt;
         &lt;OPERATION&gt;CreateMMCollection&lt;/OPERATION&gt;
         &lt;SOURCE_OPERATION&gt;CreateMMCollection&lt;/SOURCE_OPERATION&gt;
         &lt;SOURCE_USERID&gt;****5117&lt;/SOURCE_USERID&gt;
         &lt;ADDL&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;CUTOFFSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;002&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SSUPERVISION&lt;/NAME&gt;
               &lt;VALUE&gt;2&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;TERMINAL&lt;/NAME&gt;
               &lt;VALUE&gt;192.10.20.123&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;XREF&lt;/NAME&gt;
               &lt;VALUE&gt;1760036361858&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Coll-Services-Master&gt;
            &lt;XREF&gt;1760036361858&lt;/XREF&gt;
            &lt;PRDCODE&gt;RB00&lt;/PRDCODE&gt;
            &lt;Coll-Services&gt;
               &lt;AGMNTID&gt;3356&lt;/AGMNTID&gt;
               &lt;BILLNO&gt;202422421&lt;/BILLNO&gt;
               &lt;BILLCCY&gt;COP&lt;/BILLCCY&gt;
               &lt;BILDUEDT&gt;2025-10-10&lt;/BILDUEDT&gt;
               &lt;CONSUMERNO/&gt;
               &lt;BILLAMT&gt;25100&lt;/BILLAMT&gt;
               &lt;AMTPD&gt;25100&lt;/AMTPD&gt;
            &lt;/Coll-Services&gt;
            &lt;Msettlement-Details&gt;
               &lt;STTLMODE&gt;CLG&lt;/STTLMODE&gt;
               &lt;STTLCCY&gt;COP&lt;/STTLCCY&gt;
               &lt;STTLAMT&gt;25100&lt;/STTLAMT&gt;
               &lt;INSTRNO&gt;0001&lt;/INSTRNO&gt;
               &lt;CLGBANK&gt;002&lt;/CLGBANK&gt;
               &lt;CLGBRN&gt;939&lt;/CLGBRN&gt;
            &lt;/Msettlement-Details&gt;
            &lt;Reference-Details&gt;
               &lt;REFERENCE1&gt;202422421&lt;/REFERENCE1&gt;
            &lt;/Reference-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;FECHA_LIMITE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;2025-01-24&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_DOC_CONTRIBUYENTE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DOCUMENTO_CONTRIBUYENTE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_IDENTIFICACION&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NUMERO_IDENTIFICACION&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;PRIMER_NOMBRE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;SEGUNDO_NOMBRE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;PRIMER_APELLIDO&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;SEGUNDO_APELLIDO&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DIRECCION_DEPOSITANTE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;ORIGEN_FONDOS&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_ID_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NUMERO_ID_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NOMBRES_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;APELLIDOS_DE_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DIRECCION_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
         &lt;/Coll-Services-Master&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_REQ_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>AdapterJMSRequest</td><td>AdapterJMS</td><td>JMS</td><td>N/A</td></tr><tr><td>3</td><td>20251009135928096</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_RES_ENV xmlns=&quot;http://fcubs.ofss.com/service/FCUBSUPService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;FLEXCUBE&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;1760036361858&lt;/MSGID&gt;
         &lt;CORRELID&gt;414d5120574d42444556425020202020687c6bbd2db9eb0a&lt;/CORRELID&gt;
         &lt;USERID&gt;CHNLUSER1&lt;/USERID&gt;
         &lt;BRANCH&gt;040&lt;/BRANCH&gt;
         &lt;SERVICE&gt;FCUBSUPService&lt;/SERVICE&gt;
         &lt;OPERATION&gt;CreateMMCollection&lt;/OPERATION&gt;
         &lt;SOURCE_USERID&gt;****5117&lt;/SOURCE_USERID&gt;
         &lt;DESTINATION&gt;CNL&lt;/DESTINATION&gt;
         &lt;MULTITRIPID&gt;6252820008812609&lt;/MULTITRIPID&gt;
         &lt;FUNCTIONID&gt;UPGMLSTL&lt;/FUNCTIONID&gt;
         &lt;ACTION&gt;NEW&lt;/ACTION&gt;
         &lt;MSGSTAT&gt;SUCCESS&lt;/MSGSTAT&gt;
         &lt;ADDL&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;CUTOFFSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;002&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SERVERSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;HOST&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SSUPERVISION&lt;/NAME&gt;
               &lt;VALUE&gt;2&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;TERMINAL&lt;/NAME&gt;
               &lt;VALUE&gt;192.10.20.123&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;XREF&lt;/NAME&gt;
               &lt;VALUE&gt;1760036361858&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Coll-Services-Master&gt;
            &lt;CONTREFNO&gt;040RB00O98044006&lt;/CONTREFNO&gt;
            &lt;PRDCODE&gt;RB00&lt;/PRDCODE&gt;
            &lt;XREF&gt;1760036361858&lt;/XREF&gt;
            &lt;MAKERID&gt;CHNLUSER1&lt;/MAKERID&gt;
            &lt;MAKERSTAMP&gt;2025-10-09 13:59:26&lt;/MAKERSTAMP&gt;
            &lt;CHECKERID&gt;CHNLUSER1&lt;/CHECKERID&gt;
            &lt;CHECKERSTAMP&gt;2025-10-09 13:59:26&lt;/CHECKERSTAMP&gt;
            &lt;AUTHSTAT&gt;A&lt;/AUTHSTAT&gt;
            &lt;CONTSTAT&gt;A&lt;/CONTSTAT&gt;
            &lt;BILLCCY&gt;COP&lt;/BILLCCY&gt;
            &lt;DENOMAMT&gt;0&lt;/DENOMAMT&gt;
            &lt;Coll-Services&gt;
               &lt;COLLSTAT&gt;A&lt;/COLLSTAT&gt;
               &lt;CONTREFNO&gt;040RB00O98044006&lt;/CONTREFNO&gt;
               &lt;AGMNTID&gt;3356&lt;/AGMNTID&gt;
               &lt;MODEOFACCESS&gt;F&lt;/MODEOFACCESS&gt;
               &lt;BILDUEDT&gt;2025-10-10&lt;/BILDUEDT&gt;
               &lt;BILLCCY&gt;COP&lt;/BILLCCY&gt;
               &lt;BILLAMT&gt;25100&lt;/BILLAMT&gt;
               &lt;BILLNO&gt;202422421&lt;/BILLNO&gt;
               &lt;LCYAMT&gt;25100&lt;/LCYAMT&gt;
               &lt;NETAMT&gt;25100&lt;/NETAMT&gt;
               &lt;READJAMT&gt;0&lt;/READJAMT&gt;
               &lt;CUSTACNO&gt;259095909&lt;/CUSTACNO&gt;
               &lt;CUSTACNCCY&gt;COP&lt;/CUSTACNCCY&gt;
               &lt;CUSTNO&gt;000094118&lt;/CUSTNO&gt;
               &lt;CUSTACNBRN&gt;733&lt;/CUSTACNBRN&gt;
               &lt;AMTPD&gt;25100&lt;/AMTPD&gt;
               &lt;CHAR_FIELD11&gt;CR 44 No 38 11&lt;/CHAR_FIELD11&gt;
               &lt;CHAR_FIELD13&gt;38901020061&lt;/CHAR_FIELD13&gt;
            &lt;/Coll-Services&gt;
            &lt;Details&gt;
               &lt;STTLMODE&gt;CLG&lt;/STTLMODE&gt;
               &lt;STTLCCY&gt;COP&lt;/STTLCCY&gt;
               &lt;STTLAMT&gt;25100&lt;/STTLAMT&gt;
               &lt;STTLBRN&gt;040&lt;/STTLBRN&gt;
               &lt;CLRBNK&gt;002&lt;/CLRBNK&gt;
               &lt;CLRBRN&gt;939&lt;/CLRBRN&gt;
               &lt;INSTRNO&gt;0001&lt;/INSTRNO&gt;
            &lt;/Details&gt;
         &lt;/Coll-Services-Master&gt;
         &lt;FCUBS_WARNING_RESP&gt;
            &lt;WARNING&gt;
               &lt;WCODE&gt;ST-ACC-BRN&lt;/WCODE&gt;
               &lt;WDESC&gt;040&lt;/WDESC&gt;
            &lt;/WARNING&gt;
            &lt;WARNING&gt;
               &lt;WCODE&gt;WF-2011&lt;/WCODE&gt;
               &lt;WDESC&gt;La transacción se ha completado correctamente&lt;/WDESC&gt;
            &lt;/WARNING&gt;
         &lt;/FCUBS_WARNING_RESP&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_RES_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>AdapterJMSResponse</td><td>AdapterJMS</td><td>JMS</td><td>N/A</td></tr><tr><td>3</td><td>20251009135928109</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_RES_ENV xmlns=&quot;http://fcubs.ofss.com/service/FCUBSUPService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;FLEXCUBE&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;1760036361858&lt;/MSGID&gt;
         &lt;CORRELID&gt;414d5120574d42444556425020202020687c6bbd2db9eb0a&lt;/CORRELID&gt;
         &lt;USERID&gt;CHNLUSER1&lt;/USERID&gt;
         &lt;BRANCH&gt;040&lt;/BRANCH&gt;
         &lt;SERVICE&gt;FCUBSUPService&lt;/SERVICE&gt;
         &lt;OPERATION&gt;CreateMMCollection&lt;/OPERATION&gt;
         &lt;SOURCE_USERID&gt;****5117&lt;/SOURCE_USERID&gt;
         &lt;DESTINATION&gt;CNL&lt;/DESTINATION&gt;
         &lt;MULTITRIPID&gt;6252820008812609&lt;/MULTITRIPID&gt;
         &lt;FUNCTIONID&gt;UPGMLSTL&lt;/FUNCTIONID&gt;
         &lt;ACTION&gt;NEW&lt;/ACTION&gt;
         &lt;MSGSTAT&gt;SUCCESS&lt;/MSGSTAT&gt;
         &lt;ADDL&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;CUTOFFSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;002&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SERVERSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;HOST&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SSUPERVISION&lt;/NAME&gt;
               &lt;VALUE&gt;2&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;TERMINAL&lt;/NAME&gt;
               &lt;VALUE&gt;192.10.20.123&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;XREF&lt;/NAME&gt;
               &lt;VALUE&gt;1760036361858&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Coll-Services-Master&gt;
            &lt;CONTREFNO&gt;040RB00O98044006&lt;/CONTREFNO&gt;
            &lt;PRDCODE&gt;RB00&lt;/PRDCODE&gt;
            &lt;XREF&gt;1760036361858&lt;/XREF&gt;
            &lt;MAKERID&gt;CHNLUSER1&lt;/MAKERID&gt;
            &lt;MAKERSTAMP&gt;2025-10-09 13:59:26&lt;/MAKERSTAMP&gt;
            &lt;CHECKERID&gt;CHNLUSER1&lt;/CHECKERID&gt;
            &lt;CHECKERSTAMP&gt;2025-10-09 13:59:26&lt;/CHECKERSTAMP&gt;
            &lt;AUTHSTAT&gt;A&lt;/AUTHSTAT&gt;
            &lt;CONTSTAT&gt;A&lt;/CONTSTAT&gt;
            &lt;BILLCCY&gt;COP&lt;/BILLCCY&gt;
            &lt;DENOMAMT&gt;0&lt;/DENOMAMT&gt;
            &lt;Coll-Services&gt;
               &lt;COLLSTAT&gt;A&lt;/COLLSTAT&gt;
               &lt;CONTREFNO&gt;040RB00O98044006&lt;/CONTREFNO&gt;
               &lt;AGMNTID&gt;3356&lt;/AGMNTID&gt;
               &lt;MODEOFACCESS&gt;F&lt;/MODEOFACCESS&gt;
               &lt;BILDUEDT&gt;2025-10-10&lt;/BILDUEDT&gt;
               &lt;BILLCCY&gt;COP&lt;/BILLCCY&gt;
               &lt;BILLAMT&gt;25100&lt;/BILLAMT&gt;
               &lt;BILLNO&gt;202422421&lt;/BILLNO&gt;
               &lt;LCYAMT&gt;25100&lt;/LCYAMT&gt;
               &lt;NETAMT&gt;25100&lt;/NETAMT&gt;
               &lt;READJAMT&gt;0&lt;/READJAMT&gt;
               &lt;CUSTACNO&gt;259095909&lt;/CUSTACNO&gt;
               &lt;CUSTACNCCY&gt;COP&lt;/CUSTACNCCY&gt;
               &lt;CUSTNO&gt;000094118&lt;/CUSTNO&gt;
               &lt;CUSTACNBRN&gt;733&lt;/CUSTACNBRN&gt;
               &lt;AMTPD&gt;25100&lt;/AMTPD&gt;
               &lt;CHAR_FIELD11&gt;CR 44 No 38 11&lt;/CHAR_FIELD11&gt;
               &lt;CHAR_FIELD13&gt;38901020061&lt;/CHAR_FIELD13&gt;
            &lt;/Coll-Services&gt;
            &lt;Details&gt;
               &lt;STTLMODE&gt;CLG&lt;/STTLMODE&gt;
               &lt;STTLCCY&gt;COP&lt;/STTLCCY&gt;
               &lt;STTLAMT&gt;25100&lt;/STTLAMT&gt;
               &lt;STTLBRN&gt;040&lt;/STTLBRN&gt;
               &lt;CLRBNK&gt;002&lt;/CLRBNK&gt;
               &lt;CLRBRN&gt;939&lt;/CLRBRN&gt;
               &lt;INSTRNO&gt;0001&lt;/INSTRNO&gt;
            &lt;/Details&gt;
         &lt;/Coll-Services-Master&gt;
         &lt;FCUBS_WARNING_RESP&gt;
            &lt;WARNING&gt;
               &lt;WCODE&gt;ST-ACC-BRN&lt;/WCODE&gt;
               &lt;WDESC&gt;040&lt;/WDESC&gt;
            &lt;/WARNING&gt;
            &lt;WARNING&gt;
               &lt;WCODE&gt;WF-2011&lt;/WCODE&gt;
               &lt;WDESC&gt;La transacción se ha completado correctamente&lt;/WDESC&gt;
            &lt;/WARNING&gt;
         &lt;/FCUBS_WARNING_RESP&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_RES_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>SrvCreateMMCollectionStandard</td><td>CreateMMCollection</td><td>JMS</td><td>N/A</td></tr><tr><td>2</td><td>20251009135928120</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;Period&quot;: &quot;2025-10-10T13:59:21&quot;,
    &quot;InvoiceInfo&quot;: {
        &quot;AgrmId&quot;: &quot;3356&quot;,
        &quot;SvcId&quot;: &quot;RB00&quot;,
        &quot;InvoiceNum&quot;: &quot;202422421&quot;,
        &quot;Amt&quot;: 25100,
        &quot;CodeIAC&quot;: &quot;7709998086715&quot;,
        &quot;ExpDt&quot;: &quot;2025-01-24&quot;,
        &quot;PmtType&quot;: &quot;CH&quot;
    },
    &quot;PmtReferences&quot;: [
        {
            &quot;Reference1&quot;: &quot;202422421&quot;
        }
    ]
}</pre></details></td><td>CANALES</td><td>CONVENIO</td><td>SrvBillAgreementStandardPaymentREST</td><td>PostbillAgreementPayment</td><td>REST</td><td>N/A</td></tr><tr><td>3</td><td>20251009135928818</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;MsgRsHdr&quot;: {
        &quot;Status&quot;: {
            &quot;StatusCode&quot;: &quot;100&quot;,
            &quot;Severity&quot;: &quot;Error&quot;,
            &quot;StatusDesc&quot;: &quot;Factura ya pagada&quot;,
            &quot;AdditionalStatus&quot;: {
                &quot;ServerStatusCode&quot;: &quot;100&quot;,
                &quot;Severity&quot;: &quot;Error&quot;,
                &quot;StatusDesc&quot;: &quot;Factura ya pagada&quot;
            },
            &quot;EndDt&quot;: &quot;2025-10-09T13:59:28.7766964-05:00&quot;
        }
    }
}</pre></details></td><td>CANALES</td><td>CONVENIO</td><td>SrvBillAgreementStandardPaymentREST</td><td>PostbillAgreementPayment</td><td>REST</td><td>N/A</td></tr><tr><td>2</td><td>20251009135928823</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_REQ_ENV xmlns=&quot;http://fcubs.ofss.com/service/FCUBSRTService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;CNL&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;76003636185828823134&lt;/MSGID&gt;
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
               &lt;VALUE&gt;1760036361858&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Transaction-Details&gt;
            &lt;XREF&gt;1760036361858&lt;/XREF&gt;
         &lt;/Transaction-Details&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_REQ_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>SrvReverseUPTransactionStandard</td><td>ReverseUPTransaction</td><td>JMS</td><td>N/A</td></tr><tr><td>2</td><td>20251009135928831</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_REQ_ENV xmlns=&quot;http://fcubs.ofss.com/service/FCUBSRTService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;CNL&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;76003636185828823134&lt;/MSGID&gt;
         &lt;CORRELID&gt;414d5120574d42444556425020202020687c6bbd2db9a608&lt;/CORRELID&gt;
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
               &lt;VALUE&gt;1760036361858&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Transaction-Details&gt;
            &lt;XREF&gt;1760036361858&lt;/XREF&gt;
         &lt;/Transaction-Details&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_REQ_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>AdapterJMSRequest</td><td>AdapterJMS</td><td>JMS</td><td>N/A</td></tr><tr><td>3</td><td>20251009135929834</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_RES_ENV xmlns=&quot;http://fcubs.ofss.com/service/FCUBSUPService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;FLEXCUBE&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;76003636185828823134&lt;/MSGID&gt;
         &lt;CORRELID&gt;414d5120574d42444556425020202020687c6bbd2db9a608&lt;/CORRELID&gt;
         &lt;USERID&gt;CHNLUSER1&lt;/USERID&gt;
         &lt;BRANCH&gt;040&lt;/BRANCH&gt;
         &lt;SERVICE&gt;FCUBSUPService&lt;/SERVICE&gt;
         &lt;OPERATION&gt;ReverseUPTransaction&lt;/OPERATION&gt;
         &lt;SOURCE_USERID&gt;****5117&lt;/SOURCE_USERID&gt;
         &lt;DESTINATION&gt;CNL&lt;/DESTINATION&gt;
         &lt;MULTITRIPID&gt;6252820008812610&lt;/MULTITRIPID&gt;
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
               &lt;VALUE&gt;1760036361858&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Transaction-Details&gt;
            &lt;XREF&gt;1760036361858&lt;/XREF&gt;
            &lt;FCCREF&gt;040RB00O98044006&lt;/FCCREF&gt;
            &lt;PRD&gt;RB00&lt;/PRD&gt;
            &lt;INSTID&gt;000094118&lt;/INSTID&gt;
            &lt;BILLNO&gt;202422421&lt;/BILLNO&gt;
            &lt;BILLDT&gt;2025-10-09&lt;/BILLDT&gt;
            &lt;BAMT&gt;0&lt;/BAMT&gt;
            &lt;BCCY&gt;COP&lt;/BCCY&gt;
            &lt;CUSTACNO&gt;980000001&lt;/CUSTACNO&gt;
            &lt;ACCCY&gt;COP&lt;/ACCCY&gt;
            &lt;ACTAMT&gt;0&lt;/ACTAMT&gt;
            &lt;RATECODE&gt;STANDARD&lt;/RATECODE&gt;
            &lt;TXNCCY&gt;COP&lt;/TXNCCY&gt;
            &lt;OFSACNO&gt;259095909&lt;/OFSACNO&gt;
            &lt;OFSACBRN&gt;733&lt;/OFSACBRN&gt;
            &lt;OFSACCCY&gt;COP&lt;/OFSACCCY&gt;
            &lt;TXNDATE&gt;2025-10-09&lt;/TXNDATE&gt;
            &lt;TXNBRN&gt;040&lt;/TXNBRN&gt;
            &lt;RATETYPE&gt;M&lt;/RATETYPE&gt;
            &lt;MAKERID&gt;CHNLUSER1&lt;/MAKERID&gt;
            &lt;MAKERSTAMP&gt;2025-10-09 13:59:29&lt;/MAKERSTAMP&gt;
            &lt;CHECKERID&gt;CHNLUSER1&lt;/CHECKERID&gt;
            &lt;CHECKERSTAMP&gt;2025-10-09 13:59:29&lt;/CHECKERSTAMP&gt;
            &lt;AUTHSTAT&gt;A&lt;/AUTHSTAT&gt;
            &lt;CONTSTAT&gt;V&lt;/CONTSTAT&gt;
            &lt;SERVICEID&gt;F3356&lt;/SERVICEID&gt;
            &lt;TCYTOTCHGAMT&gt;0&lt;/TCYTOTCHGAMT&gt;
            &lt;NETAMT&gt;0&lt;/NETAMT&gt;
         &lt;/Transaction-Details&gt;
         &lt;FCUBS_WARNING_RESP&gt;
            &lt;WARNING&gt;
               &lt;WCODE&gt;IS-MM-CLG0&lt;/WCODE&gt;
               &lt;WDESC&gt;Transacción de instrumento revertida correctamente&lt;/WDESC&gt;
            &lt;/WARNING&gt;
            &lt;WARNING&gt;
               &lt;WCODE&gt;ST-SAVE-075&lt;/WCODE&gt;
               &lt;WDESC&gt;Se ha revertido correctamente&lt;/WDESC&gt;
            &lt;/WARNING&gt;
         &lt;/FCUBS_WARNING_RESP&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_RES_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>AdapterJMSResponse</td><td>AdapterJMS</td><td>JMS</td><td>N/A</td></tr><tr><td>3</td><td>20251009135929855</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_RES_ENV xmlns=&quot;http://fcubs.ofss.com/service/FCUBSUPService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;FLEXCUBE&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;76003636185828823134&lt;/MSGID&gt;
         &lt;CORRELID&gt;414d5120574d42444556425020202020687c6bbd2db9a608&lt;/CORRELID&gt;
         &lt;USERID&gt;CHNLUSER1&lt;/USERID&gt;
         &lt;BRANCH&gt;040&lt;/BRANCH&gt;
         &lt;SERVICE&gt;FCUBSUPService&lt;/SERVICE&gt;
         &lt;OPERATION&gt;ReverseUPTransaction&lt;/OPERATION&gt;
         &lt;SOURCE_USERID&gt;****5117&lt;/SOURCE_USERID&gt;
         &lt;DESTINATION&gt;CNL&lt;/DESTINATION&gt;
         &lt;MULTITRIPID&gt;6252820008812610&lt;/MULTITRIPID&gt;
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
               &lt;VALUE&gt;1760036361858&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Transaction-Details&gt;
            &lt;XREF&gt;1760036361858&lt;/XREF&gt;
            &lt;FCCREF&gt;040RB00O98044006&lt;/FCCREF&gt;
            &lt;PRD&gt;RB00&lt;/PRD&gt;
            &lt;INSTID&gt;000094118&lt;/INSTID&gt;
            &lt;BILLNO&gt;202422421&lt;/BILLNO&gt;
            &lt;BILLDT&gt;2025-10-09&lt;/BILLDT&gt;
            &lt;BAMT&gt;0&lt;/BAMT&gt;
            &lt;BCCY&gt;COP&lt;/BCCY&gt;
            &lt;CUSTACNO&gt;980000001&lt;/CUSTACNO&gt;
            &lt;ACCCY&gt;COP&lt;/ACCCY&gt;
            &lt;ACTAMT&gt;0&lt;/ACTAMT&gt;
            &lt;RATECODE&gt;STANDARD&lt;/RATECODE&gt;
            &lt;TXNCCY&gt;COP&lt;/TXNCCY&gt;
            &lt;OFSACNO&gt;259095909&lt;/OFSACNO&gt;
            &lt;OFSACBRN&gt;733&lt;/OFSACBRN&gt;
            &lt;OFSACCCY&gt;COP&lt;/OFSACCCY&gt;
            &lt;TXNDATE&gt;2025-10-09&lt;/TXNDATE&gt;
            &lt;TXNBRN&gt;040&lt;/TXNBRN&gt;
            &lt;RATETYPE&gt;M&lt;/RATETYPE&gt;
            &lt;MAKERID&gt;CHNLUSER1&lt;/MAKERID&gt;
            &lt;MAKERSTAMP&gt;2025-10-09 13:59:29&lt;/MAKERSTAMP&gt;
            &lt;CHECKERID&gt;CHNLUSER1&lt;/CHECKERID&gt;
            &lt;CHECKERSTAMP&gt;2025-10-09 13:59:29&lt;/CHECKERSTAMP&gt;
            &lt;AUTHSTAT&gt;A&lt;/AUTHSTAT&gt;
            &lt;CONTSTAT&gt;V&lt;/CONTSTAT&gt;
            &lt;SERVICEID&gt;F3356&lt;/SERVICEID&gt;
            &lt;TCYTOTCHGAMT&gt;0&lt;/TCYTOTCHGAMT&gt;
            &lt;NETAMT&gt;0&lt;/NETAMT&gt;
         &lt;/Transaction-Details&gt;
         &lt;FCUBS_WARNING_RESP&gt;
            &lt;WARNING&gt;
               &lt;WCODE&gt;IS-MM-CLG0&lt;/WCODE&gt;
               &lt;WDESC&gt;Transacción de instrumento revertida correctamente&lt;/WDESC&gt;
            &lt;/WARNING&gt;
            &lt;WARNING&gt;
               &lt;WCODE&gt;ST-SAVE-075&lt;/WCODE&gt;
               &lt;WDESC&gt;Se ha revertido correctamente&lt;/WDESC&gt;
            &lt;/WARNING&gt;
         &lt;/FCUBS_WARNING_RESP&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_RES_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>SrvReverseUPTransactionStandard</td><td>ReverseUPTransaction</td><td>JMS</td><td>N/A</td></tr><tr><td>4</td><td>20251009135929871</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;MsgRsHdr&quot;: {
        &quot;Status&quot;: {
            &quot;StatusCode&quot;: &quot;100&quot;,
            &quot;Severity&quot;: &quot;Error&quot;,
            &quot;StatusDesc&quot;: &quot;No es posible procesar la transacción Comuníquese con la Entidad.&quot;,
            &quot;AdditionalStatus&quot;: {
                &quot;ServerStatusCode&quot;: &quot;100&quot;,
                &quot;Severity&quot;: &quot;Error&quot;,
                &quot;StatusDesc&quot;: &quot;Factura ya pagada&quot;
            },
            &quot;EndDt&quot;: &quot;2025-10-09T13:59:28:81&quot;
        }
    }
}</pre></details></td><td>CANALES</td><td>IBUS</td><td>SrvBillAgreementStandardPaymentFcdREST</td><td>PostbillAgreementPayment</td><td>WS-REST</td><td>No es posible procesar la transacción Comuníquese con la Entidad.</td></tr></table>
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
        URL de prueba: <b>POST https://10.200.157.5:7859/agreementsManagement/v1/Payments/Agreement/Notify</b>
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
        "X-RqUID": "1760036506310",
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
        "X-NextDay": "2025-10-10T14:01:46"
    },
    "Period": "2025-10-10T14:01:46",
    "InvoiceInfo": {
        "AgrmId": "3356",
        "SvcId": "RB00",
        "Amt": 25100,
        "CodeIAC": "7709998086715",
        "ExpDt": "2025-01-24",
        "PmtType": "CH",
        "ChType": "BPOP"
    },
    "PmtReferences": [
        {
            "Reference1": "202422421"
        }
    ]
}
        </pre>
      </details>
      </td>
      <td>
      <details>
        <summary>Mensaje de Respuesta:</summary>
        <b>Headers:</b><br/>
        <pre><b>X-Original-HTTP-Status-Code:</b> 206<br/><b>Server:</b> Apache-Coyote/1.1<br/><b>X-ApprovalId:</b> 0<br/><b>X-RqUID:</b> 1760036506310<br/><b>#status#:</b> HTTP/1.1 206 Partial Content<br/><b>Content-Length:</b> 307<br/><b>Date:</b> Thu, 09 Oct 2025 19:01:51 GMT<br/><b>Content-Type:</b> application/json; charset=utf-8</pre>
        <b>Body:</b>
        <pre>
{
    "MsgRsHdr": {
        "Status": {
            "StatusCode": "100",
            "Severity": "Error",
            "StatusDesc": "No es posible procesar la transacción. Comuníquese con la Entidad.",
            "AdditionalStatus": {
                "ServerStatusCode": "02",
                "Severity": "Error",
                "StatusDesc": "LD-SUB002::Bill Number no puede estar en blanco"
            },
            "EndDt": "2025-10-09T14:01:51:40"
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
        <table border="1" style="width:100%;"><tr><th>Log</th><th>DATE_EVT_TX</th><th>MSG_EVT_TX</th><th>IDE_EMS</th><th>IDE_PROVIDER</th><th>IDE_SERVICE</th><th>OPERATION_NAME</th><th>TYPE_INVOCATION</th><th>DESC_EVT_TX</th></tr><tr><td>1</td><td>20251009140151023</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;trace&quot;: {
        &quot;X-RqUID&quot;: &quot;1760036506310&quot;,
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
        &quot;X-NextDay&quot;: &quot;2025-10-10T14:01:46&quot;
    },
    &quot;Period&quot;: &quot;2025-10-10T14:01:46&quot;,
    &quot;InvoiceInfo&quot;: {
        &quot;AgrmId&quot;: &quot;3356&quot;,
        &quot;SvcId&quot;: &quot;RB00&quot;,
        &quot;Amt&quot;: 25100,
        &quot;CodeIAC&quot;: &quot;7709998086715&quot;,
        &quot;ExpDt&quot;: &quot;2025-01-24&quot;,
        &quot;PmtType&quot;: &quot;CH&quot;,
        &quot;ChType&quot;: &quot;BPOP&quot;
    },
    &quot;PmtReferences&quot;: [
        {
            &quot;Reference1&quot;: &quot;202422421&quot;
        }
    ]
}</pre></details></td><td>CANALES</td><td>IBUS</td><td>SrvBillAgreementStandardPaymentFcdREST</td><td>PostbillAgreementPayment</td><td>WS-REST</td><td>N/A</td></tr><tr><td>2</td><td>20251009140151032</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_REQ_ENV fcub=&quot;http://fcubs.ofss.com/service/FCUBSRTService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;CNL&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;1760036506310&lt;/MSGID&gt;
         &lt;USERID&gt;CHNLUSER1&lt;/USERID&gt;
         &lt;BRANCH&gt;040&lt;/BRANCH&gt;
         &lt;SERVICE&gt;FCUBSUPService&lt;/SERVICE&gt;
         &lt;OPERATION&gt;CreateMMCollection&lt;/OPERATION&gt;
         &lt;SOURCE_OPERATION&gt;CreateMMCollection&lt;/SOURCE_OPERATION&gt;
         &lt;SOURCE_USERID&gt;****5117&lt;/SOURCE_USERID&gt;
         &lt;ADDL&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;CUTOFFSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;002&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SSUPERVISION&lt;/NAME&gt;
               &lt;VALUE&gt;2&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;TERMINAL&lt;/NAME&gt;
               &lt;VALUE&gt;192.10.20.123&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;XREF&lt;/NAME&gt;
               &lt;VALUE&gt;1760036506310&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Coll-Services-Master&gt;
            &lt;XREF&gt;1760036506310&lt;/XREF&gt;
            &lt;PRDCODE&gt;RB00&lt;/PRDCODE&gt;
            &lt;Coll-Services&gt;
               &lt;AGMNTID&gt;3356&lt;/AGMNTID&gt;
               &lt;BILLCCY&gt;COP&lt;/BILLCCY&gt;
               &lt;BILDUEDT&gt;2025-10-10&lt;/BILDUEDT&gt;
               &lt;CONSUMERNO/&gt;
               &lt;BILLAMT&gt;25100&lt;/BILLAMT&gt;
               &lt;AMTPD&gt;25100&lt;/AMTPD&gt;
            &lt;/Coll-Services&gt;
            &lt;Msettlement-Details&gt;
               &lt;STTLMODE&gt;CLG&lt;/STTLMODE&gt;
               &lt;STTLCCY&gt;COP&lt;/STTLCCY&gt;
               &lt;STTLAMT&gt;25100&lt;/STTLAMT&gt;
               &lt;INSTRNO&gt;0000&lt;/INSTRNO&gt;
               &lt;CLGBANK&gt;002&lt;/CLGBANK&gt;
               &lt;CLGBRN&gt;939&lt;/CLGBRN&gt;
            &lt;/Msettlement-Details&gt;
            &lt;Reference-Details&gt;
               &lt;REFERENCE1&gt;202422421&lt;/REFERENCE1&gt;
            &lt;/Reference-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;FECHA_LIMITE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;2025-01-24&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_DOC_CONTRIBUYENTE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DOCUMENTO_CONTRIBUYENTE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_IDENTIFICACION&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NUMERO_IDENTIFICACION&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;PRIMER_NOMBRE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;SEGUNDO_NOMBRE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;PRIMER_APELLIDO&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;SEGUNDO_APELLIDO&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DIRECCION_DEPOSITANTE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;ORIGEN_FONDOS&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_ID_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NUMERO_ID_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NOMBRES_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;APELLIDOS_DE_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DIRECCION_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
         &lt;/Coll-Services-Master&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_REQ_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>SrvCreateMMCollectionStandard</td><td>CreateMMCollection</td><td>JMS</td><td>N/A</td></tr><tr><td>2</td><td>20251009140151045</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_REQ_ENV fcub=&quot;http://fcubs.ofss.com/service/FCUBSRTService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;CNL&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;1760036506310&lt;/MSGID&gt;
         &lt;CORRELID&gt;414d5120574d42444556425020202020687c6bbd2db9eb0c&lt;/CORRELID&gt;
         &lt;USERID&gt;CHNLUSER1&lt;/USERID&gt;
         &lt;BRANCH&gt;040&lt;/BRANCH&gt;
         &lt;SERVICE&gt;FCUBSUPService&lt;/SERVICE&gt;
         &lt;OPERATION&gt;CreateMMCollection&lt;/OPERATION&gt;
         &lt;SOURCE_OPERATION&gt;CreateMMCollection&lt;/SOURCE_OPERATION&gt;
         &lt;SOURCE_USERID&gt;****5117&lt;/SOURCE_USERID&gt;
         &lt;ADDL&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;CUTOFFSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;002&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SSUPERVISION&lt;/NAME&gt;
               &lt;VALUE&gt;2&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;TERMINAL&lt;/NAME&gt;
               &lt;VALUE&gt;192.10.20.123&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;XREF&lt;/NAME&gt;
               &lt;VALUE&gt;1760036506310&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Coll-Services-Master&gt;
            &lt;XREF&gt;1760036506310&lt;/XREF&gt;
            &lt;PRDCODE&gt;RB00&lt;/PRDCODE&gt;
            &lt;Coll-Services&gt;
               &lt;AGMNTID&gt;3356&lt;/AGMNTID&gt;
               &lt;BILLCCY&gt;COP&lt;/BILLCCY&gt;
               &lt;BILDUEDT&gt;2025-10-10&lt;/BILDUEDT&gt;
               &lt;CONSUMERNO/&gt;
               &lt;BILLAMT&gt;25100&lt;/BILLAMT&gt;
               &lt;AMTPD&gt;25100&lt;/AMTPD&gt;
            &lt;/Coll-Services&gt;
            &lt;Msettlement-Details&gt;
               &lt;STTLMODE&gt;CLG&lt;/STTLMODE&gt;
               &lt;STTLCCY&gt;COP&lt;/STTLCCY&gt;
               &lt;STTLAMT&gt;25100&lt;/STTLAMT&gt;
               &lt;INSTRNO&gt;0000&lt;/INSTRNO&gt;
               &lt;CLGBANK&gt;002&lt;/CLGBANK&gt;
               &lt;CLGBRN&gt;939&lt;/CLGBRN&gt;
            &lt;/Msettlement-Details&gt;
            &lt;Reference-Details&gt;
               &lt;REFERENCE1&gt;202422421&lt;/REFERENCE1&gt;
            &lt;/Reference-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;FECHA_LIMITE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;2025-01-24&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_DOC_CONTRIBUYENTE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DOCUMENTO_CONTRIBUYENTE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_IDENTIFICACION&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NUMERO_IDENTIFICACION&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;PRIMER_NOMBRE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;SEGUNDO_NOMBRE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;PRIMER_APELLIDO&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;SEGUNDO_APELLIDO&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DIRECCION_DEPOSITANTE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;ORIGEN_FONDOS&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_ID_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NUMERO_ID_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NOMBRES_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;APELLIDOS_DE_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DIRECCION_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
         &lt;/Coll-Services-Master&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_REQ_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>AdapterJMSRequest</td><td>AdapterJMS</td><td>JMS</td><td>N/A</td></tr><tr><td>3</td><td>20251009140151393</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_RES_ENV xmlns=&quot;http://fcubs.ofss.com/service/FCUBSUPService&quot;
                  fcub=&quot;http://fcubs.ofss.com/service/FCUBSRTService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;FLEXCUBE&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;9252820009557280&lt;/MSGID&gt;
         &lt;CORRELID&gt;414d5120574d42444556425020202020687c6bbd2db9eb0c&lt;/CORRELID&gt;
         &lt;USERID&gt;CHNLUSER1&lt;/USERID&gt;
         &lt;BRANCH&gt;040&lt;/BRANCH&gt;
         &lt;MODULEID/&gt;
         &lt;SERVICE&gt;FCUBSUPService&lt;/SERVICE&gt;
         &lt;OPERATION&gt;CreateMMCollection&lt;/OPERATION&gt;
         &lt;SOURCE_OPERATION&gt;CreateMMCollection&lt;/SOURCE_OPERATION&gt;
         &lt;SOURCE_USERID&gt;****5117&lt;/SOURCE_USERID&gt;
         &lt;DESTINATION&gt;CNL&lt;/DESTINATION&gt;
         &lt;MULTITRIPID&gt;6252820008812612&lt;/MULTITRIPID&gt;
         &lt;FUNCTIONID&gt;UPGMLSTL&lt;/FUNCTIONID&gt;
         &lt;ACTION&gt;NEW&lt;/ACTION&gt;
         &lt;MSGSTAT&gt;FAILURE&lt;/MSGSTAT&gt;
         &lt;ADDL&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;CUTOFFSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;002&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SERVERSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;HOST&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SSUPERVISION&lt;/NAME&gt;
               &lt;VALUE&gt;2&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;TERMINAL&lt;/NAME&gt;
               &lt;VALUE&gt;192.10.20.123&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;XREF&lt;/NAME&gt;
               &lt;VALUE&gt;1760036506310&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Coll-Services-Master&gt;
            &lt;XREF&gt;1760036506310&lt;/XREF&gt;
            &lt;PRDCODE&gt;RB00&lt;/PRDCODE&gt;
            &lt;Coll-Services&gt;
               &lt;AGMNTID&gt;3356&lt;/AGMNTID&gt;
               &lt;BILLCCY&gt;COP&lt;/BILLCCY&gt;
               &lt;BILDUEDT&gt;2025-10-10&lt;/BILDUEDT&gt;
               &lt;CONSUMERNO/&gt;
               &lt;BILLAMT&gt;25100&lt;/BILLAMT&gt;
               &lt;AMTPD&gt;25100&lt;/AMTPD&gt;
            &lt;/Coll-Services&gt;
            &lt;Msettlement-Details&gt;
               &lt;STTLMODE&gt;CLG&lt;/STTLMODE&gt;
               &lt;STTLCCY&gt;COP&lt;/STTLCCY&gt;
               &lt;STTLAMT&gt;25100&lt;/STTLAMT&gt;
               &lt;INSTRNO&gt;0000&lt;/INSTRNO&gt;
               &lt;CLGBANK&gt;002&lt;/CLGBANK&gt;
               &lt;CLGBRN&gt;939&lt;/CLGBRN&gt;
            &lt;/Msettlement-Details&gt;
            &lt;Reference-Details&gt;
               &lt;REFERENCE1&gt;202422421&lt;/REFERENCE1&gt;
            &lt;/Reference-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;FECHA_LIMITE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;2025-01-24&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_DOC_CONTRIBUYENTE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DOCUMENTO_CONTRIBUYENTE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_IDENTIFICACION&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NUMERO_IDENTIFICACION&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;PRIMER_NOMBRE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;SEGUNDO_NOMBRE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;PRIMER_APELLIDO&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;SEGUNDO_APELLIDO&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DIRECCION_DEPOSITANTE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;ORIGEN_FONDOS&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_ID_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NUMERO_ID_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NOMBRES_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;APELLIDOS_DE_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DIRECCION_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
         &lt;/Coll-Services-Master&gt;
         &lt;FCUBS_ERROR_RESP&gt;
            &lt;ERROR&gt;
               &lt;ECODE&gt;LD-SUB002&lt;/ECODE&gt;
               &lt;EDESC&gt;Bill Number no puede estar en blanco&lt;/EDESC&gt;
            &lt;/ERROR&gt;
         &lt;/FCUBS_ERROR_RESP&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_RES_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>AdapterJMSResponse</td><td>AdapterJMS</td><td>JMS</td><td>N/A</td></tr><tr><td>3</td><td>20251009140151403</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_RES_ENV xmlns=&quot;http://fcubs.ofss.com/service/FCUBSUPService&quot;
                  fcub=&quot;http://fcubs.ofss.com/service/FCUBSRTService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;FLEXCUBE&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;9252820009557280&lt;/MSGID&gt;
         &lt;CORRELID&gt;414d5120574d42444556425020202020687c6bbd2db9eb0c&lt;/CORRELID&gt;
         &lt;USERID&gt;CHNLUSER1&lt;/USERID&gt;
         &lt;BRANCH&gt;040&lt;/BRANCH&gt;
         &lt;MODULEID/&gt;
         &lt;SERVICE&gt;FCUBSUPService&lt;/SERVICE&gt;
         &lt;OPERATION&gt;CreateMMCollection&lt;/OPERATION&gt;
         &lt;SOURCE_OPERATION&gt;CreateMMCollection&lt;/SOURCE_OPERATION&gt;
         &lt;SOURCE_USERID&gt;****5117&lt;/SOURCE_USERID&gt;
         &lt;DESTINATION&gt;CNL&lt;/DESTINATION&gt;
         &lt;MULTITRIPID&gt;6252820008812612&lt;/MULTITRIPID&gt;
         &lt;FUNCTIONID&gt;UPGMLSTL&lt;/FUNCTIONID&gt;
         &lt;ACTION&gt;NEW&lt;/ACTION&gt;
         &lt;MSGSTAT&gt;FAILURE&lt;/MSGSTAT&gt;
         &lt;ADDL&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;CUTOFFSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;002&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SERVERSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;HOST&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SSUPERVISION&lt;/NAME&gt;
               &lt;VALUE&gt;2&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;TERMINAL&lt;/NAME&gt;
               &lt;VALUE&gt;192.10.20.123&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;XREF&lt;/NAME&gt;
               &lt;VALUE&gt;1760036506310&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Coll-Services-Master&gt;
            &lt;XREF&gt;1760036506310&lt;/XREF&gt;
            &lt;PRDCODE&gt;RB00&lt;/PRDCODE&gt;
            &lt;Coll-Services&gt;
               &lt;AGMNTID&gt;3356&lt;/AGMNTID&gt;
               &lt;BILLCCY&gt;COP&lt;/BILLCCY&gt;
               &lt;BILDUEDT&gt;2025-10-10&lt;/BILDUEDT&gt;
               &lt;CONSUMERNO/&gt;
               &lt;BILLAMT&gt;25100&lt;/BILLAMT&gt;
               &lt;AMTPD&gt;25100&lt;/AMTPD&gt;
            &lt;/Coll-Services&gt;
            &lt;Msettlement-Details&gt;
               &lt;STTLMODE&gt;CLG&lt;/STTLMODE&gt;
               &lt;STTLCCY&gt;COP&lt;/STTLCCY&gt;
               &lt;STTLAMT&gt;25100&lt;/STTLAMT&gt;
               &lt;INSTRNO&gt;0000&lt;/INSTRNO&gt;
               &lt;CLGBANK&gt;002&lt;/CLGBANK&gt;
               &lt;CLGBRN&gt;939&lt;/CLGBRN&gt;
            &lt;/Msettlement-Details&gt;
            &lt;Reference-Details&gt;
               &lt;REFERENCE1&gt;202422421&lt;/REFERENCE1&gt;
            &lt;/Reference-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;FECHA_LIMITE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;2025-01-24&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_DOC_CONTRIBUYENTE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DOCUMENTO_CONTRIBUYENTE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_IDENTIFICACION&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NUMERO_IDENTIFICACION&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;PRIMER_NOMBRE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;SEGUNDO_NOMBRE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;PRIMER_APELLIDO&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;SEGUNDO_APELLIDO&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DIRECCION_DEPOSITANTE&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;ORIGEN_FONDOS&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_ID_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NUMERO_ID_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NOMBRES_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;APELLIDOS_DE_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DIRECCION_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
            &lt;/Udf-Details&gt;
         &lt;/Coll-Services-Master&gt;
         &lt;FCUBS_ERROR_RESP&gt;
            &lt;ERROR&gt;
               &lt;ECODE&gt;LD-SUB002&lt;/ECODE&gt;
               &lt;EDESC&gt;Bill Number no puede estar en blanco&lt;/EDESC&gt;
            &lt;/ERROR&gt;
         &lt;/FCUBS_ERROR_RESP&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_RES_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>SrvCreateMMCollectionStandard</td><td>CreateMMCollection</td><td>JMS</td><td>N/A</td></tr><tr><td>4</td><td>20251009140151413</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;MsgRsHdr&quot;: {
        &quot;Status&quot;: {
            &quot;StatusCode&quot;: &quot;100&quot;,
            &quot;Severity&quot;: &quot;Error&quot;,
            &quot;StatusDesc&quot;: &quot;No es posible procesar la transacción. Comuníquese con la Entidad.&quot;,
            &quot;AdditionalStatus&quot;: {
                &quot;ServerStatusCode&quot;: &quot;02&quot;,
                &quot;Severity&quot;: &quot;Error&quot;,
                &quot;StatusDesc&quot;: &quot;LD-SUB002::Bill Number no puede estar en blanco&quot;
            },
            &quot;EndDt&quot;: &quot;2025-10-09T14:01:51:40&quot;
        }
    }
}</pre></details></td><td>CANALES</td><td>IBUS</td><td>SrvBillAgreementStandardPaymentFcdREST</td><td>CreateMMCollection</td><td>WS-REST</td><td>No es posible procesar la transacción. Comuníquese con la Entidad.</td></tr></table>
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
        URL de prueba: <b>POST https://10.200.157.5:7859/agreementsManagement/v1/Payments/Agreement/Notify</b>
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
        "X-RqUID": "1760040699144",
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
        "X-NextDay": "2025-10-10T15:11:39"
    },
    "Period": "2025-10-10T15:11:39",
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
        </pre>
      </details>
      </td>
      <td>
      <details>
        <summary>Mensaje de Respuesta:</summary>
        <b>Headers:</b><br/>
        <pre><b>X-Original-HTTP-Status-Code:</b> 408<br/><b>Server:</b> Apache-Coyote/1.1<br/><b>X-ApprovalId:</b> 0<br/><b>Connection:</b> close<br/><b>X-RqUID:</b> 1760040699144<br/><b>#status#:</b> HTTP/1.1 408 Request Timeout<br/><b>Content-Length:</b> 406<br/><b>Date:</b> Thu, 09 Oct 2025 20:12:05 GMT<br/><b>Content-Type:</b> application/json; charset=utf-8</pre>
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
                "StatusDesc": "User exception thrown by throw node :  - Timeout - Esperando respuesta del convenio - SrvBillAgreementStandardPaymentREST - "
            },
            "EndDt": "2025-10-09T15:12:05.6146"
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
        <table border="1" style="width:100%;"><tr><th>Log</th><th>DATE_EVT_TX</th><th>MSG_EVT_TX</th><th>IDE_EMS</th><th>IDE_PROVIDER</th><th>IDE_SERVICE</th><th>OPERATION_NAME</th><th>TYPE_INVOCATION</th><th>DESC_EVT_TX</th></tr><tr><td>1</td><td>20251009151144091</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;trace&quot;: {
        &quot;X-RqUID&quot;: &quot;1760040699144&quot;,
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
        &quot;X-NextDay&quot;: &quot;2025-10-10T15:11:39&quot;
    },
    &quot;Period&quot;: &quot;2025-10-10T15:11:39&quot;,
    &quot;InvoiceInfo&quot;: {
        &quot;AgrmId&quot;: &quot;3356&quot;,
        &quot;SvcId&quot;: &quot;RB00&quot;,
        &quot;InvoiceNum&quot;: &quot;202500105&quot;,
        &quot;Amt&quot;: 264500,
        &quot;CodeIAC&quot;: &quot;7709998086715&quot;,
        &quot;ExpDt&quot;: &quot;2025-01-24&quot;,
        &quot;PmtType&quot;: &quot;EF&quot;,
        &quot;ChType&quot;: &quot;BPOP&quot;
    },
    &quot;PmtReferences&quot;: [
        {
            &quot;Reference1&quot;: &quot;202500105&quot;,
            &quot;Reference2&quot;: &quot;Prueba2&quot;,
            &quot;Reference3&quot;: &quot;Prueba3&quot;,
            &quot;Reference4&quot;: &quot;Prueba4&quot;,
            &quot;Reference5&quot;: &quot;Prueba5&quot;
        }
    ],
    &quot;CustId&quot;: {
        &quot;CustIdentType&quot;: &quot;1&quot;,
        &quot;CustIdentNum&quot;: &quot;*****6212&quot;
    },
    &quot;PersonInfo&quot;: {
        &quot;CustId&quot;: {
            &quot;CustIdentType&quot;: &quot;1&quot;,
            &quot;CustIdentNum&quot;: &quot;*****6212&quot;
        },
        &quot;CustName&quot;: {
            &quot;FirstName&quot;: &quot;Andres&quot;,
            &quot;MiddleName&quot;: &quot;Felipe&quot;,
            &quot;LastName&quot;: &quot;Arias&quot;,
            &quot;SecondLastName&quot;: &quot;Gonzalez&quot;
        },
        &quot;Addr1&quot;: &quot;Car. 3#12-28&quot;,
        &quot;Desc&quot;: &quot;Cuenta de nomina&quot;
    },
    &quot;AdditionalData&quot;: {
        &quot;CustId&quot;: {
            &quot;CustIdentType&quot;: &quot;0&quot;,
            &quot;CustIdentNum&quot;: &quot;********8713&quot;
        },
        &quot;CustName&quot;: {
            &quot;Names&quot;: &quot;Empresa&quot;,
            &quot;Surnames&quot;: &quot;Empresa&quot;
        },
        &quot;Addr1&quot;: &quot;Car. 3A#17-28&quot;
    }
}</pre></details></td><td>CANALES</td><td>IBUS</td><td>SrvBillAgreementStandardPaymentFcdREST</td><td>PostbillAgreementPayment</td><td>WS-REST</td><td>N/A</td></tr><tr><td>2</td><td>20251009151144118</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_REQ_ENV fcub=&quot;http://fcubs.ofss.com/service/FCUBSRTService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;CNL&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;1760040699144&lt;/MSGID&gt;
         &lt;USERID&gt;CHNLUSER1&lt;/USERID&gt;
         &lt;BRANCH&gt;040&lt;/BRANCH&gt;
         &lt;SERVICE&gt;FCUBSUPService&lt;/SERVICE&gt;
         &lt;OPERATION&gt;CreateMMCollection&lt;/OPERATION&gt;
         &lt;SOURCE_OPERATION&gt;CreateMMCollection&lt;/SOURCE_OPERATION&gt;
         &lt;SOURCE_USERID&gt;****5117&lt;/SOURCE_USERID&gt;
         &lt;ADDL&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;CUTOFFSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;002&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SSUPERVISION&lt;/NAME&gt;
               &lt;VALUE&gt;2&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;TERMINAL&lt;/NAME&gt;
               &lt;VALUE&gt;192.10.20.123&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;XREF&lt;/NAME&gt;
               &lt;VALUE&gt;1760040699144&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Coll-Services-Master&gt;
            &lt;XREF&gt;1760040699144&lt;/XREF&gt;
            &lt;PRDCODE&gt;RB00&lt;/PRDCODE&gt;
            &lt;Coll-Services&gt;
               &lt;AGMNTID&gt;3356&lt;/AGMNTID&gt;
               &lt;BILLNO&gt;202500105&lt;/BILLNO&gt;
               &lt;BILLCCY&gt;COP&lt;/BILLCCY&gt;
               &lt;BILDUEDT&gt;2025-10-10&lt;/BILDUEDT&gt;
               &lt;CONSUMERNO/&gt;
               &lt;BILLAMT&gt;264500&lt;/BILLAMT&gt;
               &lt;AMTPD&gt;264500&lt;/AMTPD&gt;
            &lt;/Coll-Services&gt;
            &lt;Msettlement-Details&gt;
               &lt;STTLMODE&gt;TLR&lt;/STTLMODE&gt;
               &lt;STTLCCY&gt;COP&lt;/STTLCCY&gt;
               &lt;STTLAMT&gt;264500&lt;/STTLAMT&gt;
            &lt;/Msettlement-Details&gt;
            &lt;Reference-Details&gt;
               &lt;REFERENCE1&gt;202500105&lt;/REFERENCE1&gt;
               &lt;REFERENCE2&gt;Prueba2&lt;/REFERENCE2&gt;
               &lt;REFERENCE3&gt;Prueba3&lt;/REFERENCE3&gt;
               &lt;REFERENCE4&gt;Prueba4&lt;/REFERENCE4&gt;
               &lt;REFERENCE5&gt;Prueba5&lt;/REFERENCE5&gt;
            &lt;/Reference-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;FECHA_LIMITE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;2025-01-24&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_DOC_CONTRIBUYENTE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;1&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DOCUMENTO_CONTRIBUYENTE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;*****6212&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_IDENTIFICACION&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;1&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NUMERO_IDENTIFICACION&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;*****6212&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;PRIMER_NOMBRE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Andres&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;SEGUNDO_NOMBRE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Felipe&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;PRIMER_APELLIDO&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Arias&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;SEGUNDO_APELLIDO&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Gonzalez&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DIRECCION_DEPOSITANTE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Car. 3#12-28&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;ORIGEN_FONDOS&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Cuenta de nomina&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_ID_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;0&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NUMERO_ID_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;********8713&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NOMBRES_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Empresa&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;APELLIDOS_DE_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Empresa&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DIRECCION_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Car. 3A#17-28&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
         &lt;/Coll-Services-Master&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_REQ_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>SrvCreateMMCollectionStandard</td><td>CreateMMCollection</td><td>JMS</td><td>N/A</td></tr><tr><td>2</td><td>20251009151144134</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_REQ_ENV fcub=&quot;http://fcubs.ofss.com/service/FCUBSRTService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;CNL&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;1760040699144&lt;/MSGID&gt;
         &lt;CORRELID&gt;414d5120574d42444556425020202020687c6bbd2dc4f006&lt;/CORRELID&gt;
         &lt;USERID&gt;CHNLUSER1&lt;/USERID&gt;
         &lt;BRANCH&gt;040&lt;/BRANCH&gt;
         &lt;SERVICE&gt;FCUBSUPService&lt;/SERVICE&gt;
         &lt;OPERATION&gt;CreateMMCollection&lt;/OPERATION&gt;
         &lt;SOURCE_OPERATION&gt;CreateMMCollection&lt;/SOURCE_OPERATION&gt;
         &lt;SOURCE_USERID&gt;****5117&lt;/SOURCE_USERID&gt;
         &lt;ADDL&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;CUTOFFSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;002&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SSUPERVISION&lt;/NAME&gt;
               &lt;VALUE&gt;2&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;TERMINAL&lt;/NAME&gt;
               &lt;VALUE&gt;192.10.20.123&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;XREF&lt;/NAME&gt;
               &lt;VALUE&gt;1760040699144&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Coll-Services-Master&gt;
            &lt;XREF&gt;1760040699144&lt;/XREF&gt;
            &lt;PRDCODE&gt;RB00&lt;/PRDCODE&gt;
            &lt;Coll-Services&gt;
               &lt;AGMNTID&gt;3356&lt;/AGMNTID&gt;
               &lt;BILLNO&gt;202500105&lt;/BILLNO&gt;
               &lt;BILLCCY&gt;COP&lt;/BILLCCY&gt;
               &lt;BILDUEDT&gt;2025-10-10&lt;/BILDUEDT&gt;
               &lt;CONSUMERNO/&gt;
               &lt;BILLAMT&gt;264500&lt;/BILLAMT&gt;
               &lt;AMTPD&gt;264500&lt;/AMTPD&gt;
            &lt;/Coll-Services&gt;
            &lt;Msettlement-Details&gt;
               &lt;STTLMODE&gt;TLR&lt;/STTLMODE&gt;
               &lt;STTLCCY&gt;COP&lt;/STTLCCY&gt;
               &lt;STTLAMT&gt;264500&lt;/STTLAMT&gt;
            &lt;/Msettlement-Details&gt;
            &lt;Reference-Details&gt;
               &lt;REFERENCE1&gt;202500105&lt;/REFERENCE1&gt;
               &lt;REFERENCE2&gt;Prueba2&lt;/REFERENCE2&gt;
               &lt;REFERENCE3&gt;Prueba3&lt;/REFERENCE3&gt;
               &lt;REFERENCE4&gt;Prueba4&lt;/REFERENCE4&gt;
               &lt;REFERENCE5&gt;Prueba5&lt;/REFERENCE5&gt;
            &lt;/Reference-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;FECHA_LIMITE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;2025-01-24&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_DOC_CONTRIBUYENTE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;1&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DOCUMENTO_CONTRIBUYENTE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;*****6212&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_IDENTIFICACION&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;1&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NUMERO_IDENTIFICACION&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;*****6212&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;PRIMER_NOMBRE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Andres&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;SEGUNDO_NOMBRE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Felipe&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;PRIMER_APELLIDO&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Arias&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;SEGUNDO_APELLIDO&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Gonzalez&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DIRECCION_DEPOSITANTE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Car. 3#12-28&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;ORIGEN_FONDOS&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Cuenta de nomina&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_ID_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;0&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NUMERO_ID_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;********8713&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NOMBRES_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Empresa&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;APELLIDOS_DE_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Empresa&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DIRECCION_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Car. 3A#17-28&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
         &lt;/Coll-Services-Master&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_REQ_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>AdapterJMSRequest</td><td>AdapterJMS</td><td>JMS</td><td>N/A</td></tr><tr><td>3</td><td>20251009151144606</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_RES_ENV xmlns=&quot;http://fcubs.ofss.com/service/FCUBSUPService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;FLEXCUBE&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;1760040699144&lt;/MSGID&gt;
         &lt;CORRELID&gt;414d5120574d42444556425020202020687c6bbd2dc4f006&lt;/CORRELID&gt;
         &lt;USERID&gt;CHNLUSER1&lt;/USERID&gt;
         &lt;BRANCH&gt;040&lt;/BRANCH&gt;
         &lt;SERVICE&gt;FCUBSUPService&lt;/SERVICE&gt;
         &lt;OPERATION&gt;CreateMMCollection&lt;/OPERATION&gt;
         &lt;SOURCE_USERID&gt;****5117&lt;/SOURCE_USERID&gt;
         &lt;DESTINATION&gt;CNL&lt;/DESTINATION&gt;
         &lt;MULTITRIPID&gt;6252820008812702&lt;/MULTITRIPID&gt;
         &lt;FUNCTIONID&gt;UPGMLSTL&lt;/FUNCTIONID&gt;
         &lt;ACTION&gt;NEW&lt;/ACTION&gt;
         &lt;MSGSTAT&gt;SUCCESS&lt;/MSGSTAT&gt;
         &lt;ADDL&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;CUTOFFSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;002&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SERVERSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;HOST&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SSUPERVISION&lt;/NAME&gt;
               &lt;VALUE&gt;2&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;TERMINAL&lt;/NAME&gt;
               &lt;VALUE&gt;192.10.20.123&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;XREF&lt;/NAME&gt;
               &lt;VALUE&gt;1760040699144&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Coll-Services-Master&gt;
            &lt;CONTREFNO&gt;040RB00O98044019&lt;/CONTREFNO&gt;
            &lt;PRDCODE&gt;RB00&lt;/PRDCODE&gt;
            &lt;XREF&gt;1760040699144&lt;/XREF&gt;
            &lt;MAKERID&gt;CHNLUSER1&lt;/MAKERID&gt;
            &lt;MAKERSTAMP&gt;2025-10-09 15:11:44&lt;/MAKERSTAMP&gt;
            &lt;CHECKERID&gt;CHNLUSER1&lt;/CHECKERID&gt;
            &lt;CHECKERSTAMP&gt;2025-10-09 15:11:44&lt;/CHECKERSTAMP&gt;
            &lt;AUTHSTAT&gt;A&lt;/AUTHSTAT&gt;
            &lt;CONTSTAT&gt;A&lt;/CONTSTAT&gt;
            &lt;BILLCCY&gt;COP&lt;/BILLCCY&gt;
            &lt;DENOMAMT&gt;264500&lt;/DENOMAMT&gt;
            &lt;Coll-Services&gt;
               &lt;COLLSTAT&gt;P&lt;/COLLSTAT&gt;
               &lt;CONTREFNO&gt;040RB00O98044019&lt;/CONTREFNO&gt;
               &lt;AGMNTID&gt;3356&lt;/AGMNTID&gt;
               &lt;MODEOFACCESS&gt;F&lt;/MODEOFACCESS&gt;
               &lt;BILDUEDT&gt;2025-10-10&lt;/BILDUEDT&gt;
               &lt;BILLCCY&gt;COP&lt;/BILLCCY&gt;
               &lt;BILLAMT&gt;264500&lt;/BILLAMT&gt;
               &lt;BILLNO&gt;202500105&lt;/BILLNO&gt;
               &lt;LCYAMT&gt;264500&lt;/LCYAMT&gt;
               &lt;NETAMT&gt;264500&lt;/NETAMT&gt;
               &lt;READJAMT&gt;0&lt;/READJAMT&gt;
               &lt;CUSTACNO&gt;259095909&lt;/CUSTACNO&gt;
               &lt;CUSTACNCCY&gt;COP&lt;/CUSTACNCCY&gt;
               &lt;CUSTNO&gt;000094118&lt;/CUSTNO&gt;
               &lt;CUSTACNBRN&gt;733&lt;/CUSTACNBRN&gt;
               &lt;AMTPD&gt;264500&lt;/AMTPD&gt;
               &lt;CHAR_FIELD11&gt;CR 44 No 38 11&lt;/CHAR_FIELD11&gt;
               &lt;CHAR_FIELD13&gt;38901020061&lt;/CHAR_FIELD13&gt;
            &lt;/Coll-Services&gt;
            &lt;Details&gt;
               &lt;STTLMODE&gt;TLR&lt;/STTLMODE&gt;
               &lt;STTLCCY&gt;COP&lt;/STTLCCY&gt;
               &lt;STTLAMT&gt;264500&lt;/STTLAMT&gt;
               &lt;STTLBRN&gt;040&lt;/STTLBRN&gt;
            &lt;/Details&gt;
         &lt;/Coll-Services-Master&gt;
         &lt;FCUBS_WARNING_RESP&gt;
            &lt;WARNING&gt;
               &lt;WCODE&gt;ST-ACC-BRN&lt;/WCODE&gt;
               &lt;WDESC&gt;040&lt;/WDESC&gt;
            &lt;/WARNING&gt;
            &lt;WARNING&gt;
               &lt;WCODE&gt;WF-2011&lt;/WCODE&gt;
               &lt;WDESC&gt;La transacción se ha completado correctamente&lt;/WDESC&gt;
            &lt;/WARNING&gt;
         &lt;/FCUBS_WARNING_RESP&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_RES_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>AdapterJMSResponse</td><td>AdapterJMS</td><td>JMS</td><td>N/A</td></tr><tr><td>3</td><td>20251009151144634</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_RES_ENV xmlns=&quot;http://fcubs.ofss.com/service/FCUBSUPService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;FLEXCUBE&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;1760040699144&lt;/MSGID&gt;
         &lt;CORRELID&gt;414d5120574d42444556425020202020687c6bbd2dc4f006&lt;/CORRELID&gt;
         &lt;USERID&gt;CHNLUSER1&lt;/USERID&gt;
         &lt;BRANCH&gt;040&lt;/BRANCH&gt;
         &lt;SERVICE&gt;FCUBSUPService&lt;/SERVICE&gt;
         &lt;OPERATION&gt;CreateMMCollection&lt;/OPERATION&gt;
         &lt;SOURCE_USERID&gt;****5117&lt;/SOURCE_USERID&gt;
         &lt;DESTINATION&gt;CNL&lt;/DESTINATION&gt;
         &lt;MULTITRIPID&gt;6252820008812702&lt;/MULTITRIPID&gt;
         &lt;FUNCTIONID&gt;UPGMLSTL&lt;/FUNCTIONID&gt;
         &lt;ACTION&gt;NEW&lt;/ACTION&gt;
         &lt;MSGSTAT&gt;SUCCESS&lt;/MSGSTAT&gt;
         &lt;ADDL&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;CUTOFFSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;002&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SERVERSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;HOST&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SSUPERVISION&lt;/NAME&gt;
               &lt;VALUE&gt;2&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;TERMINAL&lt;/NAME&gt;
               &lt;VALUE&gt;192.10.20.123&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;XREF&lt;/NAME&gt;
               &lt;VALUE&gt;1760040699144&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Coll-Services-Master&gt;
            &lt;CONTREFNO&gt;040RB00O98044019&lt;/CONTREFNO&gt;
            &lt;PRDCODE&gt;RB00&lt;/PRDCODE&gt;
            &lt;XREF&gt;1760040699144&lt;/XREF&gt;
            &lt;MAKERID&gt;CHNLUSER1&lt;/MAKERID&gt;
            &lt;MAKERSTAMP&gt;2025-10-09 15:11:44&lt;/MAKERSTAMP&gt;
            &lt;CHECKERID&gt;CHNLUSER1&lt;/CHECKERID&gt;
            &lt;CHECKERSTAMP&gt;2025-10-09 15:11:44&lt;/CHECKERSTAMP&gt;
            &lt;AUTHSTAT&gt;A&lt;/AUTHSTAT&gt;
            &lt;CONTSTAT&gt;A&lt;/CONTSTAT&gt;
            &lt;BILLCCY&gt;COP&lt;/BILLCCY&gt;
            &lt;DENOMAMT&gt;264500&lt;/DENOMAMT&gt;
            &lt;Coll-Services&gt;
               &lt;COLLSTAT&gt;P&lt;/COLLSTAT&gt;
               &lt;CONTREFNO&gt;040RB00O98044019&lt;/CONTREFNO&gt;
               &lt;AGMNTID&gt;3356&lt;/AGMNTID&gt;
               &lt;MODEOFACCESS&gt;F&lt;/MODEOFACCESS&gt;
               &lt;BILDUEDT&gt;2025-10-10&lt;/BILDUEDT&gt;
               &lt;BILLCCY&gt;COP&lt;/BILLCCY&gt;
               &lt;BILLAMT&gt;264500&lt;/BILLAMT&gt;
               &lt;BILLNO&gt;202500105&lt;/BILLNO&gt;
               &lt;LCYAMT&gt;264500&lt;/LCYAMT&gt;
               &lt;NETAMT&gt;264500&lt;/NETAMT&gt;
               &lt;READJAMT&gt;0&lt;/READJAMT&gt;
               &lt;CUSTACNO&gt;259095909&lt;/CUSTACNO&gt;
               &lt;CUSTACNCCY&gt;COP&lt;/CUSTACNCCY&gt;
               &lt;CUSTNO&gt;000094118&lt;/CUSTNO&gt;
               &lt;CUSTACNBRN&gt;733&lt;/CUSTACNBRN&gt;
               &lt;AMTPD&gt;264500&lt;/AMTPD&gt;
               &lt;CHAR_FIELD11&gt;CR 44 No 38 11&lt;/CHAR_FIELD11&gt;
               &lt;CHAR_FIELD13&gt;38901020061&lt;/CHAR_FIELD13&gt;
            &lt;/Coll-Services&gt;
            &lt;Details&gt;
               &lt;STTLMODE&gt;TLR&lt;/STTLMODE&gt;
               &lt;STTLCCY&gt;COP&lt;/STTLCCY&gt;
               &lt;STTLAMT&gt;264500&lt;/STTLAMT&gt;
               &lt;STTLBRN&gt;040&lt;/STTLBRN&gt;
            &lt;/Details&gt;
         &lt;/Coll-Services-Master&gt;
         &lt;FCUBS_WARNING_RESP&gt;
            &lt;WARNING&gt;
               &lt;WCODE&gt;ST-ACC-BRN&lt;/WCODE&gt;
               &lt;WDESC&gt;040&lt;/WDESC&gt;
            &lt;/WARNING&gt;
            &lt;WARNING&gt;
               &lt;WCODE&gt;WF-2011&lt;/WCODE&gt;
               &lt;WDESC&gt;La transacción se ha completado correctamente&lt;/WDESC&gt;
            &lt;/WARNING&gt;
         &lt;/FCUBS_WARNING_RESP&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_RES_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>SrvCreateMMCollectionStandard</td><td>CreateMMCollection</td><td>JMS</td><td>N/A</td></tr><tr><td>2</td><td>20251009151144665</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;Period&quot;: &quot;2025-10-10T15:11:39&quot;,
    &quot;InvoiceInfo&quot;: {
        &quot;AgrmId&quot;: &quot;3356&quot;,
        &quot;SvcId&quot;: &quot;RB00&quot;,
        &quot;InvoiceNum&quot;: &quot;202500105&quot;,
        &quot;Amt&quot;: 264500,
        &quot;CodeIAC&quot;: &quot;7709998086715&quot;,
        &quot;ExpDt&quot;: &quot;2025-01-24&quot;,
        &quot;PmtType&quot;: &quot;EF&quot;,
        &quot;ChType&quot;: &quot;BPOP&quot;
    },
    &quot;PmtReferences&quot;: [
        {
            &quot;Reference1&quot;: &quot;202500105&quot;,
            &quot;Reference2&quot;: &quot;Prueba2&quot;,
            &quot;Reference3&quot;: &quot;Prueba3&quot;,
            &quot;Reference4&quot;: &quot;Prueba4&quot;,
            &quot;Reference5&quot;: &quot;Prueba5&quot;
        }
    ],
    &quot;CustId&quot;: {
        &quot;CustIdentType&quot;: &quot;1&quot;,
        &quot;CustIdentNum&quot;: &quot;*****6212&quot;
    },
    &quot;PersonInfo&quot;: {
        &quot;CustId&quot;: {
            &quot;CustIdentType&quot;: &quot;1&quot;,
            &quot;CustIdentNum&quot;: &quot;*****6212&quot;
        },
        &quot;CustName&quot;: {
            &quot;FirstName&quot;: &quot;Andres&quot;,
            &quot;MiddleName&quot;: &quot;Felipe&quot;,
            &quot;LastName&quot;: &quot;Arias&quot;,
            &quot;SecondLastName&quot;: &quot;Gonzalez&quot;
        },
        &quot;Addr1&quot;: &quot;Car. 3#12-28&quot;,
        &quot;Desc&quot;: &quot;Cuenta de nomina&quot;
    },
    &quot;AdditionalData&quot;: {
        &quot;CustId&quot;: {
            &quot;CustIdentType&quot;: &quot;0&quot;,
            &quot;CustIdentNum&quot;: &quot;********8713&quot;
        },
        &quot;CustName&quot;: {
            &quot;Names&quot;: &quot;Empresa&quot;,
            &quot;Surnames&quot;: &quot;Empresa&quot;
        },
        &quot;Addr1&quot;: &quot;Car. 3A#17-28&quot;
    }
}</pre></details></td><td>CANALES</td><td>CONVENIO</td><td>SrvBillAgreementStandardPaymentREST</td><td>PostbillAgreementPayment</td><td>REST</td><td>N/A</td></tr><tr><td>2</td><td>20251009151205626</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_REQ_ENV xmlns=&quot;http://fcubs.ofss.com/service/FCUBSRTService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;CNL&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;76004069914405626360&lt;/MSGID&gt;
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
               &lt;VALUE&gt;1760040699144&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Transaction-Details&gt;
            &lt;XREF&gt;1760040699144&lt;/XREF&gt;
         &lt;/Transaction-Details&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_REQ_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>SrvReverseUPTransactionStandard</td><td>ReverseUPTransaction</td><td>JMS</td><td>N/A</td></tr><tr><td>2</td><td>20251009151205635</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_REQ_ENV xmlns=&quot;http://fcubs.ofss.com/service/FCUBSRTService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;CNL&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;76004069914405626360&lt;/MSGID&gt;
         &lt;CORRELID&gt;414d5120574d42444556425020202020687c6bbd2dc4c506&lt;/CORRELID&gt;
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
               &lt;VALUE&gt;1760040699144&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Transaction-Details&gt;
            &lt;XREF&gt;1760040699144&lt;/XREF&gt;
         &lt;/Transaction-Details&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_REQ_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>AdapterJMSRequest</td><td>AdapterJMS</td><td>JMS</td><td>N/A</td></tr><tr><td>3</td><td>20251009151205947</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_RES_ENV xmlns=&quot;http://fcubs.ofss.com/service/FCUBSUPService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;FLEXCUBE&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;76004069914405626360&lt;/MSGID&gt;
         &lt;CORRELID&gt;414d5120574d42444556425020202020687c6bbd2dc4c506&lt;/CORRELID&gt;
         &lt;USERID&gt;CHNLUSER1&lt;/USERID&gt;
         &lt;BRANCH&gt;040&lt;/BRANCH&gt;
         &lt;SERVICE&gt;FCUBSUPService&lt;/SERVICE&gt;
         &lt;OPERATION&gt;ReverseUPTransaction&lt;/OPERATION&gt;
         &lt;SOURCE_USERID&gt;****5117&lt;/SOURCE_USERID&gt;
         &lt;DESTINATION&gt;CNL&lt;/DESTINATION&gt;
         &lt;MULTITRIPID&gt;6252820008812704&lt;/MULTITRIPID&gt;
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
               &lt;VALUE&gt;1760040699144&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Transaction-Details&gt;
            &lt;XREF&gt;1760040699144&lt;/XREF&gt;
            &lt;FCCREF&gt;040RB00O98044019&lt;/FCCREF&gt;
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
            &lt;MAKERSTAMP&gt;2025-10-09 15:12:05&lt;/MAKERSTAMP&gt;
            &lt;CHECKERID&gt;SYSTEM&lt;/CHECKERID&gt;
            &lt;CHECKERSTAMP&gt;2025-10-09 15:12:05&lt;/CHECKERSTAMP&gt;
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
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>AdapterJMSResponse</td><td>AdapterJMS</td><td>JMS</td><td>N/A</td></tr><tr><td>3</td><td>20251009151205965</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_RES_ENV xmlns=&quot;http://fcubs.ofss.com/service/FCUBSUPService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;FLEXCUBE&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;76004069914405626360&lt;/MSGID&gt;
         &lt;CORRELID&gt;414d5120574d42444556425020202020687c6bbd2dc4c506&lt;/CORRELID&gt;
         &lt;USERID&gt;CHNLUSER1&lt;/USERID&gt;
         &lt;BRANCH&gt;040&lt;/BRANCH&gt;
         &lt;SERVICE&gt;FCUBSUPService&lt;/SERVICE&gt;
         &lt;OPERATION&gt;ReverseUPTransaction&lt;/OPERATION&gt;
         &lt;SOURCE_USERID&gt;****5117&lt;/SOURCE_USERID&gt;
         &lt;DESTINATION&gt;CNL&lt;/DESTINATION&gt;
         &lt;MULTITRIPID&gt;6252820008812704&lt;/MULTITRIPID&gt;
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
               &lt;VALUE&gt;1760040699144&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Transaction-Details&gt;
            &lt;XREF&gt;1760040699144&lt;/XREF&gt;
            &lt;FCCREF&gt;040RB00O98044019&lt;/FCCREF&gt;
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
            &lt;MAKERSTAMP&gt;2025-10-09 15:12:05&lt;/MAKERSTAMP&gt;
            &lt;CHECKERID&gt;SYSTEM&lt;/CHECKERID&gt;
            &lt;CHECKERSTAMP&gt;2025-10-09 15:12:05&lt;/CHECKERSTAMP&gt;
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
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>SrvReverseUPTransactionStandard</td><td>ReverseUPTransaction</td><td>JMS</td><td>N/A</td></tr><tr><td>4</td><td>20251009151205977</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;MsgRsHdr&quot;: {
        &quot;Status&quot;: {
            &quot;StatusCode&quot;: &quot;300&quot;,
            &quot;Severity&quot;: &quot;Error&quot;,
            &quot;StatusDesc&quot;: &quot;No es posible procesar la transaccion - Problemas tecnicos. Por favor intente mas tarde.&quot;,
            &quot;AdditionalStatus&quot;: {
                &quot;ServerStatusCode&quot;: &quot;91&quot;,
                &quot;Severity&quot;: &quot;Error&quot;,
                &quot;StatusDesc&quot;: &quot;User exception thrown by throw node :  - Timeout - Esperando respuesta del convenio - SrvBillAgreementStandardPaymentREST - &quot;
            },
            &quot;EndDt&quot;: &quot;2025-10-09T15:12:05.6146&quot;
        }
    }
}</pre></details></td><td>CANALES</td><td>IBUS</td><td>SrvBillAgreementStandardPaymentFcdREST</td><td>PostbillAgreementPayment</td><td>WS-REST</td><td>No es posible procesar la transaccion - Problemas tecnicos. Por favor intente mas tarde.</td></tr><tr><td colspan="9"><b>Excepción:</b> 91: User exception thrown by throw node :  - Timeout - Esperando respuesta del convenio - SrvBillAgreementStandardPaymentREST -</td></tr></table>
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
        URL de prueba: <b>POST https://10.200.157.5:7859/agreementsManagement/v1/Payments/Agreement/Notify</b>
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
        "X-RqUID": "1760037092268",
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
        "X-NextDay": "2025-10-10T14:11:32"
    },
    "Period": "2025-10-10T14:11:32",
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
        </pre>
      </details>
      </td>
      <td>
      <details>
        <summary>Mensaje de Respuesta:</summary>
        <b>Headers:</b><br/>
        <pre><b>X-Original-HTTP-Status-Code:</b> 500<br/><b>Server:</b> Apache-Coyote/1.1<br/><b>X-ApprovalId:</b> 0<br/><b>Connection:</b> close<br/><b>X-RqUID:</b> 1760037092268<br/><b>#status#:</b> HTTP/1.1 500 Internal Server Error<br/><b>Content-Length:</b> 1050<br/><b>Date:</b> Thu, 09 Oct 2025 19:11:33 GMT<br/><b>Content-Type:</b> application/json; charset=utf-8</pre>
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
                "StatusDesc": "Failed to put message :  - co.com.bancopopular.payments.services.orq.BillAgreementStandardPayment_Orq02.CmpValidateResp -  - Error detected, rethrowing -  - co.com.bancopopular.payments.services.orq.BillAgreementStandardOrq02.Main -  - 25.4 -  - PROPAGATE TO TERMINAL 'out' FINALIZE DEFAULT DELETE NONE; -  - Caught exception and rethrowing -  - co.com.bancopopular.payments.services.orq.BillAgreementStandardPayment_Orq02.MQINP.SRV.REQ -  - Single error whilst putting to a queue -  - co.com.bancopopular.payments.services.orq.BillAgreementStandardPayment_Orq02.MQINP.SRV.REQ -  - Failed to put message -  - -1 -  - MQW102 -  - 2051 -  - WMBDEVBP -  - MQINP.BILAGREEMENTSTANDARD.CNV.REQ -  - co.com.bancopopular.payments.services.orq.BillAgreementStandardPayment_Orq02.MQINP.SRV.REQ - "
            },
            "EndDt": "2025-10-09T14:11:33.8988"
        }
    }
}
        </pre>
      </details>
      </td>
      <td rowspan="1">Funciona</td>
      <td rowspan="1">Ejecutar el escenario exitoso del proyecto SoapUi después de haber inhibido la cola  MQINP.BILAGREEMENTSTANDARD.CNV.REQ del especifico SrvBillAgreementStandardPaymentREST.</td>
    </tr>
    <tr>
      <td colspan="7">
      <details>
        <summary>Traza del Servicio:</summary>
        <table border="1" style="width:100%;"><tr><th>Log</th><th>DATE_EVT_TX</th><th>MSG_EVT_TX</th><th>IDE_EMS</th><th>IDE_PROVIDER</th><th>IDE_SERVICE</th><th>OPERATION_NAME</th><th>TYPE_INVOCATION</th><th>DESC_EVT_TX</th></tr><tr><td>1</td><td>20251009141132358</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;trace&quot;: {
        &quot;X-RqUID&quot;: &quot;1760037092268&quot;,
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
        &quot;X-NextDay&quot;: &quot;2025-10-10T14:11:32&quot;
    },
    &quot;Period&quot;: &quot;2025-10-10T14:11:32&quot;,
    &quot;InvoiceInfo&quot;: {
        &quot;AgrmId&quot;: &quot;3356&quot;,
        &quot;SvcId&quot;: &quot;RB00&quot;,
        &quot;InvoiceNum&quot;: &quot;202500105&quot;,
        &quot;Amt&quot;: 264500,
        &quot;CodeIAC&quot;: &quot;7709998086715&quot;,
        &quot;ExpDt&quot;: &quot;2025-01-24&quot;,
        &quot;PmtType&quot;: &quot;EF&quot;,
        &quot;ChType&quot;: &quot;BPOP&quot;
    },
    &quot;PmtReferences&quot;: [
        {
            &quot;Reference1&quot;: &quot;202500105&quot;,
            &quot;Reference2&quot;: &quot;Prueba2&quot;,
            &quot;Reference3&quot;: &quot;Prueba3&quot;,
            &quot;Reference4&quot;: &quot;Prueba4&quot;,
            &quot;Reference5&quot;: &quot;Prueba5&quot;
        }
    ],
    &quot;CustId&quot;: {
        &quot;CustIdentType&quot;: &quot;1&quot;,
        &quot;CustIdentNum&quot;: &quot;*****6212&quot;
    },
    &quot;PersonInfo&quot;: {
        &quot;CustId&quot;: {
            &quot;CustIdentType&quot;: &quot;1&quot;,
            &quot;CustIdentNum&quot;: &quot;*****6212&quot;
        },
        &quot;CustName&quot;: {
            &quot;FirstName&quot;: &quot;Andres&quot;,
            &quot;MiddleName&quot;: &quot;Felipe&quot;,
            &quot;LastName&quot;: &quot;Arias&quot;,
            &quot;SecondLastName&quot;: &quot;Gonzalez&quot;
        },
        &quot;Addr1&quot;: &quot;Car. 3#12-28&quot;,
        &quot;Desc&quot;: &quot;Cuenta de nomina&quot;
    },
    &quot;AdditionalData&quot;: {
        &quot;CustId&quot;: {
            &quot;CustIdentType&quot;: &quot;0&quot;,
            &quot;CustIdentNum&quot;: &quot;********8713&quot;
        },
        &quot;CustName&quot;: {
            &quot;Names&quot;: &quot;Empresa&quot;,
            &quot;Surnames&quot;: &quot;Empresa&quot;
        },
        &quot;Addr1&quot;: &quot;Car. 3A#17-28&quot;
    }
}</pre></details></td><td>CANALES</td><td>IBUS</td><td>SrvBillAgreementStandardPaymentFcdREST</td><td>PostbillAgreementPayment</td><td>WS-REST</td><td>N/A</td></tr><tr><td>2</td><td>20251009141132373</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_REQ_ENV fcub=&quot;http://fcubs.ofss.com/service/FCUBSRTService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;CNL&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;1760037092268&lt;/MSGID&gt;
         &lt;USERID&gt;CHNLUSER1&lt;/USERID&gt;
         &lt;BRANCH&gt;040&lt;/BRANCH&gt;
         &lt;SERVICE&gt;FCUBSUPService&lt;/SERVICE&gt;
         &lt;OPERATION&gt;CreateMMCollection&lt;/OPERATION&gt;
         &lt;SOURCE_OPERATION&gt;CreateMMCollection&lt;/SOURCE_OPERATION&gt;
         &lt;SOURCE_USERID&gt;****5117&lt;/SOURCE_USERID&gt;
         &lt;ADDL&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;CUTOFFSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;002&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SSUPERVISION&lt;/NAME&gt;
               &lt;VALUE&gt;2&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;TERMINAL&lt;/NAME&gt;
               &lt;VALUE&gt;192.10.20.123&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;XREF&lt;/NAME&gt;
               &lt;VALUE&gt;1760037092268&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Coll-Services-Master&gt;
            &lt;XREF&gt;1760037092268&lt;/XREF&gt;
            &lt;PRDCODE&gt;RB00&lt;/PRDCODE&gt;
            &lt;Coll-Services&gt;
               &lt;AGMNTID&gt;3356&lt;/AGMNTID&gt;
               &lt;BILLNO&gt;202500105&lt;/BILLNO&gt;
               &lt;BILLCCY&gt;COP&lt;/BILLCCY&gt;
               &lt;BILDUEDT&gt;2025-10-10&lt;/BILDUEDT&gt;
               &lt;CONSUMERNO/&gt;
               &lt;BILLAMT&gt;264500&lt;/BILLAMT&gt;
               &lt;AMTPD&gt;264500&lt;/AMTPD&gt;
            &lt;/Coll-Services&gt;
            &lt;Msettlement-Details&gt;
               &lt;STTLMODE&gt;TLR&lt;/STTLMODE&gt;
               &lt;STTLCCY&gt;COP&lt;/STTLCCY&gt;
               &lt;STTLAMT&gt;264500&lt;/STTLAMT&gt;
            &lt;/Msettlement-Details&gt;
            &lt;Reference-Details&gt;
               &lt;REFERENCE1&gt;202500105&lt;/REFERENCE1&gt;
               &lt;REFERENCE2&gt;Prueba2&lt;/REFERENCE2&gt;
               &lt;REFERENCE3&gt;Prueba3&lt;/REFERENCE3&gt;
               &lt;REFERENCE4&gt;Prueba4&lt;/REFERENCE4&gt;
               &lt;REFERENCE5&gt;Prueba5&lt;/REFERENCE5&gt;
            &lt;/Reference-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;FECHA_LIMITE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;2025-01-24&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_DOC_CONTRIBUYENTE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;1&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DOCUMENTO_CONTRIBUYENTE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;*****6212&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_IDENTIFICACION&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;1&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NUMERO_IDENTIFICACION&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;*****6212&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;PRIMER_NOMBRE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Andres&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;SEGUNDO_NOMBRE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Felipe&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;PRIMER_APELLIDO&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Arias&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;SEGUNDO_APELLIDO&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Gonzalez&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DIRECCION_DEPOSITANTE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Car. 3#12-28&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;ORIGEN_FONDOS&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Cuenta de nomina&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_ID_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;0&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NUMERO_ID_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;********8713&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NOMBRES_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Empresa&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;APELLIDOS_DE_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Empresa&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DIRECCION_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Car. 3A#17-28&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
         &lt;/Coll-Services-Master&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_REQ_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>SrvCreateMMCollectionStandard</td><td>CreateMMCollection</td><td>JMS</td><td>N/A</td></tr><tr><td>2</td><td>20251009141132383</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_REQ_ENV fcub=&quot;http://fcubs.ofss.com/service/FCUBSRTService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;CNL&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;1760037092268&lt;/MSGID&gt;
         &lt;CORRELID&gt;414d5120574d42444556425020202020687c6bbd2db9eb11&lt;/CORRELID&gt;
         &lt;USERID&gt;CHNLUSER1&lt;/USERID&gt;
         &lt;BRANCH&gt;040&lt;/BRANCH&gt;
         &lt;SERVICE&gt;FCUBSUPService&lt;/SERVICE&gt;
         &lt;OPERATION&gt;CreateMMCollection&lt;/OPERATION&gt;
         &lt;SOURCE_OPERATION&gt;CreateMMCollection&lt;/SOURCE_OPERATION&gt;
         &lt;SOURCE_USERID&gt;****5117&lt;/SOURCE_USERID&gt;
         &lt;ADDL&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;CUTOFFSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;002&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SSUPERVISION&lt;/NAME&gt;
               &lt;VALUE&gt;2&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;TERMINAL&lt;/NAME&gt;
               &lt;VALUE&gt;192.10.20.123&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;XREF&lt;/NAME&gt;
               &lt;VALUE&gt;1760037092268&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Coll-Services-Master&gt;
            &lt;XREF&gt;1760037092268&lt;/XREF&gt;
            &lt;PRDCODE&gt;RB00&lt;/PRDCODE&gt;
            &lt;Coll-Services&gt;
               &lt;AGMNTID&gt;3356&lt;/AGMNTID&gt;
               &lt;BILLNO&gt;202500105&lt;/BILLNO&gt;
               &lt;BILLCCY&gt;COP&lt;/BILLCCY&gt;
               &lt;BILDUEDT&gt;2025-10-10&lt;/BILDUEDT&gt;
               &lt;CONSUMERNO/&gt;
               &lt;BILLAMT&gt;264500&lt;/BILLAMT&gt;
               &lt;AMTPD&gt;264500&lt;/AMTPD&gt;
            &lt;/Coll-Services&gt;
            &lt;Msettlement-Details&gt;
               &lt;STTLMODE&gt;TLR&lt;/STTLMODE&gt;
               &lt;STTLCCY&gt;COP&lt;/STTLCCY&gt;
               &lt;STTLAMT&gt;264500&lt;/STTLAMT&gt;
            &lt;/Msettlement-Details&gt;
            &lt;Reference-Details&gt;
               &lt;REFERENCE1&gt;202500105&lt;/REFERENCE1&gt;
               &lt;REFERENCE2&gt;Prueba2&lt;/REFERENCE2&gt;
               &lt;REFERENCE3&gt;Prueba3&lt;/REFERENCE3&gt;
               &lt;REFERENCE4&gt;Prueba4&lt;/REFERENCE4&gt;
               &lt;REFERENCE5&gt;Prueba5&lt;/REFERENCE5&gt;
            &lt;/Reference-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;FECHA_LIMITE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;2025-01-24&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_DOC_CONTRIBUYENTE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;1&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DOCUMENTO_CONTRIBUYENTE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;*****6212&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_IDENTIFICACION&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;1&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NUMERO_IDENTIFICACION&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;*****6212&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;PRIMER_NOMBRE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Andres&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;SEGUNDO_NOMBRE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Felipe&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;PRIMER_APELLIDO&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Arias&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;SEGUNDO_APELLIDO&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Gonzalez&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DIRECCION_DEPOSITANTE&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Car. 3#12-28&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;ORIGEN_FONDOS&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Cuenta de nomina&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;TIPO_ID_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;0&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NUMERO_ID_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;********8713&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;NOMBRES_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Empresa&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;APELLIDOS_DE_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Empresa&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
            &lt;Udf-Details&gt;
               &lt;FIELD_NAME&gt;DIRECCION_QUIEN_ORDENA&lt;/FIELD_NAME&gt;
               &lt;FIELD_VALUE&gt;Car. 3A#17-28&lt;/FIELD_VALUE&gt;
            &lt;/Udf-Details&gt;
         &lt;/Coll-Services-Master&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_REQ_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>AdapterJMSRequest</td><td>AdapterJMS</td><td>JMS</td><td>N/A</td></tr><tr><td>3</td><td>20251009141132906</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_RES_ENV xmlns=&quot;http://fcubs.ofss.com/service/FCUBSUPService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;FLEXCUBE&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;1760037092268&lt;/MSGID&gt;
         &lt;CORRELID&gt;414d5120574d42444556425020202020687c6bbd2db9eb11&lt;/CORRELID&gt;
         &lt;USERID&gt;CHNLUSER1&lt;/USERID&gt;
         &lt;BRANCH&gt;040&lt;/BRANCH&gt;
         &lt;SERVICE&gt;FCUBSUPService&lt;/SERVICE&gt;
         &lt;OPERATION&gt;CreateMMCollection&lt;/OPERATION&gt;
         &lt;SOURCE_USERID&gt;****5117&lt;/SOURCE_USERID&gt;
         &lt;DESTINATION&gt;CNL&lt;/DESTINATION&gt;
         &lt;MULTITRIPID&gt;6252820008812645&lt;/MULTITRIPID&gt;
         &lt;FUNCTIONID&gt;UPGMLSTL&lt;/FUNCTIONID&gt;
         &lt;ACTION&gt;NEW&lt;/ACTION&gt;
         &lt;MSGSTAT&gt;SUCCESS&lt;/MSGSTAT&gt;
         &lt;ADDL&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;CUTOFFSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;002&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SERVERSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;HOST&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SSUPERVISION&lt;/NAME&gt;
               &lt;VALUE&gt;2&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;TERMINAL&lt;/NAME&gt;
               &lt;VALUE&gt;192.10.20.123&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;XREF&lt;/NAME&gt;
               &lt;VALUE&gt;1760037092268&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Coll-Services-Master&gt;
            &lt;CONTREFNO&gt;040RB00O98044013&lt;/CONTREFNO&gt;
            &lt;PRDCODE&gt;RB00&lt;/PRDCODE&gt;
            &lt;XREF&gt;1760037092268&lt;/XREF&gt;
            &lt;MAKERID&gt;CHNLUSER1&lt;/MAKERID&gt;
            &lt;MAKERSTAMP&gt;2025-10-09 14:11:32&lt;/MAKERSTAMP&gt;
            &lt;CHECKERID&gt;CHNLUSER1&lt;/CHECKERID&gt;
            &lt;CHECKERSTAMP&gt;2025-10-09 14:11:32&lt;/CHECKERSTAMP&gt;
            &lt;AUTHSTAT&gt;A&lt;/AUTHSTAT&gt;
            &lt;CONTSTAT&gt;A&lt;/CONTSTAT&gt;
            &lt;BILLCCY&gt;COP&lt;/BILLCCY&gt;
            &lt;DENOMAMT&gt;264500&lt;/DENOMAMT&gt;
            &lt;Coll-Services&gt;
               &lt;COLLSTAT&gt;P&lt;/COLLSTAT&gt;
               &lt;CONTREFNO&gt;040RB00O98044013&lt;/CONTREFNO&gt;
               &lt;AGMNTID&gt;3356&lt;/AGMNTID&gt;
               &lt;MODEOFACCESS&gt;F&lt;/MODEOFACCESS&gt;
               &lt;BILDUEDT&gt;2025-10-10&lt;/BILDUEDT&gt;
               &lt;BILLCCY&gt;COP&lt;/BILLCCY&gt;
               &lt;BILLAMT&gt;264500&lt;/BILLAMT&gt;
               &lt;BILLNO&gt;202500105&lt;/BILLNO&gt;
               &lt;LCYAMT&gt;264500&lt;/LCYAMT&gt;
               &lt;NETAMT&gt;264500&lt;/NETAMT&gt;
               &lt;READJAMT&gt;0&lt;/READJAMT&gt;
               &lt;CUSTACNO&gt;259095909&lt;/CUSTACNO&gt;
               &lt;CUSTACNCCY&gt;COP&lt;/CUSTACNCCY&gt;
               &lt;CUSTNO&gt;000094118&lt;/CUSTNO&gt;
               &lt;CUSTACNBRN&gt;733&lt;/CUSTACNBRN&gt;
               &lt;AMTPD&gt;264500&lt;/AMTPD&gt;
               &lt;CHAR_FIELD11&gt;CR 44 No 38 11&lt;/CHAR_FIELD11&gt;
               &lt;CHAR_FIELD13&gt;38901020061&lt;/CHAR_FIELD13&gt;
            &lt;/Coll-Services&gt;
            &lt;Details&gt;
               &lt;STTLMODE&gt;TLR&lt;/STTLMODE&gt;
               &lt;STTLCCY&gt;COP&lt;/STTLCCY&gt;
               &lt;STTLAMT&gt;264500&lt;/STTLAMT&gt;
               &lt;STTLBRN&gt;040&lt;/STTLBRN&gt;
            &lt;/Details&gt;
         &lt;/Coll-Services-Master&gt;
         &lt;FCUBS_WARNING_RESP&gt;
            &lt;WARNING&gt;
               &lt;WCODE&gt;ST-ACC-BRN&lt;/WCODE&gt;
               &lt;WDESC&gt;040&lt;/WDESC&gt;
            &lt;/WARNING&gt;
            &lt;WARNING&gt;
               &lt;WCODE&gt;WF-2011&lt;/WCODE&gt;
               &lt;WDESC&gt;La transacción se ha completado correctamente&lt;/WDESC&gt;
            &lt;/WARNING&gt;
         &lt;/FCUBS_WARNING_RESP&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_RES_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>AdapterJMSResponse</td><td>AdapterJMS</td><td>JMS</td><td>N/A</td></tr><tr><td>3</td><td>20251009141132927</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;
   &lt;FCUBS_RES_ENV xmlns=&quot;http://fcubs.ofss.com/service/FCUBSUPService&quot;&gt;
      &lt;FCUBS_HEADER&gt;
         &lt;SOURCE&gt;FLEXCUBE&lt;/SOURCE&gt;
         &lt;UBSCOMP&gt;FCUBS&lt;/UBSCOMP&gt;
         &lt;MSGID&gt;1760037092268&lt;/MSGID&gt;
         &lt;CORRELID&gt;414d5120574d42444556425020202020687c6bbd2db9eb11&lt;/CORRELID&gt;
         &lt;USERID&gt;CHNLUSER1&lt;/USERID&gt;
         &lt;BRANCH&gt;040&lt;/BRANCH&gt;
         &lt;SERVICE&gt;FCUBSUPService&lt;/SERVICE&gt;
         &lt;OPERATION&gt;CreateMMCollection&lt;/OPERATION&gt;
         &lt;SOURCE_USERID&gt;****5117&lt;/SOURCE_USERID&gt;
         &lt;DESTINATION&gt;CNL&lt;/DESTINATION&gt;
         &lt;MULTITRIPID&gt;6252820008812645&lt;/MULTITRIPID&gt;
         &lt;FUNCTIONID&gt;UPGMLSTL&lt;/FUNCTIONID&gt;
         &lt;ACTION&gt;NEW&lt;/ACTION&gt;
         &lt;MSGSTAT&gt;SUCCESS&lt;/MSGSTAT&gt;
         &lt;ADDL&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;CUTOFFSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;002&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SERVERSTAT&lt;/NAME&gt;
               &lt;VALUE&gt;HOST&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;SSUPERVISION&lt;/NAME&gt;
               &lt;VALUE&gt;2&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;TERMINAL&lt;/NAME&gt;
               &lt;VALUE&gt;192.10.20.123&lt;/VALUE&gt;
            &lt;/PARAM&gt;
            &lt;PARAM&gt;
               &lt;NAME&gt;XREF&lt;/NAME&gt;
               &lt;VALUE&gt;1760037092268&lt;/VALUE&gt;
            &lt;/PARAM&gt;
         &lt;/ADDL&gt;
      &lt;/FCUBS_HEADER&gt;
      &lt;FCUBS_BODY&gt;
         &lt;Coll-Services-Master&gt;
            &lt;CONTREFNO&gt;040RB00O98044013&lt;/CONTREFNO&gt;
            &lt;PRDCODE&gt;RB00&lt;/PRDCODE&gt;
            &lt;XREF&gt;1760037092268&lt;/XREF&gt;
            &lt;MAKERID&gt;CHNLUSER1&lt;/MAKERID&gt;
            &lt;MAKERSTAMP&gt;2025-10-09 14:11:32&lt;/MAKERSTAMP&gt;
            &lt;CHECKERID&gt;CHNLUSER1&lt;/CHECKERID&gt;
            &lt;CHECKERSTAMP&gt;2025-10-09 14:11:32&lt;/CHECKERSTAMP&gt;
            &lt;AUTHSTAT&gt;A&lt;/AUTHSTAT&gt;
            &lt;CONTSTAT&gt;A&lt;/CONTSTAT&gt;
            &lt;BILLCCY&gt;COP&lt;/BILLCCY&gt;
            &lt;DENOMAMT&gt;264500&lt;/DENOMAMT&gt;
            &lt;Coll-Services&gt;
               &lt;COLLSTAT&gt;P&lt;/COLLSTAT&gt;
               &lt;CONTREFNO&gt;040RB00O98044013&lt;/CONTREFNO&gt;
               &lt;AGMNTID&gt;3356&lt;/AGMNTID&gt;
               &lt;MODEOFACCESS&gt;F&lt;/MODEOFACCESS&gt;
               &lt;BILDUEDT&gt;2025-10-10&lt;/BILDUEDT&gt;
               &lt;BILLCCY&gt;COP&lt;/BILLCCY&gt;
               &lt;BILLAMT&gt;264500&lt;/BILLAMT&gt;
               &lt;BILLNO&gt;202500105&lt;/BILLNO&gt;
               &lt;LCYAMT&gt;264500&lt;/LCYAMT&gt;
               &lt;NETAMT&gt;264500&lt;/NETAMT&gt;
               &lt;READJAMT&gt;0&lt;/READJAMT&gt;
               &lt;CUSTACNO&gt;259095909&lt;/CUSTACNO&gt;
               &lt;CUSTACNCCY&gt;COP&lt;/CUSTACNCCY&gt;
               &lt;CUSTNO&gt;000094118&lt;/CUSTNO&gt;
               &lt;CUSTACNBRN&gt;733&lt;/CUSTACNBRN&gt;
               &lt;AMTPD&gt;264500&lt;/AMTPD&gt;
               &lt;CHAR_FIELD11&gt;CR 44 No 38 11&lt;/CHAR_FIELD11&gt;
               &lt;CHAR_FIELD13&gt;38901020061&lt;/CHAR_FIELD13&gt;
            &lt;/Coll-Services&gt;
            &lt;Details&gt;
               &lt;STTLMODE&gt;TLR&lt;/STTLMODE&gt;
               &lt;STTLCCY&gt;COP&lt;/STTLCCY&gt;
               &lt;STTLAMT&gt;264500&lt;/STTLAMT&gt;
               &lt;STTLBRN&gt;040&lt;/STTLBRN&gt;
            &lt;/Details&gt;
         &lt;/Coll-Services-Master&gt;
         &lt;FCUBS_WARNING_RESP&gt;
            &lt;WARNING&gt;
               &lt;WCODE&gt;ST-ACC-BRN&lt;/WCODE&gt;
               &lt;WDESC&gt;040&lt;/WDESC&gt;
            &lt;/WARNING&gt;
            &lt;WARNING&gt;
               &lt;WCODE&gt;WF-2011&lt;/WCODE&gt;
               &lt;WDESC&gt;La transacción se ha completado correctamente&lt;/WDESC&gt;
            &lt;/WARNING&gt;
         &lt;/FCUBS_WARNING_RESP&gt;
      &lt;/FCUBS_BODY&gt;
   &lt;/FCUBS_RES_ENV&gt;
&lt;/XMLNSC&gt;</pre></details></td><td>CANALES</td><td>FLEXCUBE</td><td>SrvCreateMMCollectionStandard</td><td>CreateMMCollection</td><td>JMS</td><td>N/A</td></tr><tr><td>4</td><td>20251009141133905</td><td><details><summary>Ver Traza</summary><pre>{
    &quot;MsgRsHdr&quot;: {
        &quot;Status&quot;: {
            &quot;StatusCode&quot;: &quot;100&quot;,
            &quot;Severity&quot;: &quot;Error&quot;,
            &quot;StatusDesc&quot;: &quot;No es posible procesar la transacción. Comuníquese con la Entidad.&quot;,
            &quot;AdditionalStatus&quot;: {
                &quot;ServerStatusCode&quot;: &quot;2667&quot;,
                &quot;Severity&quot;: &quot;Error&quot;,
                &quot;StatusDesc&quot;: &quot;Failed to put message :  - co.com.bancopopular.payments.services.orq.BillAgreementStandardPayment_Orq02.CmpValidateResp -  - Error detected, rethrowing -  - co.com.bancopopular.payments.services.orq.BillAgreementStandardOrq02.Main -  - 25.4 -  - PROPAGATE TO TERMINAL &apos;out&apos; FINALIZE DEFAULT DELETE NONE; -  - Caught exception and rethrowing -  - co.com.bancopopular.payments.services.orq.BillAgreementStandardPayment_Orq02.MQINP.SRV.REQ -  - Single error whilst putting to a queue -  - co.com.bancopopular.payments.services.orq.BillAgreementStandardPayment_Orq02.MQINP.SRV.REQ -  - Failed to put message -  - -1 -  - MQW102 -  - 2051 -  - WMBDEVBP -  - MQINP.BILAGREEMENTSTANDARD.CNV.REQ -  - co.com.bancopopular.payments.services.orq.BillAgreementStandardPayment_Orq02.MQINP.SRV.REQ - &quot;
            },
            &quot;EndDt&quot;: &quot;2025-10-09T14:11:33.8988&quot;
        }
    }
}</pre></details></td><td>CANALES</td><td>IBUS</td><td>SrvBillAgreementStandardPaymentFcdREST</td><td>CreateMMCollection</td><td>WS-REST</td><td>No es posible procesar la transacción. Comuníquese con la Entidad.</td></tr><tr><td colspan="9"><b>Excepción:</b> 2667: Failed to put message :  - co.com.bancopopular.payments.services.orq.BillAgreementStandardPayment_Orq02.CmpValidateResp -  - Error detected, rethrowing -  - co.com.bancopopular.payments.services.orq.BillAgreementStandardOrq02.Main -  - 25.4 -  - PROPAGATE TO TERMINAL &apos;out&apos; FINALIZE DEFAULT DELETE NONE; -  - Caught exception and rethrowing -  - co.com.bancopopular.payments.services.orq.BillAgreementStandardPayment_Orq02.MQINP.SRV.REQ -  - Single error whilst putting to a queue -  - co.com.bancopopular.payments.services.orq.BillAgreementStandardPayment_Orq02.MQINP.SRV.REQ -  - Failed to put message -  - -1 -  - MQW102 -  - 2051 -  - WMBDEVBP -  - MQINP.BILAGREEMENTSTANDARD.CNV.REQ -  - co.com.bancopopular.payments.services.orq.BillAgreementStandardPayment_Orq02.MQINP.SRV.REQ -</td></tr></table>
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
        URL de prueba: <b>POST https://10.200.157.5:7859/agreementsManagement/v1/Payments/Agreement/Notify</b>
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
        "X-RqUID": "1760037511088",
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
        "X-NextDay": "2025-10-10T14:18:31"
    },
    "Period": "2025-10-10T14:18:31",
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
        </pre>
      </details>
      </td>
      <td>
      <details>
        <summary>Mensaje de Respuesta:</summary>
        <b>Headers:</b><br/>
        <pre><b>X-Original-HTTP-Status-Code:</b> 501<br/><b>Server:</b> Apache-Coyote/1.1<br/><b>X-ApprovalId:</b> 0<br/><b>Connection:</b> close<br/><b>X-RqUID:</b> 1760037511088<br/><b>#status#:</b> HTTP/1.1 501 Not Implemented<br/><b>Content-Length:</b> 520<br/><b>Date:</b> Thu, 09 Oct 2025 19:18:39 GMT<br/><b>Content-Type:</b> application/json; charset=utf-8</pre>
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
            "EndDt": "2025-10-09T14:18:39.4326"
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