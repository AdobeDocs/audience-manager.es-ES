---
description: 'Descubra las ventajas, tipos y usos de los destinos: cualquier sistema de terceros, como un servidor de publicidad o DSP, en que comparte datos. Utilice Destination Builder para crear y administrar destinos de servidor a servidor, direcciones URL o cookies.'
keywords: integration code, destination, información general de destino, destino, destino, destino, destino, destino, destino, destino, destino, destino, destino
landing-page-description: 'Descubra las ventajas, tipos y usos de los destinos: cualquier sistema de terceros, como un servidor de publicidad o DSP, en que comparte datos. Utilice Destination Builder para crear y administrar destinos de servidor a servidor, direcciones URL o cookies.'
short-description: 'Descubra las ventajas, tipos y usos de los destinos: cualquier sistema de terceros, como un servidor de publicidad o DSP, en que comparte datos. Utilice Destination Builder para crear y administrar destinos de servidor a servidor, direcciones URL o cookies.'
seo-title: Destinations
solution: Audience Manager
title: Destinos
uuid: 5c7dbdec-f73f-46fe-9f12-7685e8d7334f
feature: Destination Basics
exl-id: f880bb18-057a-494d-82bf-69fc9f34781f
TQID: https://experienceleague.adobe.com/uzxaWuCBUGwwh7IGur9hAaz5O99iVhVPU8CgUO23nsw
product_v2:
  - id: df80eeb1-8d72-467e-b0df-9d51c7d3a0a1
    internal-label: Audience Manager
feature_v2:
  - id: c814092e-2730-45e8-a12d-e084529f52cb
    internal-label: Destinations
subfeature_v2:
  - id: c138d302-73f0-4186-93ea-10c4ba52f943
    internal-label: Destination basics
  - id: e7029888-c8b0-46a7-849a-cf132a1559bf
    internal-label: Destination Builder
  - id: ec293675-477f-45f1-aa2a-a7766c92060c
    internal-label: Custom Destinations
source-git-commit: 395823e4876ddac1f56af10a1b110b60ff6f88a4
workflow-type: tm+mt
source-wordcount: 573
ht-degree: 19%

---

# Información general de [!UICONTROL Destinations] {#destinations}

En Audience Manager, [!UICONTROL destination] es cualquier sistema de terceros (servidor de publicidad, [!DNL DSP], red de publicidad, etc.) con el que desee compartir datos. [!UICONTROL Destination Builder] es la herramienta que usó para crear y administrar [!UICONTROL cookie], [!DNL URL] o [!UICONTROL server-to-server destinations].

## Finalidad y ventajas {#purposes}

<!-- c_destinations.xml -->

[!UICONTROL Destinations] y [!UICONTROL Destination Builder] le permiten crear [!UICONTROL destinations] y enviar información sobre usuarios segmentados a su socio de datos. Esto le ayuda a:

* **Proteger valor de los datos:** En lugar de enviar todos los datos de usuario a un [!UICONTROL destination], [!UICONTROL Destination Builder] le permite compartir información específica únicamente sobre usuarios calificados.
* **Tome medidas con sus datos:** El envío de datos a un socio de [!UICONTROL destination] les ayuda a desarrollar y segmentar audiencias calificadas de forma rápida.
* **Reducir la sobrecarga técnica:** Los usuarios empresariales pueden configurar [!UICONTROL destinations] de forma segura en la interfaz [!UICONTROL Destination Builder]. Esto ayuda a reducir el tiempo necesario para las pruebas previas a la implementación. Con [!UICONTROL Destination Builder], crea, administra y elimina [!UICONTROL destinations] a medida que cambian sus necesidades comerciales, todo sin pasar por un largo ciclo de desarrollo.

## Consideraciones técnicas {#technical-considerations}

<!-- destination-delivery-methods.xml -->

La entrega de datos depende de cómo el socio de datos desee recibir o pueda recibir la información de [!UICONTROL destination]. Las restricciones técnicas o de ingeniería pueden impedir que [!UICONTROL destination] reciba datos a través de los procesos [!DNL URL], [!UICONTROL cookie] o [!UICONTROL server-to-server]. Trabaje con su socio de terceros para determinar qué método pueden utilizar.

## Consideraciones empresariales {#business-considerations}

Las decisiones comerciales para seleccionar un método de entrega en lugar de otro dependen de las capacidades técnicas de su socio [!UICONTROL destination] y de lo que desee hacer con la información de usuario calificada. Por ejemplo, las restricciones técnicas pueden limitar las opciones si un(a) [!UICONTROL destination] no puede recibir datos mediante un método de envío determinado. Sin embargo, si no hay problemas técnicos, puede enviar información en función de cómo desee realizar acciones con esos datos. Por ejemplo:

* [!DNL URL]s y [!UICONTROL cookie-based destinations] funcionan casi sincrónicamente con las acciones del usuario en una página.
* Los métodos de [!UICONTROL Server-to-server] son buenos para generar segmentos de audiencia profundos con el tiempo.

## [!UICONTROL Destination] tipos y usos habituales {#destination-types}

Los ejemplos de la tabla siguiente pueden ayudarle a comprender cuándo se debe usar un [!UICONTROL destination] en particular y las diferencias entre cada tipo.

| Tipo [!UICONTROL Destination] | Normalmente se utiliza cuando | Ejemplo | Consideraciones |
|--- |--- |--- |--- |
| **[!UICONTROL Adobe Experience Cloud Destinations]** | Debe enviar datos a otras soluciones de Adobe Experience Cloud. | Envío de datos a Adobe Analytics. |  |
| **[!UICONTROL People-Based Destinations]** | Debe enviar segmentos de audiencia a entornos basados en personas, como Facebook. | Entrega de ofertas personalizadas a clientes existentes, en función de su historial de compras | La segmentación de audiencia se realiza mediante identificadores hash. Ver [Destinos basados en personas](people-based-destinations-overview.md). |
| **[!UICONTROL Device-Based Destinations]** (**Servidor a servidor**) | <ul><li>No se requiere la transferencia inmediata de datos.</li><li>Recopilación de datos para crear un gran grupo de audiencias de usuarios cualificados.</li></ul> | Recopilación de datos a lo largo del tiempo (horas o días) para utilizarlos en una campaña configurada para ejecutarse en una fecha posterior. | <ul><li>Transfiere datos sobre los visitantes nuevos y anteriores del sitio. </li><li>No es necesario volver a ver a los visitantes para poder pertenecer a otros segmentos.</li></ul> |
| **[!UICONTROL Custom Destinations]** (**URL** o **cookie**) | Debe transferir los datos inmediatamente para que un destino pueda realizar acciones con un usuario cualificado de inmediato. | Envío de datos desde un sitio de compra de tickets. Use un [!UICONTROL URL] o [!UICONTROL cookie destination] para calificar al usuario y volver a dirigirlo inmediatamente. | <ul><li>Solo transfiere datos sobre nuevos visitantes. </li><li>Para poder acceder al segmento, es necesario volver a ver a los visitantes.</li></ul> |
