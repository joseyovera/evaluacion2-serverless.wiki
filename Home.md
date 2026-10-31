# Evaluación Parcial N°2 – Infraestructura Serverless

**Asignatura:** INY1106 Infraestructura de Aplicaciones II
**Estudiante:** José Antonio Yovera Castro
**Proyecto:** Image Metadata API en AWS (Lambda, S3, API Gateway y DynamoDB)
**Entorno:** AWS Academy Learner Lab, región us-east-1 (Norte de Virginia)

---

## Índice

1. [Descripción del proyecto](#1-descripción-del-proyecto)
2. [Configuración del entorno](#2-configuración-del-entorno)
3. [Bucket S3](#3-bucket-s3)
4. [Tabla DynamoDB](#4-tabla-dynamodb)
5. [Función Lambda upload_image](#5-función-lambda-upload_image)
6. [Función Lambda get_image_metadata](#6-función-lambda-get_image_metadata)
7. [API Gateway](#7-api-gateway)
8. [Pruebas con el código original](#8-pruebas-con-el-código-original)
9. [Troubleshooting: imagen corrupta y corrección](#9-troubleshooting-imagen-corrupta-y-corrección)
10. [Pruebas con el código corregido](#10-pruebas-con-el-código-corregido)
11. [Monitoreo con CloudWatch: logs](#11-monitoreo-con-cloudwatch-logs)
12. [Monitoreo con CloudWatch: métricas](#12-monitoreo-con-cloudwatch-métricas)
13. [Optimización del rendimiento de Lambda](#13-optimización-del-rendimiento-de-lambda)
14. [Conclusiones](#14-conclusiones)

---

## 1. Descripción del proyecto

La **Image Metadata API** permite subir imágenes JPG a Amazon S3, guardar sus metadatos (ID, URL y tamaño) en Amazon DynamoDB y consultarlos mediante una API REST. Toda la infraestructura es serverless: no hay servidores que administrar y AWS escala automáticamente según la demanda.

Flujo de la aplicación:

```
Postman ──POST /upload──────────► API Gateway ──► Lambda upload_image ──► guarda la imagen en S3
                                                                      └──► guarda metadatos en DynamoDB

Postman ──GET /metadata/{id}────► API Gateway ──► Lambda get_image_metadata ──► lee de DynamoDB
```

Cada servicio cumple un rol:

- **API Gateway** es la "recepción": recibe las solicitudes HTTP y las envía a la Lambda que corresponde.
- **Lambda** son los "trabajadores": cada función hace una sola tarea y solo se ejecuta (y se cobra) cuando la llaman.
- **S3** es la "bodega" donde se almacenan los archivos de imagen.
- **DynamoDB** es el "cuaderno de registro" donde se anotan los datos de cada imagen.

Recursos creados:

- Bucket S3: `my-image-storage-bucket-jyovera`
- Tabla DynamoDB: `ImageMetadata` (clave primaria `image_id`, tipo String)
- Lambdas: `upload_image` y `get_image_metadata` (Python 3.14, LabRole, 30 s)
- API REST: `ImageMetadataAPI`, etapa `dev`
- URL base: `https://18r0re71mj.execute-api.us-east-1.amazonaws.com/dev`

---

## 2. Configuración del entorno

Herramientas usadas en el equipo del laboratorio:

- AWS CLI 2.39.1, para verificar los recursos desde la terminal.
- Git 2.56.0, para publicar esta Wiki.
- Python 3.14.6.
- Postman 12.34.4, para probar la API.
- Visual Studio Code, con la carpeta de trabajo `D:\evaluacion2_infraestructura`.

Pasos realizados:

1. Se inició el laboratorio con **Start Lab** en AWS Academy y se esperó el indicador verde.
2. En **AWS Details → AWS CLI → Show** se copiaron las credenciales temporales.
3. Se creó el archivo `C:\Users\<usuario>\.aws\credentials` con esas credenciales. El Bloc de notas lo guardó como `credentials.txt`, por lo que hubo que renombrarlo a `credentials` sin extensión (primer problema resuelto).
4. Se fijó la región con `aws configure set region us-east-1`.
5. Se verificó la conexión con `aws sts get-caller-identity`, que respondió con el rol `voclabs`.
6. Se abrió la Consola de AWS en español, confirmando la región **Estados Unidos (Norte de Virginia)**.

![Consola de AWS y región](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-01.png)

---

## 3. Bucket S3

Ruta en la consola: **S3 → Crear bucket**.

1. Tipo de bucket: **Uso general**.
2. Nombre del bucket: `my-image-storage-bucket-jyovera`. Comienza con la nomenclatura solicitada y agrega un sufijo, porque los nombres de bucket deben ser únicos a nivel mundial.

![Nombre del bucket](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-02.png)

3. Propiedad de objetos: **ACL deshabilitadas (recomendado)**.
4. Bloqueo de acceso público: **Bloquear todo el acceso público** (marcado).

![Bloqueo de acceso público](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-03.png)

5. Control de versiones: **Desactivar**.
6. Cifrado predeterminado: **SSE-S3** (claves administradas por Amazon S3).
7. Clic en **Crear bucket**.

![Bucket creado](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-04.png)

**Justificación de los permisos:** el bucket queda privado. Nadie puede leer ni escribir directamente desde internet; solo la Lambda `upload_image` escribe en él, usando los permisos del rol LabRole. Además, los objetos quedan cifrados en reposo con SSE-S3. Esto aplica el principio de mínimo privilegio.

Verificación desde la terminal:

```powershell
aws s3 ls
```

![Verificación del bucket](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-05.png)

---

## 4. Tabla DynamoDB

Ruta en la consola: **DynamoDB → Crear tabla**.

1. Nombre de la tabla: `ImageMetadata`.
2. Clave de partición: `image_id`, tipo **Cadena** (String).
3. Clave de ordenación: vacía.
4. Configuración de la tabla: **Configuración predeterminada**.

![Nombre y clave de la tabla](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-06.png)

5. Clic en **Crear tabla** y se esperó a que el estado cambiara a **Activo**.

![Tabla activa](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-07.png)

Verificación desde la terminal:

```powershell
aws dynamodb describe-table --table-name ImageMetadata --query "Table.[TableName,TableStatus,KeySchema]"
```

La respuesta confirma el nombre `ImageMetadata`, el estado `ACTIVE` y la clave `image_id` de tipo `HASH` (clave de partición).

![Verificación de la tabla](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-08.png)

---

## 5. Función Lambda upload_image

Ruta en la consola: **Lambda → Create Event Function**.

1. Opción **Crear desde cero**.
2. Nombre de la función: `upload_image`.
3. Versión ejecutable: **Python 3.14**.

![Nombre y runtime de upload_image](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-09.png)

4. En **Configuración adicional** se activó **Rol de ejecución personalizada** y se eligió **LabRole**, el rol proporcionado por el laboratorio.

![Rol LabRole](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-10.png)

5. Clic en **Create Event Function**.
6. En la pestaña **Código** se reemplazó el contenido de `lambda_function.py` por el código proporcionado por la docente y se hizo clic en **Deploy**.

![Código original desplegado](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-11.png)

7. **Controlador (Handler):** el código no usa la función `lambda_handler` por defecto, sino `upload_image`. Por eso, en **Configuración del tiempo de ejecución → Editar**, se cambió el controlador a `lambda_function.upload_image` (nombre del archivo + nombre de la función). Si no se hace este cambio, la Lambda falla porque no encuentra la función.

![Controlador de upload_image](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-12.png)

8. **Tiempo de espera:** en **Configuración → Configuración general → Editar** se cambió a **30 segundos**.

![Tiempo de espera](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-13.png)

9. **Variables de entorno:** en **Configuración → Variables de entorno → Editar** se agregaron:
   - `BUCKET_NAME` = `my-image-storage-bucket-jyovera`
   - `TABLE_NAME` = `ImageMetadata`

![Variables de entorno](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-14.png)

Verificación desde la terminal:

```powershell
aws lambda get-function-configuration --function-name upload_image --query "[FunctionName,Runtime,Handler,Timeout,Role,Environment]"
```

![Verificación de upload_image](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-15.png)

---

## 6. Función Lambda get_image_metadata

Se repitió el mismo proceso:

1. Nombre: `get_image_metadata`, versión ejecutable **Python 3.14**.

![Nombre y runtime de get_image_metadata](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-16.png)

2. Rol de ejecución personalizada: **LabRole**.

![Rol LabRole](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-17.png)

3. Se pegó el código proporcionado por la docente y se hizo **Deploy**.

![Código desplegado](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-18.png)

4. Controlador: `lambda_function.get_image_metadata`.

![Controlador](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-19.png)

5. Tiempo de espera: **30 segundos**.

![Tiempo de espera](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-20.png)

6. Variable de entorno: `TABLE_NAME` = `ImageMetadata`. Esta función solo lee de DynamoDB, así que no necesita el nombre del bucket.

![Variable de entorno](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-21.png)

Verificación desde la terminal:

```powershell
aws lambda get-function-configuration --function-name get_image_metadata --query "[FunctionName,Runtime,Handler,Timeout,Role,Environment]"
```

![Verificación de get_image_metadata](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-22.png)

---

## 7. API Gateway

Ruta en la consola: **API Gateway → Crear API → API de REST → Compilar**.

1. Opción **Nueva API**, nombre `ImageMetadataAPI`, tipo de punto de conexión **Regional**.

![Creación de la API](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-23.png)

### Endpoint POST /upload

2. Con la raíz **/** seleccionada: **Crear recurso**, nombre `upload`, sin proxy y sin CORS.

![Recurso upload](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-24.png)

3. Con **/upload** seleccionado: **Crear método**:
   - Tipo de método: **POST**
   - Tipo de integración: **Función de Lambda**
   - **Integración de proxy de Lambda: activada**. Con esto la Lambda recibe la solicitud completa (body, headers y parámetros de ruta), que es lo que espera el código.
   - Función: `upload_image` (us-east-1)

![Método POST con proxy](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-25.png)

![Método POST creado](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-26.png)

### Endpoint GET /metadata/{image_id}

4. Con la raíz **/** seleccionada: **Crear recurso** `metadata`.
5. Con **/metadata** seleccionado: **Crear recurso** `{image_id}`. Las llaves indican que es un **parámetro de ruta**, cuyo valor llega a la Lambda en `event['pathParameters']['image_id']`.

![Recurso image_id](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-27.png)

6. Con **/{image_id}** seleccionado: **Crear método** GET, función de Lambda, **proxy activado**, función `get_image_metadata`. Se dejó activa la opción que otorga permiso a API Gateway para invocar la Lambda.

![Método GET con proxy](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-28.png)

### Implementación

7. **Implementar API → Nueva etapa → `dev` → Implementar.** Sin este paso los cambios no quedan publicados.

![Implementación en dev](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-29.png)

URL de invocación: `https://18r0re71mj.execute-api.us-east-1.amazonaws.com/dev`

![URL de invocación](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-30.png)

---

## 8. Pruebas con el código original

Primero se probó la API con el **código original** proporcionado.

### POST /upload

En Postman: método **POST**, URL `.../dev/upload`, **Body → binary**, archivo `prueba.jpg` y **Send**.

![POST con código original](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-31.png)

La respuesta fue **200** con `message` y `url`, pero **sin el `image_id`**. Hubo que sacarlo manualmente de la URL (el texto antes de `.jpg`).

### GET /metadata/{image_id}

En Postman: método **GET**, URL `.../dev/metadata/f0c44322e7944c3f8e641fb8ebce34c5` y **Send**.

![GET con código original](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-32.png)

La respuesta fue **200** con `url`, `size` = **37045** e `image_id`. Aparentemente todo funcionaba.

---

## 9. Troubleshooting: imagen corrupta y corrección

### Detección del problema

Se comparó el tamaño real de la imagen con el tamaño guardado:

```powershell
(Get-Item prueba.jpg).Length
```

- Imagen original: **20.696 bytes**
- Tamaño registrado por la Lambda: **37.045 bytes**

![Comparación de tamaños](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-33.png)

Se descargó la imagen guardada en S3:

```powershell
aws s3 cp s3://my-image-storage-bucket-jyovera/f0c44322e7944c3f8e641fb8ebce34c5.jpg descargada_original.jpg
```

Windows no pudo abrirla: *"Parece que el formato de este archivo no es compatible"*.

![Imagen corrupta](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-34.png)

### Causa

Una imagen JPG es binaria. Sin configuración adicional, API Gateway trata el cuerpo como **texto UTF-8**. Cada byte que no es un carácter válido se reemplaza por un símbolo de reemplazo que ocupa 3 bytes, y por eso el archivo creció de 20 KB a 37 KB y quedó dañado. Es como fotocopiar una fotografía en modo texto. Además, el código original guardaba el cuerpo tal cual (`Body=image_data`) y calculaba el tamaño sobre ese texto ya dañado.

### Corrección, parte 1: API Gateway

En **API Gateway → ImageMetadataAPI → Configuración de la API → Tipos de medios binarios** se agregó `image/jpeg`. Ahora API Gateway entrega la imagen a la Lambda codificada en **base64**, sin dañarla, e indica `isBase64Encoded: true`.

![Tipo de medio binario](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-35.png)

Luego se volvió a **implementar la API** en la etapa `dev`.

![Reimplementación](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-36.png)

### Corrección, parte 2: código de upload_image

Cambios realizados al código:

1. Si `isBase64Encoded` es verdadero, se decodifica el base64 para obtener los bytes reales de la imagen.
2. Se guarda en S3 con `ContentType='image/jpeg'`.
3. El tamaño se calcula sobre los bytes reales.
4. La respuesta ahora incluye el `image_id`, para usarlo directamente en el GET.
5. Se agregó un `print` con el ID y el tamaño, para tener evidencia en CloudWatch.

```python
import os
import json
import base64
import boto3
from uuid import uuid4

BUCKET_NAME = os.getenv('BUCKET_NAME')
TABLE_NAME = os.getenv('TABLE_NAME')

s3_client = boto3.client('s3')
dynamodb_client = boto3.resource('dynamodb')
table = dynamodb_client.Table(TABLE_NAME)


def upload_image(event, context):
    try:
        body = event.get('body')
        if not body:
            raise ValueError("No image data received")

        # CORRECCION 1: decodificar base64 para obtener los bytes reales
        if event.get('isBase64Encoded'):
            image_bytes = base64.b64decode(body)
        else:
            image_bytes = body.encode('utf-8') if isinstance(body, str) else body

        image_id = uuid4().hex
        image_name = f"{image_id}.jpg"

        # CORRECCION 2: tipo de contenido image/jpeg
        s3_client.put_object(
            Bucket=BUCKET_NAME,
            Key=image_name,
            Body=image_bytes,
            ContentType='image/jpeg'
        )

        image_url = f"https://{BUCKET_NAME}.s3.amazonaws.com/{image_name}"

        # CORRECCION 3: tamaño en bytes reales
        table.put_item(Item={
            'image_id': image_id,
            'url': image_url,
            'size': len(image_bytes),
        })

        print(f"Imagen subida: {image_id} ({len(image_bytes)} bytes)")

        # CORRECCION 4: se devuelve el image_id
        return {
            'statusCode': 200,
            'headers': {'Content-Type': 'application/json'},
            'body': json.dumps({
                'message': 'Image uploaded successfully!',
                'image_id': image_id,
                'url': image_url
            })
        }

    except Exception as e:
        print(f"Error: {str(e)}")
        return {
            'statusCode': 500,
            'headers': {'Content-Type': 'application/json'},
            'body': json.dumps({'error': str(e)})
        }
```

![Código corregido desplegado](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-37.png)

---

## 10. Pruebas con el código corregido

### POST /upload

En Postman se agregó el header `Content-Type: image/jpeg`, para que API Gateway reconozca la imagen como binaria, y se envió de nuevo `prueba.jpg`.

**Error encontrado:** la primera vez la respuesta fue **403 – "Missing Authentication Token"**. En API Gateway este mensaje aparece cuando la URL **no corresponde a ningún recurso**: la pestaña usada tenía la URL incompleta, sin `/upload`. No se trataba de un problema de credenciales. Se corrigió la URL y se reenvió.

![Error 403](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-38b.png)

Resultado: **200**, y la respuesta ahora incluye el `image_id`.

![POST con código corregido](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-38.png)

### GET /metadata/{image_id}

GET a `.../dev/metadata/bfb5e61371284a4d86cff6d4d3043fc9`: el `size` es **20696**, exactamente el tamaño de la imagen original.

![GET con código corregido](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-39.png)

### Verificación final

```powershell
aws s3 cp s3://my-image-storage-bucket-jyovera/bfb5e61371284a4d86cff6d4d3043fc9.jpg descargada_corregida.jpg
```

La imagen descargada pesa lo mismo que el original y se abre correctamente.

![Imagen correcta](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-40.png)

---

## 11. Monitoreo con CloudWatch: logs

Ruta: **Lambda → función → Monitorear → Ver registros de CloudWatch**. Las horas de CloudWatch están en UTC, 3 horas más que en Chile.

### Logs de upload_image

Hay **2 flujos de registro**, uno por cada contenedor. El segundo se creó porque al hacer **Deploy** del código corregido Lambda descartó el contenedor anterior.

![Flujos de upload_image](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-41.png)

Ejecución con el código corregido:

- `INIT_START`: **arranque en frío** (cold start), porque Lambda tuvo que encender un contenedor nuevo.
- `Imagen subida: bfb5e613... (20696 bytes)`: el `print` agregado, que confirma que la imagen llegó completa.
- `REPORT`: Duration **544,57 ms**, Billed Duration **1111 ms**, Init Duration **565,83 ms**, Memory Size **128 MB**, Max Memory Used **99 MB** (77% de la memoria).

![Logs de upload_image](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-42.png)

Ejecución con el código original: solo aparecen `START`, `END` y `REPORT`, **sin ningún error**. Esto es una **falla silenciosa**: la Lambda terminó "bien", pero guardó una imagen corrupta. Por eso el código corregido agrega un log con el tamaño real, que permite detectar este tipo de problema.

![Falla silenciosa](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-43.png)

### Logs de get_image_metadata

También hay 2 flujos, pero aquí no hubo un nuevo Deploy: tras unos 15 minutos sin uso, AWS **apagó el contenedor por inactividad**, y la siguiente llamada tuvo que encender uno nuevo.

![Flujos de get_image_metadata](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-44.png)

- `Received image_id: bfb5e613...`: el parámetro de ruta llegó correctamente desde API Gateway.
- `REPORT`: Duration **534,98 ms**, Init Duration **480,10 ms**, Max Memory Used **93 MB de 128 MB** (73%).

![Logs de get_image_metadata](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-45.png)

---

## 12. Monitoreo con CloudWatch: métricas

Ruta: **Lambda → función → Monitorear**, rango de **1h**.

### get_image_metadata

Para generar tráfico se enviaron varias solicitudes GET seguidas desde Postman.

- **Invocaciones:** 26 en total.
- **Duración:** mínimo **5,75 ms** y máximo **535 ms**. Es la diferencia entre el arranque en frío y el arranque en caliente: con el contenedor ya encendido, la función responde unas **90 veces más rápido**.
- **Errores:** 0, con una tasa de éxito del **100%**.
- **Limitaciones (throttles):** 0. Ninguna solicitud fue rechazada.
- **Ejecuciones simultáneas:** máximo 1. Un solo contenedor alcanzó para todas las solicitudes, porque cada una dura muy poco.

![Métricas de get_image_metadata](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-46.png)

### upload_image

- **Invocaciones:** 2 (código original y código corregido).
- **Duración:** 545 y 563 ms, las dos con arranque en frío.
- **Errores:** 0, con una tasa de éxito del **100%**.

![Métricas de upload_image](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-47.png)

**Observación importante:** la invocación con el código original cuenta como **éxito**, aunque guardó una imagen corrupta. Las métricas solo detectan errores técnicos (excepciones o timeouts), no errores de lógica. Por eso el monitoreo debe combinar **métricas, logs y validación de los datos**.

---

## 13. Optimización del rendimiento de Lambda

### Prueba práctica: aumento de memoria

En Lambda, **la memoria también determina la CPU**: más memoria significa más capacidad de procesamiento. Se aumentó la memoria de `get_image_metadata` de **128 MB a 512 MB** en **Configuración → Configuración general → Editar → Memoria**.

![Memoria a 512 MB](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-48.png)

Luego se envió un GET (arranque en frío, porque el cambio de configuración crea un contenedor nuevo) y se revisó el log:

```powershell
aws logs tail /aws/lambda/get_image_metadata --since 5m | Select-String REPORT
```

![Rendimiento con 512 MB](https://github.com/joseyovera/evaluacion2-serverless/wiki/img/captura-49.png)

Comparación de los arranques en frío:

- Con **128 MB**: Duration **534,98 ms**, Billed **1016 ms**, Init **480,10 ms**.
- Con **512 MB**: Duration **115,74 ms**, Billed **623 ms**, Init **506,79 ms**.

**Análisis:** la ejecución del código fue **unas 4,6 veces más rápida**. El tiempo de inicio (Init) casi no cambió, porque depende sobre todo de encender el entorno de Python. El costo se calcula como memoria × tiempo, así que esta ejecución costó unas 2,4 veces más (512 MB × 623 ms frente a 128 MB × 1016 ms). Más memoria mejora la experiencia del usuario, pero hay que equilibrarla con el costo.

### Estrategias para manejar aumentos de demanda

1. **Ajustar la memoria según los datos.** Ambas funciones usaron entre el 73% y el 77% de los 128 MB, cerca del límite. Un valor intermedio, como 256 MB, ofrece mayor velocidad y margen ante imágenes más grandes sin un costo excesivo. La herramienta AWS Lambda Power Tuning permite encontrar el punto óptimo automáticamente.
2. **Reducir los arranques en frío.** Con **Provisioned Concurrency** se mantienen contenedores encendidos y listos, lo que elimina los ~500 ms de arranque en las funciones críticas. Tiene un costo fijo, así que conviene usarlo solo en horarios de alta demanda.
3. **Controlar la concurrencia.** Lambda escala automáticamente creando más contenedores en paralelo. La **concurrencia reservada** garantiza capacidad para una función y a la vez limita su máximo, protegiendo a DynamoDB y a otros servicios de picos inesperados.
4. **Ajustar el timeout.** Los 30 s actuales son más que suficientes (las ejecuciones duran menos de 1 s). Un timeout ajustado evita pagar por ejecuciones bloqueadas.
5. **Configurar alarmas en CloudWatch.** Alarmas sobre **Errors**, **Throttles** y **Duration** permiten reaccionar antes de que los usuarios noten un problema.
6. **Optimizar el código.** Los clientes de boto3 ya se crean fuera de la función, lo que permite reutilizarlos en los arranques en caliente. Para imágenes grandes, conviene subirlas directamente a S3 con **URLs prefirmadas**, sin pasar por Lambda ni por el límite de 10 MB de API Gateway.
7. **Ajustar la capacidad de DynamoDB.** El modo bajo demanda (on-demand) escala automáticamente con el tráfico sin necesidad de planificar la capacidad.

---

## 14. Conclusiones

- Se implementó una arquitectura completamente serverless con S3, DynamoDB, Lambda y API Gateway, que funciona de punta a punta.
- La configuración del **controlador** y de la **integración proxy** es clave para que API Gateway y Lambda se comuniquen correctamente.
- Se detectó y corrigió una **falla silenciosa**: las imágenes binarias se corrompían porque API Gateway no tenía configurados los tipos de medios binarios y el código no decodificaba el base64. Las métricas marcaban 100% de éxito, y el problema solo se detectó revisando los datos y los logs.
- El análisis en CloudWatch mostró el impacto del **arranque en frío** (~500 ms) frente al **arranque en caliente** (~6 ms).
- Aumentar la memoria redujo el tiempo de ejecución unas 4,6 veces, a cambio de un costo mayor, lo que demuestra que el rendimiento debe ajustarse midiendo y no a ciegas.
