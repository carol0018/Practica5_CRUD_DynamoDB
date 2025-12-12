# Práctica 5: Operaciones CRUD en DynamoDB

En esta práctica implementaremos el siguiente backend en Amazon DynamoDB:

Necesitamos un sistema capaz de ingerir millones de lecturas de sensores y permitir consultas rápidas para analizar el estado de diferentes zonas de la ciudad a lo largo del tiempo. Esto es posible gracias a los sensores ambientales que permiten monitorear la calidad del aire, el ruido y la temperatura en tiempo real.

## 1. Diseño y Creación de la Tabla

![alt text](<imagenes/Captura de pantalla 2025-11-20 180135.png>)

```
aws dynamodb create-table --table-name SensoresEcoCity --attribute-definitions AttributeName=sensor_id,AttributeType=S AttributeName=timestamp,AttributeType=S --key-schema AttributeName=sensor_id,KeyType=HASH AttributeName=timestamp,KeyType=RANGE --billing-mode PAY_PER_REQUEST
```

## 2. Ingesta de Datos (Create)

```
~ $ aws dynamodb put-item --table-name SensoresEcoCity --item '{"sensor_id":{"S": "SENSOR-ZONA-Norte-01"}, "timestamp": {"S": "2024-11-20T10:00:00Z"}, "tipo_medicion": {"S": "CO2"}, "valor": {"N": "10"}, "estado": {"S": "OK"}}'
```

```
~ $ aws dynamodb put-item --table-name SensoresEcoCity --item '{
  "sensor_id": {"S": "SENSOR-ZONA-Norte-02"},
  "timestamp": {"S": "2024-11-20T10:05:00Z"},
  "tipo_medicion": {"S": "Temperatura"},
  "valor": {"N": "22"},
  "estado": {"S": "OK"}
}'
```
```
~ $ aws dynamodb put-item --table-name SensoresEcoCity --item '{
   "sensor_id": {"S": "SENSOR-ZONA-Norte-03"},
   "timestamp": {"S": "2024-11-20T10:10:00Z"},
   "tipo_medicion": {"S": "Ruido"},
   "valor": {"N": "65"},
   "estado": {"S": "OK"}
 }'
```
```
~ $ aws dynamodb put-item --table-name SensoresEcoCity --item '{
   "sensor_id": {"S": "SENSOR-ZONA-Norte-04"},
   "timestamp": {"S": "2024-11-20T10:15:00Z"},
   "tipo_medicion": {"S": "CO2"},
   "valor": {"N": "15"},
   "estado": {"S": "Alerta"}
 }'
```
```
~ $ aws dynamodb put-item --table-name SensoresEcoCity --item '{
   "sensor_id": {"S": "SENSOR-ZONA-Norte-05"},
   "timestamp": {"S": "2024-11-20T10:20:00Z"},
   "tipo_medicion": {"S": "Ruido"},
   "valor": {"N": "55"},
   "estado": {"S": "Mantenimiento"}
 }'
```
```
aws dynamodb put-item --table-name SensoresEcoCity --item '{
  "sensor_id": {"S": "SENSOR-ZONA-Norte-01"},
  "timestamp": {"S": "2024-11-20T10:30:00Z"},
  "tipo_medicion": {"S": "CO2"},
  "valor": {"N": "12"},
  "estado": {"S": "OK"}
}'
```
```
aws dynamodb put-item --table-name SensoresEcoCity --item '{
  "sensor_id": {"S": "SENSOR-ZONA-Norte-01"},
  "timestamp": {"S": "2024-11-20T10:45:00Z"},
  "tipo_medicion": {"S": "CO2"},
  "valor": {"N": "18"},
  "estado": {"S": "Alerta"}
}'
```
```
aws dynamodb put-item --table-name SensoresEcoCity --item '{
  "sensor_id": {"S": "SENSOR-ZONA-Norte-01"},
  "timestamp": {"S": "2024-11-20T11:00:00Z"},
  "tipo_medicion": {"S": "CO2"},
  "valor": {"N": "11"},
  "estado": {"S": "OK"}
}'
```
![alt text](<imagenes/Captura de pantalla 2025-11-20 203516.png>)

## 3. Consulta de Datos (Read - Query)

```
~ $ aws dynamodb query 
   --table-name SensoresEcoCity 
   --key-condition-expression "sensor_id = :id" 
   --expression-attribute-values '{":id": {"S": "SENSOR-ZONA-Norte-01"}}'
```

![alt text](<imagenes/Captura de pantalla 2025-11-20 204413.png>)

![alt text](<imagenes/Captura de pantalla 2025-11-20 204529.png>)

![alt text](<imagenes/Captura de pantalla 2025-11-20 204742.png>)

## 4. Actualización de Datos (Update)

```
aws dynamodb update-item 
  --table-name SensoresEcoCity 
  --key '{"sensor_id": {"S": "SENSOR-ZONA-Norte-01"}, "timestamp": {"S": "2024-11-20T10:00:00Z"}}' 
  --update-expression "SET estado = :newEstado, nota = :newNota" 
  --expression-attribute-values '{":newEstado":{"S":"Mantenimiento"}, ":newNota":{"S":"Recalibrado por técnico"}}'
```

## 5. Eliminación de Datos (Delete)

```
aws dynamodb delete-item 
  --table-name SensoresEcoCity 
  --key '{"sensor_id": {"S": "SENSOR-ZONA-Norte-01"}, "timestamp": {"S": "2024-11-20T10:00:00Z"}}'
```

## 6. Reto Avanzado: Alertas Globales

**Con tu diseño actual (clave partición = ID Sensor), ¿puedes hacer esto eficientemente con un Query? ¿Por qué?**

No, como la clave de partición es sensor_id, solo se puede consultar lecturas de un sensor. Para ver todas las alertas habría que hacer un Scan, que es lento y poco eficiente.

**Propón una solución técnica (GSI) para permitir esta consulta de forma eficiente.**

Se puede crear un índice secundario global llamado EstadoIndex, donde la Partition Key sea estado y la Sort Key sea timestamp. Así es posible hacer un Query con estado = "Alerta" y obtener directamente todas las lecturas de cualquier sensor, ordenadas por fecha.

## 7. Conclusión

DynamoDB encaja bien con datos de IoT porque puede guardar muchísimas lecturas de sensores de forma rápida y flexible. Escala sin problemas cuando aumentan los dispositivos y, con índices, es fácil buscar cosas como alertas o históricos sin complicarse demasiado.