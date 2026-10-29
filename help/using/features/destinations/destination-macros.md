---
description: Describe las macros que se pueden agregar a una dirección URL de destino.
seo-description: Describes the macros you can add to a destination URL.
seo-title: Destination Macros Defined
solution: Audience Manager
title: Macros de destino definidas
uuid: 982cab05-8a3f-4f96-b4d0-291709712ad1
feature: Destination Basics
exl-id: 7be4b417-046c-4fe3-a53c-e4e0ed36acb9
TQID: https://experienceleague.adobe.com/trelErhTF8Y7bVcOENjtDBiraF0nqQz1AR4Hn3mGl5k
product_v2:
  - id: df80eeb1-8d72-467e-b0df-9d51c7d3a0a1
    internal-label: Audience Manager
feature_v2:
  - id: a99472c1-6aae-4c7a-8aa0-f60636369620
    internal-label: Reporting
  - id: c814092e-2730-45e8-a12d-e084529f52cb
    internal-label: Destinations
subfeature_v2:
  - id: a49258d4-867f-4130-b875-d72c001bdf6c
    internal-label: Overlap Reports
  - id: c138d302-73f0-4186-93ea-10c4ba52f943
    internal-label: Destination basics
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 395823e4876ddac1f56af10a1b110b60ff6f88a4
workflow-type: tm+mt
source-wordcount: 652
ht-degree: 1%

---

# Macros de destino definidas {#destination-macros-defined}

Describe las macros que puede agregar a un destino [!DNL URL].

<!-- destination-macros.xml -->

Al crear un destino [!DNL URL], puede insertar las siguientes macros en la cadena [!DNL URL]. Consulte con su socio de datos/destino la ubicación correcta de la macro dentro del destino [!DNL URL].

>[!NOTE]
>
>Las macros son opcionales a menos que se indique lo contrario. La letra en *cursiva* indica un marcador de posición de variable.

<table id="table_2C532EFB9DAE41B08714753EBD7DFB05"> 
 <thead> 
  <tr> 
   <th colname="col1" class="entry"> Macro </th> 
   <th colname="col2" class="entry"> Explicación </th> 
  </tr> 
 </thead>
 <tbody> 
  <tr> 
   <td colname="col1"> <p> <code> %alias%</code> </p> </td> 
   <td colname="col2"> <p>Requerido. </p> <p>Define la ubicación del valor de segmento asignado en una dirección URL de destino. Normalmente es el <i>ID de segmento</i>, pero también podría ser el código de integración. </p> </td> 
  </tr> 
  <tr> 
   <td colname="col1"> <p> <code> %did%</code> </p> </td> 
   <td colname="col2"> <p>Inserta el identificador Audience Manager<span class="keyword"> </span> del usuario en la dirección URL de destino. </p> </td> 
  </tr> 
  <tr> 
   <td colname="col1"> <p> <code>%dpid_<i>data source id</i>%</code> </p> </td> 
   <td colname="col2"> <p>El <i>id. de origen de datos</i> corresponde al identificador de un origen de datos pasado a la macro. </p> <p>Veamos cómo funciona esto en un ejemplo sencillo. En este caso, tenemos un socio de Audience Manager<span class="keyword"> de </span> con las siguientes ID y condiciones: </p> 
    <ul id="ul_697508B437EB4090B121AFA5D519AFBE"> 
     <li id="li_32D9F72A7D1543A892DC7E1529E98A96">Id. de origen de datos: <code> 1</code> </li> 
     <li id="li_099F5B63D2244B5AADA9B26CB6152E6B">Un id. de cliente interno: <code> CustomerABC</code> </li> 
     <li id="li_0D9FE501C16444DDB388C8E934E5A8C6">ID declarada: el socio desea pasar estos valores como el ID declarado <code> 1:CustomerABC</code>. </li> 
    </ul> <p>Para hacerlo con <code>%dpid_<i>data source id</i>%</code>, el socio de Audience Manager<span class="keyword"> de </span> debería dar formato a la macro de esta manera: </p> 
    <ul class="simplelist"> 
     <li> <code> %dpid_1%</code> </li> 
    </ul> <p>La macro reemplazará a <code> 1</code> con <code> CustomerABC</code>. </p> </td> 
  </tr> 
  <tr>
    <td><p><code>${GDPR}</code></p></td>
    <td><p>Indica si las regulaciones del RGPD se aplican al visitante o no. Utilice esta macro para incluir el consentimiento en segmentos enviados a destinos URL integrados con IAB. Consulte <a href="../../overview/data-security-and-privacy/aam-iab-plugin.md">Complemento de Audience Manager para TCF de IAB</a> para obtener más información.</p></td>
  </tr>
   <tr>
    <td><code>${GDPR_CONSENT_XXXX}</code></p></td>
    <td><p>La cadena de consentimiento (incluido el ID de proveedor de IAB) recopilada cuando los visitantes proporcionan o deniegan el consentimiento en el sitio. Utilice esta macro para incluir la cadena de consentimiento en segmentos enviados a destinos URL integrados con IAB. Reemplazar <code>XXXX</code> por el ID del socio de destino. Consulte <a href="../../overview/data-security-and-privacy/aam-iab-plugin.md">Complemento de Audience Manager para TCF de IAB</a> para obtener más información. </p></td>
  </tr>
  <tr> 
   <td colname="col1"> <p><code> %http_proto%</code> </p> </td> 
   <td colname="col2"> <p>Detecta el protocolo utilizado en la página web principal y lo inserta en la dirección URL de destino. Por ejemplo:
     <br> 
     <ul id="ul_026F56EC46E94D9EB1153557C0F65325"> 
      <li id="li_B41EF140CC274CB68FE7213DD8B908C0">si la página web es <b>https</b>://aam_client.com, esta macro se reemplazará con <b>https</b>://url-destination.com </li> 
      <li id="li_BDCD6EA69B004A92BA6981952341BD77">si la página web es <b>http</b>://aam_client.com, esta macro se reemplazará por <b>http</b>://url-destination.com </li> 
     </ul> </p> </td> 
  </tr> 
  <tr> 
   <td colname="col1"> <p><code> %mcid%</code> </p> </td> 
   <td colname="col2"> <p>Inserta el identificador Experience Cloud<span class="keyword"> </span> en la dirección URL de destino. </p> </td> 
  </tr> 
  <tr> 
   <td colname="col1"> <p><code> %region%</code> </p> </td> 
   <td colname="col2"> <p>Inserta la región <span class="wintitle"> Servidor de recopilación de datos (DCS)</span> en la dirección URL de destino. Para minimizar la latencia, cuando el visitante realiza una llamada HTTP a <span class="keyword"> Audience Manager</span>, se le está redireccionando al centro de datos <span class="wintitle"> DCS</span> más cercano. Esto se logra a través de DNS, que es capaz de detectar la ubicación del visitante y dirigirlo al centro de datos adecuado. </p> </td> 
  </tr> 
  <tr> 
   <td colname="col1"> <p> <code> %rnd%</code> </p> </td> 
   <td colname="col2"> <p>Realiza una función de eliminación de caché al insertar un número aleatorio en la dirección URL de destino. Esto evita que los exploradores sirvan contenido en caché. </p> </td> 
  </tr> 
  <tr> 
   <td colname="col1"> <p> <code> %timestamp%</code> </p> </td> 
   <td colname="col2"> <p>Inserta una marca de tiempo UNIX en la dirección URL de destino para evitar que los exploradores sirvan contenido almacenado en caché. </p> </td> 
  </tr> 
 </tbody> 
