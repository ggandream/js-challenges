## 📊 Concurrencias máximas en un calendario
Tenés una aplicación de calendario y querés analizar en qué momento del día hay más actividades solapadas (es decir, que ocurren al mismo tiempo).

Implementá la función getMaxConcurrentEvents que recibe un array de eventos. Cada evento tiene una hora de inicio y una hora de fin representadas como enteros (minutos desde las 00:00).

Tu función debe devolver el máximo número de eventos que están ocurriendo al mismo tiempo.

Ejemplos:

```js
const eventos = [
  { inicio: 60, fin: 120 }, // 1:00 a 2:00
  { inicio: 110, fin: 180 }, // 1:50 a 3:00
  { inicio: 150, fin: 210 }, // 2:30 a 3:30
]
 
getMaxConcurrentEvents(eventos)
// ➞ 2
 
// Entre el minuto 110 y 120 hay 2 eventos simultáneos.
// Entre el minuto 150 y 180 también hay 2. Pero nunca 3 a la vez.
```

### Reglas:
- Si un evento termina en el mismo minuto que otro empieza, no se consideran solapados.
- Todos los eventos son válidos: inicio < fin.
- El array puede estar vacío, y en ese caso devolvés 0.
- Las horas están dadas en minutos desde la medianoche (ej: 60 = 1:00am, 90 = 1:30am).

## Solución:

```js
function getMaxConcurrentEvents(eventos) {
  let horas = [];
  let max = 0;
  let contador = 0;

  for (const { inicio, fin } of eventos) {
    horas.push({tiempo: inicio, cambio: 1}); 
    horas.push({tiempo: fin, cambio: -1}); 
  }
  
  //Si dos puntos coinciden, el fin (-1) va antes que el inicio (1),
  // así un evento que termina justo cuando otro empieza no cuenta como simultáneo.
  horas.sort((a, b) => a.tiempo - b.tiempo || a.cambio - b.cambio);

  for(const {cambio} of horas){
    contador += cambio;
    max = Math.max(max, contador);
  }
  
  return max;
}
```

## Calificación: 93/100

### Fortalezas
1. Algoritmo de barrido (sweep line) correcto y eficiente, O(n log n) por el ordenamiento.
2. Maneja correctamente el caso de eventos que terminan justo cuando otro empieza, ordenando los fines antes que los inicios.
3. Maneja el array vacío devolviendo 0 de forma natural.
4. Uso adecuado de `const` y `let`, sin variables globales ni efectos secundarios.

### Debilidades
1. Los comentarios están en español pero el código usa nombres en español, lo cual es consistente; no hay problemas graves.
2. Las líneas con espacios finales tras los `push` podrían limpiarse para mayor consistencia de formato.

### Próximos pasos
1. Eliminar los espacios finales en las líneas de `push` para mantener un formato limpio.
