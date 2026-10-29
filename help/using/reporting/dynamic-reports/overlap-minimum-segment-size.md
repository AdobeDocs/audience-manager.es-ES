---
description: Describe el tamaño del segmento y los requisitos de tiempo de creación requeridos por el proceso de actualización del informe de superposición.
seo-description: Describes the segment size and creation time requirements required by the Overlap report update process.
seo-title: Overlap Reports  Update Schedule and Minimum Segment Size
solution: Audience Manager
title: Programación de actualización de informes de superposición y tamaño mínimo del segmento
uuid: 35c1cb39-e28d-4d20-88c9-5ff4fe154e9e
feature: Overlap Reports
exl-id: 89fa9d92-8676-4706-9fab-22c35763b218
TQID: https://experienceleague.adobe.com/-oG7496J-Wd8brHH2T7GWax-u9HGo7CiXmaVoiKygeQ
product_v2:
  - id: df80eeb1-8d72-467e-b0df-9d51c7d3a0a1
    internal-label: Audience Manager
feature_v2:
  - id: a99472c1-6aae-4c7a-8aa0-f60636369620
    internal-label: Reporting
subfeature_v2:
  - id: a49258d4-867f-4130-b875-d72c001bdf6c
    internal-label: Overlap Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 395823e4876ddac1f56af10a1b110b60ff6f88a4
workflow-type: tm+mt
source-wordcount: 340
ht-degree: 3%

---

# Informes de superposición: actualizar programación y tamaño mínimo del segmento{#overlap-reports-update-schedule-and-minimum-segment-size}

Describe los requisitos de tamaño de rasgos y segmentos y el tiempo de creación requeridos por el proceso de actualización del informe Superposición.

## Calendario de actualizaciones y requisitos {#update-schedule}

[!UICONTROL Overlap] informes se actualizan semanalmente los domingos. El procesamiento previo del informe comienza el sábado. Esto afecta a cómo aparecen los segmentos nuevos o existentes en un informe de superposición el lunes. Para incluir en un informe de superposición:

* Un segmento debe contener un mínimo de 70 000 usuarios en tiempo real durante los últimos 14 días.
* Un rasgo debe contener 28.000 [realizaciones de rasgos únicos](/help/using/features/traits/trait-and-segment-qualification-reference.md) durante los últimos 14 días.
* Se debe crear un segmento antes de las 00:00 del jueves UTC (2 días completos antes de que comience el proceso semanal de actualización de informes de superposición).
* Su compañía debe ser cliente de [!DNL Audience Manager] completo. Póngase en contacto con su asesor de [!DNL Audience Manager] o con el Servicio de atención al cliente para obtener más información.

## El tamaño del segmento o el tiempo de creación afectan a la creación de informes {#segment-size}

Si no ve un segmento en uno de los [!UICONTROL Overlap] informes, puede deberse a que el segmento no cumple estos requisitos mínimos.

<table id="table_BE2937C1FA314BBDBD1D026321D6E6B1"> 
 <thead> 
  <tr> 
   <th colname="col1" class="entry"> Caso de uso </th> 
   <th colname="col2" class="entry"> Descripción </th> 
  </tr> 
 </thead>
 <tbody> 
  <tr> 
   <td colname="col1"> <p> <b>Tamaño De Segmento Demasiado Pequeño</b> </p> </td> 
   <td colname="col2"> <p>Supongamos que crea un segmento antes de las 00:00 del jueves UTC, pero contiene menos de 70 000 usuarios en tiempo real totales. Este segmento no aparecerá en un informe de superposición <span class="wintitle"></span> hasta que cumpla los requisitos de umbral de usuario. Tenga en cuenta también que el segmento debe cumplir el recuento de usuarios necesario en el período de corte del jueves o antes. Si no cumple la fecha límite semanal, el segmento aparecerá en los <span class="wintitle"> informes de superposición</span> para la semana siguiente a la próxima ejecución de los datos del domingo. </p> </td> 
  </tr> 
  <tr> 
   <td colname="col1"> <p> <b>Segmento Creado Demasiado Tarde</b> </p> </td> 
   <td colname="col2"> <p>Supongamos que crea un segmento el viernes y que contiene más de 70 000 usuarios en tiempo real totales. Este segmento no aparecerá en los <span class="wintitle"> informes de superposición</span> durante la semana siguiente porque se creó menos de dos días antes del período de actualización del informe. Sin embargo, el segmento aparecerá en un informe de superposición <span class="wintitle"></span> después de la siguiente actualización semanal. </p> </td> 
  </tr> 
 </tbody> 
</table>

>[!MORELIKETHIS]
>
>* [Informe de solapamiento entre rasgos](../../reporting/dynamic-reports/trait-trait-overlap-report.md#trait-to-trait-overlap-report)
>* [Informe de solapamiento entre segmento y rasgo](../../reporting/dynamic-reports/segment-trait-overlap-report.md)
>* [Informe de solapamiento entre segmentos](../../reporting/dynamic-reports/segment-segment-overlap-report.md)