</table>

## Destrucción de caché con macros de destino {#destination-cache-busting}

Las macros `%rnd%` y `%timestamp%` insertan valores únicos en una cadena [!DNL URL] para evitar el almacenamiento en caché del explorador.

## Destrucción de caché con `%rnd%` y `%timestamp%` {#dest-cache-busting}

<!-- c_dest_cache_busting.xml -->

Los navegadores almacenan en la memoria caché (guardan) el contenido solicitado con frecuencia. Cuando se carga una página, el contenido guardado se proporciona desde la caché en lugar de desde un servidor remoto. Este proceso ayuda a mantener tiempos de descarga eficientes porque los datos sirven localmente en lugar de desde otra ubicación. Sin embargo, como el almacenamiento en caché no requiere una llamada al servidor, puede distorsionar la creación de informes al reducir artificialmente el número de solicitudes únicas.

La eliminación de caché evita que los exploradores guarden y reutilicen contenido. Esta técnica utiliza código que inserta un número aleatorio o una marca de tiempo en una cadena URL, lo que hace que tenga un aspecto único para el explorador. Como resultado, cada llamada de `HTTP` se cuenta como una solicitud independiente al servidor. Forzar una nueva llamada al servidor para cada solicitud ayuda a mantener la precisión de la creación de informes y a reducir las discrepancias. [!DNL Audience Manager] proporciona dos macros para la eliminación de caché:

* `%rnd%`: inserta un número aleatorio en una dirección URL.
* `%timestamp%`: inserta la fecha/hora de Unix en una dirección URL.

## Comparando `%rnd%` y `%timestamp%` {#compare-rnd-timestamp}

Ambas macros impiden el almacenamiento en caché, pero `%rnd%` puede ser más eficaz. Por ejemplo, con `%timestamp%`, si varios usuarios ven una página simultáneamente, obtendrán el mismo valor de fecha y hora. Como resultado, [!DNL URL] no es único y las llamadas múltiples se cuentan solo una vez. Sin embargo, `%rnd%` genera un valor numérico único para cada llamada (incluso cuando los usuarios ven la misma página simultáneamente). Esto significa que la cadena [!DNL URL] contiene valores diferentes y se cuenta como única.

>[!MORELIKETHIS]
>
>* [Macros de destino definidas](../../features/destinations/destination-macros.md#destination-macros-defined)
