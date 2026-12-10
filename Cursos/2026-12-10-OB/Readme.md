# Ciencia de Datos Potenciada con IA

# Programa

* Intro
* Cambio de paradigma de la Ciencia de Datos en la epoca de IA
* Agentes Preconstruidos de IA
* EDA (Analisis exploratorio de Datos)
* Machine Learning
  * Aprendizaje supervisado
    * Clasificacion
    * Regresion (Predecir Valores Futuros)
    * Deteccion de Anomalias
  * Aprendizaje no Supervisado
    * Clustering
  * Limpieza y Calidad de los Datos
    * Recopilacion de los datos
* Toma de Decisiones
* Definir un proceso reproducible para Ciencia de Datos
  * Galeria de Prompts
  * Skills.
  * Crear sus propios agentes

---

# Agente de Copilot para Ciencia de Datos

* Agente Analista
* Agente Investigador
* Prompt Coach
* ...Nuevo Agente / Cuadernos

> Tambien vamos a usar Excel como Fuente de Datos

# Metodologia

* Tips
 * Usar parte de los datos con el Agente Analista
 * Extraer el algoritmo
 * Ejecutarlo localmente con todos los datos

* Otros Tips
 * Cada prompt pasarlo por el agente prompt coach

# Agente Analista

* El Chat comun de copilot no es adecuado para el analisis de datos
* Si le pasas un excel muy extenso nada me asegura que lo procese todo y los valoes que me muestre sea correcto
* Vamos a comenzar armando un set de datos
 * https://excel.cloud.microsoft/
* Columnas
  * Cliente
  * Sucursal
  * Producto
  * Monto
  * Estado

* Primero le convertimos las columnas en una tabla
 * En la practica funciona mejor de esta manera

```
Convertime las columnas en una tabla
```

* LLenar con datos de prueba

```
Generame 2000 datos de prueba, completame la tabla tblClientes con datos posibles de una entidad banaria. El producto es por ejemplo Cuenta Corriente, etc... LA sucursal que sean sucursales de Puerto Rico.. El estado es el estado de la transacciion.
```

* Si este prompt lo mejoro con el prompt coach me devuelve algo asi

```
Generá **2.000 registros de datos sintéticos** para simular las operaciones de una entidad bancaria de Puerto Rico.

Completá directamente la tabla existente **tblClientes** del archivo Excel, respetando exactamente los nombres de las columnas y sus tipos de datos.

### Requisitos

1. **Cantidad:** Generá 2.000 registros diferentes y realistas.
2. **Productos bancarios:** Utilizá productos habituales de una entidad financiera, como:
   - Cuenta Corriente
   - Cuenta de Ahorros
   - Tarjeta de Crédito
   - Préstamo Personal
   - Préstamo Hipotecario
   - Préstamo de Auto
   - Certificado de Depósito

3. **Sucursales:** Utilizá ubicaciones de Puerto Rico, como San Juan, Bayamón, Carolina, Ponce, Caguas, Mayagüez, Arecibo y Guaynabo.

4. **Estado:** Este campo representa el estado de la transacción bancaria, no el estado del cliente. Utilizá valores como:
   - Completada
   - Pendiente
   - Rechazada
   - Cancelada

5. **Realismo de los datos:**
   - Generá importes coherentes con cada producto bancario.
   - Utilizá fechas distribuidas a lo largo de los últimos 12 meses, cuando corresponda.
   - Mantené relaciones lógicas entre los campos.
   - Introducí variedad en los registros para permitir análisis estadísticos.
   - Evitá patrones excesivamente repetitivos.
   - Utilizá exclusivamente datos ficticios, sin información personal real.

### Instrucciones importantes

- Trabajá sobre la tabla **tblClientes** existente.
- No modifiques los nombres ni la estructura de las columnas.
- No agregues columnas nuevas.
- No reemplaces fórmulas existentes.
- No crees una tabla adicional.
- Completá todos los campos obligatorios.
- Verificá que los datos sean consistentes y que la tabla contenga exactamente 2.000 registros de prueba al finalizar.

**Resultado esperado:** La tabla tblClientes debe quedar completa con 2.000 registros bancarios sintéticos, variados y coherentes, listos para realizar análisis con Excel y Microsoft 365 Copilot.
```

## Limitaciones del copilot comin

> [!WARN]
> NO HACER NUNCA EN EL COPILOT COMUN ALGO COMO ESTO

```
Calculame el monto total por surcusal. 
```

> [!WARN]
> NO PUEDO ASEGURAR QUE EL COPILOT COMUN USE EL INTERPRETE DE CODIGO Y QUE LOS RESULTADOS SEAN FIABLES
