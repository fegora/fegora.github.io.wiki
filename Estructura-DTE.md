## Dte (Documento Tributario Electrónico)

A continuación se hace una descripción de los campos a enviar del DTE

### `tipo`
|||
|-----:|-----|
|**Descripción**|Tipo de documento a crear. |
|**Valores&nbsp;posibles**|`factura`, `facturaEspecial`, `notaCredito`, `notaDebito`, `notaAbono`, `recibo`, `reciboDonacion`|
|**Obligatorio**|NO|
|**Valor&nbsp;por&nbsp;defecto**|`"factura"`|
|**Ejemplo**|`"tipo" : "facturaEspecial"`|

### `moneda`
|||
|-----:|-----|
|**Descripción**|Moneda del documento. |
|**Valores&nbsp;posibles**|código existente en el listado oficial [ISO 4217](https://en.wikipedia.org/wiki/ISO_4217#Active_codes). La moneda también debe ser soportada por el API en cuanto al mantenimiento de su tipo de cambio. Actualmente soportamos sólamente `GTQ` (Quetzales) y `USD` (dólares).|
|**Obligatorio**|NO|
|**Valor&nbsp;por&nbsp;defecto**|`"GTQ"`|
|**Ejemplo**|`"moneda" : "USD"`|

### `fechaEmision`
|||
|-----:|-----|
|**Descripción**|Fecha de emisión del documento. |
|**Valores&nbsp;posibles**|Fecha válida en el formato `yyyy-MM-dd` o `yyyy-MM-ddTHH:mm` o `yyyy-MM-ddTHH:mm:ss`|
|**Obligatorio**|NO|
|**Valor por&nbsp;defecto**|La fecha actual en la que se reciba la petición|
|**Ejemplo**|`"fecha" : "2019-03-06"` <br/>`"fecha" : "2019-03-06T08:22"` <br/>`"fecha" : "2019-03-06T08:22:26"`|

### `esExentoIva`
|||
|-----:|-----|
|**Descripción**|Indica si el documento está o no exento de IVA. Esta configuración la toma de la información de la cuenta. Pero si se indica en la llamada, el valor indicado es el que se toma. Si el valor de este campo es `true`, también debe incluir el campo [`motivoExcencionIva`](#motivoExencionIva) |
|**Valores&nbsp;posibles**|`true` / `false`|
|**Obligatorio**|NO|
|**Valor por&nbsp;defecto**|El valor configurado en la cuenta.|
|**Ejemplo**|`"exentoIva" : true`|

### `motivoExencionIva`
|||
|-----:|-----|
|**Descripción**|Indica si el documento es exento del impuesto IVA. Si el valor del campo [`esExentoIva`](#esExentoIva) es `true`, debe incluir el `motivoExcencionIva` obligatoriamente |
|**Valores&nbsp;posibles**|Uno de los códigos de exención de la tabla [Motivos de excención de IVA](#motivos-de-excención-de-iva)|
|**Obligatorio**|NO|
|**Valor por&nbsp;defecto**|Si la cuenta tiene la configuración `exentoIva`, este campo toma ese valor.|
|**Ejemplo**|`"motivoExencionIva" : "LEY_IVA_ART7_NUM5"`|

### `idDteOriginal`
|||
|-----:|-----|
|**Descripción**|Identificador del documento original (emitido anteriormente) al que hace referencia este documento. Este campo es **requerido** sólamente cuando el campo `tipo` es: `notaCredito` o `notaDebito`. |
|**Valores&nbsp;posibles**|El valor del campo `id` del elemento original.|
|**Obligatorio**|**SI** (cuando `tipo` es: `notaCredito` o `notaDebito`)|
|**Valor&nbsp;por&nbsp;defecto**||
|**Ejemplo**|`"idDteOriginal" : "A3F92542-FB03-47C4-BFC4-FC1BF27E93BD"`|

### `items[]`
|||
|-----:|-----|
|**Descripción**|Listado de items (detalle de productos) del documento. **Debe haber por lo menos un item** en el documento. Más adelante se describe la estructura de un [Item](#Item). |
|**Valores&nbsp;posibles**|Un array de objetos tipo `item`|
|**Obligatorio**|**SI**|
|**Valor&nbsp;por&nbsp;defecto**||
|**Ejemplo**|`"items" : [ {...}]`|

### `receptor`
|||
|-----:|-----|
|**Descripción**|Nodo que contiene la información del receptor del documento. |
|**Obligatorio**|**SI**|
|**Ejemplo**|`"receptor" : {...}`|

#### `receptor.id`
|||
|-----:|-----|
|**Descripción**|Identificador del cliente. En general acá debe incluir el **NIT** del receptor. En caso de ser un extranjero, se considera válido el número de pasaporte. En último caso, se aceptará el valor `"CF"`. |
|**Obligatorio**|**SI**|
|**Ejemplo**|`"id" : "2525124K"`|

#### `receptor.nombre`
|||
|-----:|-----|
|**Descripción**|Nombre del receptor. |
|**Obligatorio**|**SI**|
|**Ejemplo**|`"nombre" : "Distribuidora DeTodo, Sociedad Anonima"`|

#### `receptor.direccionCorreoElectronico`
|||
|-----:|-----|
|**Descripción**|Dirección de correo electrónico del Receptor. |
|**Obligatorio**|NO|
|**Ejemplo**|`"direccionCorreoElectronico" : "info@distribuidoradetodo.com"`|

#### `receptor.direccion`
|||
|-----:|-----|
|**Descripción**|Objeto que contiene la dirección del receptor. Para ver el esquema vaya a [direccion](#direccion) |
|**Obligatorio**|NO|
|**Ejemplo**|`"direccion" : "{...}"`|

### `abonosPactados[]`
|||
|-----:|-----|
|**Descripción**|Listado de abonos pactados para una factura cambiaria. |
|**Valores&nbsp;posibles**|Un array de objetos tipo [`abonoPactado`](#abonoPactado)|
|**Obligatorio**|NO|
|**Valor&nbsp;por&nbsp;defecto**||
|**Ejemplo**|`"abonosPactados" : [ {...}]`|

### `datosAdicionales[]`
|||
|-----:|-----|
|**Descripción**|Array de objetos de tipo [datoAdicional](#dato-adicional) que desee incluir en el DTE. Más adelante se describe la estructura de un dato adicional.|
|**Obligatorio**|NO|
|**Valor&nbsp;por&nbsp;defecto**||
|**Ejemplo**|`"datosAdicionales" : [{...}]`|



## Item
A continuación se describe la estructura de un *item*. Los items son los objetos que se encuentran en el nodo [`items`](#items) del DTE.

### `tipo`
|||
|-----:|-----|
|**Descripción**|Tipo del item. |
|**Valores&nbsp;posibles**|`"bien"`, `"servicio"`|
|**Obligatorio**|NO|
|**Valor&nbsp;por&nbsp;defecto**|Valor configurado en la cuenta. Si no hay valor configurado, el valor por defecto será `bien`|
|**Ejemplo**|`"tipo" : "servicio"`|

### `descripcion`
|||
|-----:|-----|
|**Descripción**|Descripción del producto o servicio. |
|**Valores&nbsp;posibles**|Una cadena de caracteres con un máximo de longitud de 10000|
|**Obligatorio**|**SI**|
|**Valor&nbsp;por&nbsp;defecto**||
|**Ejemplo**|`"descripcion" : "Reparación y mantenimiento de motor"`|

### `cantidad`
|||
|-----:|-----|
|**Descripción**|Cantidad de productos o servicios prestados. |
|**Valores&nbsp;posibles**|Número de hasta 6 decimales|
|**Obligatorio**|NO|
|**Valor&nbsp;por&nbsp;defecto**|1|
|**Ejemplo**|`"cantidad" : "1000.123456"`|

### `unidadMedida`
|||
|-----:|-----|
|**Descripción**|Unidad de medida que aplica a la `cantidad` del bien o servicio. |
|**Valores&nbsp;posibles**|Se recomienda utilizar una de las siguientes: `"UNI"`(unidad), `"MTS"`(metros), `"MT2"`(metros cuadrados), `"MT3"`(metros cúbicos), `"KGS"`(kilogramos), `"LTS"`(litros), `"PAR"`(pares), `"CBZ"`(cabezas), `"PZA"`(piezas), `"KWT"`(kilovatios), `"JGO"`(juego), `"BAR"`(barriles). *Si desea incluir una unidad personalizada lo puede hacer, pero ésta debe tener una longitud máxima de **3** caracteres*|
|**Obligatorio**|NO|
|**Valor&nbsp;por&nbsp;defecto**|Valor configurado en la cuenta. Si no hay valor configurado, el valor por defecto será `bien`|
|**Ejemplo**|`"unidadMedida" : "UNI"`|

### `precioUnitario`
|||
|-----:|-----|
|**Descripción**|Precio del bien o servicio. Este valor **debe incluir IVA** (*salvo excepciones explicadas más adelante*). Si incluye el campo `descuento`, el `precioUnitario` **no** debe incluir la aplicación del descuento. Estos cálculos se realizan automáticamente por el API.|
|**Obligatorio**|**SI**|
|**Valor&nbsp;por&nbsp;defecto**||
|**Ejemplo**|`"precioUnitario" : "500.4562"`|

### `descuento`
|||
|-----:|-----|
|**Descripción**|Descuento **discreto** (fijo, monto en moneda, no en porcentaje) a aplicar al bien o servicio. *Si desea incluir un porcentaje en el descuento, debe calcularlo en su sistema y pasar en este campo el resultado discreto.*|
|**Obligatorio**|NO|
|**Valor&nbsp;por&nbsp;defecto**|0|
|**Ejemplo**|`"descuento" : "20.1"`|

### `datosAdicionales[]`
|||
|-----:|-----|
|**Descripción**|Array de objetos de tipo [datoAdicional](#dato-adicional) que desee incluir en un item. Más adelante se describe la estructura de un dato adicional.|
|**Obligatorio**|NO|
|**Valor&nbsp;por&nbsp;defecto**||
|**Ejemplo**|`"datosAdicionales" : [{...}]`|



## Dato Adicional
A continuación se describe la estructura de un *datoAdicional*. Los datosAdicionales son los objetos que se encuentran en el nodo `datosAdiciones` del [DTE](#datosAdicionales) o bien de un [ITEM](#datosAdicionales-1) en particular.


### `nombre`
|||
|-----:|-----|
|**Descripción**|Nombre del dato adicional. Este nombre es utilizado por usted o por Fegora para identificar o encontrar el valor.|
|**Valores&nbsp;posibles**|Cadena de caracteres de longitud máxima 500|
|**Obligatorio**|**SI**|
|**Valor&nbsp;por&nbsp;defecto**||
|**Ejemplo**|`"nombre" : "Info Pago"` <br/>`"nombre" : "IdProductoSAP"`|

### `valor`
|||
|-----:|-----|
|**Descripción**|Valor del dato adicional que desea almacenar para el DTE o ITEM.|
|**Valores&nbsp;posibles**|Cadena de caracteres de longitud máxima 10,000|
|**Obligatorio**|**SI**|
|**Valor&nbsp;por&nbsp;defecto**||
|**Ejemplo**|`"valor" : "GTR24-123-4"` <br/>`"valor" : "Realiza su pago en Bancos ... #cuenta.... etc..."`|

### `etiqueta`
|||
|-----:|-----|
|**Descripción**|Etiqueta que desee que se muestre eventualmente en una representación gráfica (pdf, impresión).|
|**Valores&nbsp;posibles**|Cadena de caracteres de longitud máxima 500|
|**Obligatorio**|NO|
|**Valor&nbsp;por&nbsp;defecto**||
|**Ejemplo**|`"etiqueta" : "Código de Producto SAP"` <br/>`"etiqueta" : "Información de Pago"`|

### `visible`
|||
|-----:|-----|
|**Descripción**|Indica si este dato adicional debe ser visible en una representación gráfica (pdf, impresión).|
|**Valores&nbsp;posibles**|`true`, `false`|
|**Obligatorio**|NO|
|**Valor&nbsp;por&nbsp;defecto**|`false`|
|**Ejemplo**|`"visible" : true`|


## `direccion`
A continuación se detallan los campos de un objeto dirección

### `pais`
|||
|-----:|-----|
|**Descripción**|Código del país de la dirección del receptor. |
|**Valores&nbsp;posibles**|El código de país, según [ISO 3266](https://www.iban.com/country-codes) de 2 caracteres. |
|**Obligatorio**|NO|
|**Valor&nbsp;por&nbsp;defecto**|`"GT"`|
|**Ejemplo**|`"pais" : "HN"`|

### `codigoPostal`
|||
|-----:|-----|
|**Descripción**|Código postal de la dirección del receptor. |
|**Valores&nbsp;posibles**|Un array de objetos tipo `item`|
|**Obligatorio**|**SI**|
|**Valor&nbsp;por&nbsp;defecto**||
|**Ejemplo**|`"codigoPostal" : "01001"`|

### `departamento`
|||
|-----:|-----|
|**Descripción**|Departamento de la dirección del receptor. |
|**Valores&nbsp;posibles**|Un nombre de departamento válido del país del receptor.|
|**Obligatorio**|NO|
|**Valor&nbsp;por&nbsp;defecto**|Guatemala|
|**Ejemplo**|`"departamento" : "Izabal"`|

### `municipio`
|||
|-----:|-----|
|**Descripción**|Municipio de la dirección del receptor. |
|**Valores&nbsp;posibles**|Un nombre de municipio válido del departamento del país del receptor.|
|**Obligatorio**|NO|
|**Valor&nbsp;por&nbsp;defecto**|Guatemala|
|**Ejemplo**|`"municipio" : "Mixco"`|

### `direccion`
|||
|-----|-----|
|**Descripción**|Dirección específica del receptor. |
|**Valores&nbsp;posibles**|La dirección válida del receptor.|
|**Obligatorio**|NO|
|**Valor&nbsp;por&nbsp;defecto**|Ciudad|
|**Ejemplo**|`"direccion" : "8a Calle 8-54 Zona 21"`|



## abonoPactado
A continuación se muestran las propiedades disponibles para el objeto `abonoPactado`. Este objeto se utiliza en la propiedad [abonosPactados](#abonosPactados) del DTE. 

### `numero`
|||
|-----|-----|
|**Descripción**|Número del cobro pactado |
|**Valores&nbsp;posibles**|Números enteres consecutivos|
|**Obligatorio**|NO|
|**Valor&nbsp;por&nbsp;defecto**|Fegora calcula la numeración, basado en las fechas de los abonos|
|**Ejemplo**|`"numero" : 1`|

### `fecha`
|||
|-----|-----|
|**Descripción**|Fecha pactada para el abono. |
|**Valores&nbsp;posibles**|Fecha futura, en formto `yyyy-MM-dd`|
|**Obligatorio**|**SI**|
|**Valor&nbsp;por&nbsp;defecto**||
|**Ejemplo**|`"fecha" : "2019-06-25"`|

### `monto`
|||
|-----|-----|
|**Descripción**|monto del abono. |
|**Valores&nbsp;posibles**|Valor decimal, mayor a cero y no mayor del total del documento|
|**Obligatorio**|**SI**|
|**Valor&nbsp;por&nbsp;defecto**||
|**Ejemplo**|`"monto" : 500`|


# Catálogos y referencias adicionales

## Motivos de Excención de IVA
La siguiente tabla muestra los posibles valores a indicar para la exención de IVA:

|Código|Texto|
|-----|-----|
|`LEY_IVA_ART7_NUM2`|Exenta del IVA (art. 7 núm. 2 Ley del IVA)|
|`LEY_IVA_ART7_NUM4`|Exenta del IVA (art. 7 núm. 4 Ley del IVA)|
|`LEY_IVA_ART7_NUM5`|Exenta del IVA (art. 7 núm. 5 Ley del IVA)|
|`LEY_IVA_ART7_NUM9`|Exenta del IVA (art. 7 núm. 9 Ley del IVA)|
|`LEY_IVA_ART7_NUM10`|Exenta del IVA (art. 7 núm. 10 Ley del IVA)|
|`LEY_IVA_ART7_NUM13`|Exenta del IVA (art. 7 núm. 13 Ley del IVA)|
|`LEY_IVA_ART7_NUM14`|Exenta del IVA (art. 7 núm. 14 Ley del IVA)|
|`LEY_IVA_ART7_NUM15`|Exenta del IVA (art. 7 núm. 15 Ley del IVA)|
|`LEY_IVA_ART8_NUM1`|Exenta del IVA (art. 8 núm. 1 Ley del IVA)|
|`LEY_IVA_ART55`|Esta factura no incluye IVA (art. 55 Ley del IVA)|
|`DEC_29_89`|No afecta al IVA (Decreto 29-89 Ley de Maquila)|
|`DEC_65_89`|No afecta al IVA (Decreto 65-89 Ley de Zonas Francas)|
|`LEY_IVA_ART7_NUM12`|Exenta del IVA (art. 7 num. 12, Ley del IVA)|
|`LEY_IVA_ART7_NUM6`|Exenta del IVA (art. 7 num. 6 Ley del IVA)|
|`LEY_IVA_ART7_NUM11`|Exenta del IVA (art. 7 num. 11 Ley del IVA)|
|`LEY_IVA_ART8_NUM2`|Exenta del IVA (art. 8 num. 2 Ley del IVA)|
|`LEY_ZOLIC_ART32_C`|Exenta del IVA (art. 32 literal c Ley Orgánica Zolic)|
|`CONTRIBUYENTE_EXENTO`|(Contribuyentes con resoluciones específicas de exención al IVA)|
|`LEY_IVA_ART3_NUM7`|Exenta del IVA (art. 3 num. 7 Ley del IVA)|
|`LEY_FORT_EMPRE_ART35`|Aportes (art. 35 Ley de Fortalecimiento al Emprendimiento)|
|`OTROS_CARGOS_NO_SUJETOS_IVA`|Cargos e impuestos no sujetos a IVA (Aerolíneas)|
|`FACT_ORIGEN_NO_INC_IVA`|Factura origen no incluye IVA|
|`LEY_IVA_ART7_NUM3`|Exenta del IVA (art. 7, numeral 3, literal c, Ley del IVA)|
|`SERVICIOS_NO_AFECTOS`|No afecto al IVA (Fuera del hecho generador art. 3, 7 y 8, Ley del IVA)|
|`VENTAS_ZOLIC`|Exenta del IVA (art. 31 Dec. 22-73 Ley Orgánica Zolic)|
|`BOLETOS_AEREOS_DECRETO_312022`|Exenta del IVA (art. 4 Dec. 31-2022 Ley de Fom. del Trab. Temp. en el Extranjero)|
|`PRIMERA_VENTA_VEHICULO_ELECTRICO`|Exenta del IVA (art. 7 literal 'a' Dec. 40-2022 Ley Inc. Mov. Eléctrica)|
|`PRIMERA_VENTA_VEHICULO_HIBRIDO`|Exenta del IVA (art. 7 literal 'c' Dec. 40-2022 Ley Inc. Mov. Eléctrica)|
|`PRIMERA_VENTA_TELEFERICO_O_SIMILAR`|Exenta del IVA (art. 7 literal 'd' Dec. 40-2022 Ley Inc. Mov. Eléctrica)|
|`SERVICIO_TRANSPORTE_ELECTRICO_O_HIBRIDO`|Exenta del IVA (art. 7 literal 'g' Dec. 40-2022 Ley Inc. Mov. Eléctrica)|
|`PRIMERA_VENTA_COMPONENTES_VEHICULO_ELECTRICO_O_HIBRIDO`|Exenta del IVA (art. 7 literal 'h' o 'i' Dec. 402022 Ley Inc. Mov. Eléctrica)|
|`CONTRATOS_LEASING_ARRENDAMIENTO_VEHICULO_ELECTRICO_O_HIBRIDO`|Exenta del IVA (art. 8 Dec. 40-2022 Ley Inc. Mov. Eléctrica|

## Tipos de petróleo
La siguienta tabla se utiliza para indicar el `TIPO_BIEN_PETROLEO`. Cuando un item tiene este datos adicional, se considera que debe aplicarse las reglas de impuestos de petróleo (IDP)

|TIPO_BIEN_PETROLEO|Codigo Unidad Gravable|Nombre Unidad Gravable|Nombre Corto|Tasa|
|-----|-----|-----|-----|-----|
|`GASOLINA_SUPERIOR`|1|Gasolina superior|Gasolina superior Q4.70|4.7|
|`GASOLINA_REGULAR`|2|Gasolina regular|Gasolina regular Q4.60|4.6|
|`GASOLINA_AVIACION`|3|Gasolina de aviación|Gasolina de aviación|4.7|
|`DIESEL`|4|Diésel|Diésel Q1.30|1.30|
|`GAS_OIL`|5|Gas Oil|Gas Oil Q1.30|1.30|
|`KEROSINA`|6|Kerosina (DPK), (Avjet, turbo fuel)|Kerosina avjet turbo fuel Q0.50|0.50|
|`NAFTA`|7|Nafta|Nafta Q0.50|0.50|
|`FUEL_OIL`|8|Fuel Oil (Bunker C)|Fuel Oil (Bunker C) Q0.00|0.00|
|`GAS_LICUADO_GRANEL`|9|Gas licuado de petróleo a granel|Gas licuado granel Q0.50|0.50|
|`GAS_LICUADO_CARBURACION`|10|Gas licuado petróleo carburación|Gas licuado carburación Q0.50|0.50|
|`PETROLEO_CRUDO`|11|Petróleo crudo usado como combustible|Petróleo crudo combustible Q0.00|0.00|
|`OTROS`|12|Otros combustibles derivados del petróleo|Otros combustibles Q0.00|0.00|
|`ASFALTOS`|13|Asfaltos|Asfaltos Q0.00|0.00|
