# URL Base

Todos los endpoints en este documento son de carácter relativos y tendrán como base la siguiente URL:

```
https://sucursalvirtual.sermecoop.cl/PortalSermecoop/apiRest_desa/
```

# Endpoints No Autenticados

## **Login**

```
POST login.php
```

### Parámetros:

+ **`username`** - String, formato RUT (`12.345.678-9`)
+ **`password`** - String

### Respuesta: 

+ **`auth_token`** - String

### Ejemplo:

```
POST https://sucursalvirtual.sermecoop.cl/PortalSermecoop/apiRest_desa/login.php
```

```
{ "username": "13.368.359-3", "password": "leonardo" }
```

Respuesta:

```
{ "auth_token": "55cfd0de8351eef87228c6ae5258877" }
```


### Discusión:

En caso de login fallido (credenciales invalidas) el endpoint debiese retornar un codigo de estado HTTP 401.


# Endpoints Autenticados

Los endpoints autenticados deben incluir en la petición el header `Authorization` cuyo valor será el contenido del campo `auth_token` devuelto por la llamada de login. Dicho token será utilizado por el backend para validar la sesión e identificar correctamente al usuario. 

Todas las llamadas a endpoints autenticados en caso de no contener el header mencionado, o que presenten un token inválido o expirado, deberán enviar de vuelta una respuesta con el cuerpo en blanco y el código de estado HTTP 401.

## **Seguimiento de Reembolsos**

```
GET reembolsos.php
```

### Parámetros:

+ **`folio`**: String, opcional
+ **`desde`**: String (`YYYY-mm-dd`), opcional
+ **`hasta`**: String (`YYYY-mm-dd`), opcional

### Respuesta:

Un array de objetos donde cada uno representa una entrada de reembolsos existentes para el usuario actual (identificado mediante token).

+ **`folio`**: String
+ **`fecha_ingreso`**: String (`YYYY-mm-dd`)
+ **`monto`**: Number
+ **`estado`**: Int (por definir)
+ **`titulo`**: String 

### Ejemplo:

```
GET reembolsos?desde=2018-09-22&hasta=2019-03-08
```

Respuesta:

```
[
  {
    "folio": "SV-1",
    "fecha_ingreso": "2018-09-25",
    "monto": 25000,
    "estado": 1,
    "titulo": "Transferencia Los Tres Chanchitos"
  },
  {
    "folio": "SV-4",
    "fecha_ingreso": "2018-12-01",
    "monto": 25000,
    "estado": 3,
    "titulo": "Transferencia Los Tres Chanchitos"
  }
]
```

### Discusión:

La llamada requiere especificar ya sea un rango de fechas o un folio específico. En caso de que la solicitud contenga el parámetro `folio` el array deberá retornar solo un objeto correspondiente a dicho reembolso, en caso de no existir coincidencias con la consulta se retorna un array vacío.

## **Detalle de Reembolso**

```
GET consultaDetalleReembolso.php?folio=:folio
```

### Parámetros:

+ **`folio`**: String, identificador único de folio que se está solicitando

### Respuesta:

Un solo objeto que representa la solicitud de reembolso identificada por el código de folio indicado. En caso de no existir para el usuario actual se debe retornar una respuesta vacía con el código de estado HTTP 404.

+ **`folio`**: String
+ **`fecha_ingreso`**: String (`YYYY-mm-dd`)
+ **`fecha_actualizacion`**: String (`YYYY-mm-dd`)
+ **`monto`**: Number
+ **`estado`**: Int (por definir)
+ **`titulo`**: String 
+ **`beneficiario`**: String 
+ **`tipo_prestacion`**: String
+ **`observaciones`**: String, opcional
+ **`documentos`**: Array de objetos del tipo `{"nombre": "", "url": ""}`

### Ejemplo:

```
GET consultaDetalleReembolso.php?folio=SV-1
```

Respuesta:

```
{
  "folio": "SV-1",
  "fecha_ingreso": "2018-09-25",
  "fecha_actualizacion": "2018-10-02",
  "monto": 25000,
  "estado": 2,
  "titulo": "Transferencia Los Tres Chanchitos",
  "beneficiario": "Juan Perez González",
  "tipo_prestacion": "Exámenes",
  "observaciones": null,
  "documentos": [
    {
      "nombre": "Bono",
      "url": "http://host.com/ruta/hacia/bono.jpg"
    },
    {
      "nombre": "Orden Medica",
      "url": "http://host.com/ruta/hacia/orden.jpg"
    }
  ]
}
```

## **Reglas de Prestaciones**

