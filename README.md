Este proyecto implementa un flujo de trabajo automatizado en Microsoft Power Automate diseñado para optimizar la gestión de pedidos de Laboratorios KIN, comenzando con la detección automática de correos electrónicos desde pedidos@kin.es mediante un disparador programado que filtra por asunto y remitente para asegurar que solo se procesen solicitudes válidas. Una vez detectado un correo, el sistema utiliza expresiones lógicas avanzadas de manipulación de cadenas de texto como split() y trim() para extraer con precisión el nombre del solicitante, la dirección de entrega completa, el teléfono de contacto y los detalles específicos del kit dental solicitado directamente del cuerpo del mensaje en formato texto. Estos datos se integran de forma bidireccional en dos frentes críticos: primero, se registra cada transacción en un listado maestro de Excel Online (Business) que funciona como bitácora histórica y control de inventario, y segundo, se inyectan dinámicamente en una plantilla de Microsoft Word con controles de contenido para generar etiquetas de envío profesionales de manera instantánea. El proceso culmina con el guardado del documento generado en OneDrive/SharePoint con un nombre de archivo único basado en el cliente y la fecha, seguido del envío de una notificación automática vía Outlook 365 al personal de almacén (almacengdl03@pxgl.com, entre otros), adjuntando tanto el reporte consolidado como la etiqueta lista para impresión, y finalizando con el marcado del correo original como leído para garantizar un ciclo de operación limpio, sin duplicados y con un margen de error humano drásticamente reducido.

Especificaciones Técnicas

    Plataforma: Microsoft Power Automate (Licencia Premium).

    Conectores Utilizados:

        Office 365 Outlook: Lectura de buzón, envío de notificaciones y gestión de estados de correo.

        Excel Online (Business): Actualización de la bitácora de pedidos en tiempo real.

        Word Online (Business): Población de plantillas dinámicas para etiquetas.

        OneDrive/SharePoint: Almacenamiento de archivos temporales y finales.

Requisitos de Configuración

    [!IMPORTANT] Para que el flujo opere correctamente, se deben mantener los siguientes archivos en sus rutas originales:

    Plantilla de Etiquetas (Plantilla_Etiquetas_KIN.docx): Debe contener controles de contenido de texto sin formato con los títulos: Nombre_Solicitante, Direccion_Completa, Telefono_Cliente, Descripcion_Kit y Unidades_Kit.

    Bitácora de Excel (Listado_Pedidos_KIN.xlsx): Debe contener una tabla oficial de Excel llamada Tabla_Pedidos_KIN con los encabezados de columna correspondientes.

Beneficios Alcanzados

    Reducción de Tiempo: Eliminación del copiado/pegado manual de datos.

    Integridad de Datos: Extracción directa desde la fuente del sistema de KIN.

    Trazabilidad: Registro automático de cada pedido procesado con su ID de correo.