```
GET reglasPrestaciones.php
```

### Parámetros:

Ninguno.

### Respuesta:

Un objeto con las reglas de negocio para las posibles prestaciones y restricciones a la que el usuario puede realizar solicitudes, dependiendo del plan de su empleador y otras decisiones logicas internas de la empresa.

+ **`prestaciones`**: Array de objetos con las posibles prestaciones disponibles para el usuario, tipo:
	+ **`codigo`**: Number
	+ **`nombre`**: String 
	+ **`monto_max`**: Number
	+ **`documentos`**: Array de objetos, cada uno representa un tipo de documento a adjuntar por el usuario para la prestación correspondiente:
		+ **`codigo`**: Int
		+ **`nombre`**: String
+ **`terminos_url`**: String, URL absoluta hacia el documento de términos y condiciones 
+ **`respolitica`**: Array de Strings con los párrafos individuales del texto a mostrar al usuario previo a iniciar el proceso de solicitud de reembolso

### Ejemplo:

```
GET reglasPrestaciones.php
```

Respuesta:

```
{
  "prestaciones": [
    {
      "codigo": 4,
      "nombre": "Consulta",
      "monto_max": 200000,
      "documentos": [
        {
          "codigo": 2, 
          "nombre": "Bono"
        },
        {
          "codigo": 3,
          "nombre": "Boleta"
        }
      ]
    },
    {
      "codigo": 6,
      "nombre": "Examenes",
      "monto_max": 200000,
      "documentos": [
        {
          "codigo": 2,
          "nombre": "Bono"
        },
        {
          "codigo": 3, 
          "nombre": "Boleta"
        }
      ]
    },
    {
      "codigo": 8,
      "nombre": "Optica",
      "monto_max": 200000,
      "documentos": [
        {
          "codigo": 3, 
          "nombre": "Boleta"
        },
        {
          "codigo": 4,
          "nombre": "Orden Medica"
        }
      ]
    },
    {
      "codigo": 41,
      "nombre": "Farmacia",
      "monto_max": 200000,
      "documentos": [
        {
          "codigo": 2,
          "nombre": "Bono"
        },
        {
          "codigo": 4, 
          "nombre": "Orden Medica"
        }
      ]
    }
  ],
  "terminos_url": "https://sucursalvirtual.sermecoop.cl/SucursalVirtual/Outfile/TerminosCondicionesServicioWeb_SODIMAC_2019.pdf",
  "respolitica": [
    "El reembolso web puede ser utilizado para prestaciones asociadas a exámenes, consultas, farmacia y óptica que haya recibido el beneficiario o alguno de los asociados a su Plan Complementario de Salud.", 
    "El beneficiario podrá ingresar solicitudes de reembolso por consultas médicas y exámenes con un valor máximo (valor documento) de $200.000 y en el caso de Farmacia y Óptica un valor máximo de $200.000 (valor documento).", 
    "Sólo se permite el reembolso de boletas, facturas, bonos y comprobantes de reembolso Isapres, cuya fecha de emisión sea inferior a 60 días.", 
    "No se permitirá el reembolso de boleta(s) o factura(s) que ya hayan sido reembolsadas o respecto de las cuales ya se ha presentado una solicitud de reembolso. El documento ingresado sólo será válido una vez.", 
    "Los reembolsos de Farmacia únicamente se procesarán por el valor de los medicamentos reflejados en la receta.", 
    "El beneficiario contará con su reembolso dentro de los 5 días hábiles siguientes al envío de la documentación sin necesidad de trasladarse a Sucursales.", 
    "El beneficiario podrá leer y descargar los términos y condiciones descritos aquí."
  ]
}
```

## **Solicitud de Reembolso**

```
POST nuevoReembolso.php
```

### Parámetros:

+ **`beneficiario`**: String / Number (por definir)
+ **`tipo_prestacion`**: Number (obtenido desde endpoint Reglas de Prestación)
+ **`monto`**: Number
+ **`observaciones`**: String (opcional)

### Respuesta:

Un solo objeto con el código de folio para la solicitud recién creada.

+ **`folio`**: String

### Ejemplo:

```
POST nuevoReembolso.php
```

```
{
  "beneficiario": 1234,
  "tipo_prestacion": 1,
  "monto": 25000,
  "observaciones": "Lorem Ipsum"
}
```

Respuesta:

```
{
  "folio": "SV-16"
}
```

## **Publicación de Documento de Reembolso**

```
PUT upload.php
```

### Headers:

+ **`folio`**: String
+ **`tipoDoc`**: Int

### Parámetros:

Ninguno.

### Respuesta:

+ **`url`**: URL absoluta para el documento recién creado

### Ejemplo:

```
PUT upload.php
```

```
(representación binaria del documento)
```

Respuesta:

```
{
  "url": "http://host.com/ruta/hacia/documento.jpg"
}
```

### Discusión:

Los contenidos del documento a publicar (imágen) son parte del cuerpo del request. Los parámetros que se envían via headers son obligatorios: `folio` corresponde al código de folio de la solicitud para la cual se está publicando el documento, mientras que `tipoDoc` representa el código del tipo de documento previamente obtenido a través de las reglas de prestaciones.


## **Historial de Movimientos**

```
GET /movimientos
```

### Parámetros:

+ **`q`**: String, opcional
+ **`desde`**: String (`YYYY-mm-dd`), opcional
+ **`hasta`**: String (`YYYY-mm-dd`), opcional

### Respuesta:

Un array de objetos donde cada uno representa una entrada de movimientos historicos existentes para el usuario actual (identificado mediante token).

+ **`tid`**: String
+ **`fecha_ingreso`**: String (`YYYY-mm-dd`)
+ **`monto`**: Number
+ **`titulo`**: String 

### Ejemplo:

```
GET /movmientos?q=Chile&desde=2018-09-22&hasta=2019-03-08
```

Respuesta:

```
[
  {
    "tid": "12345",
    "fecha_ingreso": "2018-09-25",
    "monto": 25000,
    "titulo": "Transferencia Banco de Chile"
  },
  {
    "tid": "67890",
    "fecha_ingreso": "2018-12-01",
    "monto": 25000,
    "titulo": "Transferencia Banco de Chile"
  }
]
```

### Discusión:

En caso de que la solicitud contenga el parámetro `q` este se utilizará como criterio de búsqueda en uno o más campos a definir. En caso de no existir coincidencias con la consulta se retorna un array vacío.

## **Detalle de Movimiento**

```
GET /movimientos/:tid
```

### Parámetros:

+ **`tid`**: String, identificador único de la transacción que se está solicitando

### Respuesta:

Un solo objeto que representa el movimiento histórico identificado por el código de transacción indicado. En caso de no existir para el usuario actual se debe retornar una respuesta vacía con el código de estado HTTP 404.

+ **`tid`**: String
+ **`fecha`**: String (`YYYY-mm-dd`)
+ **`monto`**: Number
+ **`origen`**: Object
  + **`producto`**: String
  + **`nro_cuenta`**: String 
  + **`banco`**: String
+ **`destino`**: Object
  + **`nombre_titular`**: String
  + **`rut_titular`**: String
  + **`nro_cuenta`**: String
  + **`banco`**: String

### Ejemplo:

```
GET /movimientos/12345
```

Respuesta:

```
{
  "tid": "12345",
  "fecha": "2018-09-25",
  "monto": 25000,
  "origen": {
    "producto": "Cuenta Corriente",
    "nro_cuenta": "0987654321",
    "banco": "De La Plaza"
  },
  "destino": {
    "nombre_titular": "Juan Pérez",
    "rut_titular": "12345678-9",
    "nro_cuenta": "0987654321",
    "banco": "De La Plaza"
  }
}
```

## **Obtener Perfil**

```
GET obtenerPerfil.php
```

### Parámetros:

Ninguno

### Respuesta:

Retorna una representación del usuario actual identificado mediante token.

+ **`nombre`**: String
+ **`telefono`**: String 
+ **`email`**: String
+ **`empresa`**: String 
+ **`plan`**: String 
+ **`beneficiarios`**: Array de objetos del tipo `{"nombre": "", "codigo": ""}`

### Ejemplo:

```
GET obtenerPerfil.php
```

Respuesta:

```
{
  "nombre": "Juan Pérez",
  "telefono": "987654321",
  "email": "juan.perez@hotmail.com",
  "empresa": "Los Tres Chanchitos",
  "plan": "Sermecoop",
  "beneficiarios": [
    {
      "nombre": "Juan Pérez González",
      "codigo": "PV-124"
    },
    {
      "nombre": "María Pérez González",
      "codigo": "PV-125"
    }
  ]
}
```

## **Modificar Perfil**

```
POST modificarPerfil.php
```

### Parámetros:

+ **`nombre`**: String, opcional
+ **`telefono`**: String, opcional
+ **`email`**: String, opcional

### Respuesta:

Ninguna.

### Ejemplo:

```
POST modificarPerfil.php
```

```
{
  "nombre": "Juan Pérez H.",
  "telefono": "912345678"
}
```
