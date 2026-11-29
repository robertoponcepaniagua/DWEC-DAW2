<!-- Libro de dudas para apuntar y resolver dudas -->

# Libro de dudas — UD6: Asincronía

## 1. Diferencia entre Promise y await

Una Promise representa el resultado futuro de una operación.
Await espera a que termine la promesa y obtiene su resultado.

```js
const promesa = pedir(id);          // Promise
const resultado = await pedir(id);  // Resultado
```

Await no bloquea todo el programa, solamente pausa la función asíncrona.

## 2. ¿Cuándo utilizar new Promise()?

Cuando necesitamos crear una promesa desde cero, por ejemplo, con un temporizador o un callback.

```js
const promesa = new Promise((resolve, reject) => {
    setTimeout(() => {
        resolve("Terminado");
    }, 1000);
});
```

Si una función ya devuelve una promesa, no necesitamos crear otra.

```js
const promesa = pedir(id);
```

## 3. Diferencia entre resolve y reject

- resolve(valor): cumple la promesa.
- reject(error): rechaza la promesa.

El orden de los parámetros es importante.

```js
new Promise((resolve, reject) => {
    // Código
});
```

Aunque solamente necesitemos reject, debemos respetar su posición.

```js
new Promise((_, reject) => {
    reject(new Error("Error"));
});
```

## 4. Diferencia entre resolve, reject, error y valor

Resolve y reject son funciones.
Error y valor son datos que recibimos del callback.

```js
new Promise((resolve, reject) => {
    fn(...args, (error, valor) => {
        if (error) {
            reject(error);
        } else {
            resolve(valor);
        }
    });
});
```

No debemos utilizar los mismos nombres en ambos callbacks porque ocultaríamos las funciones originales.

## 5. Funciones recibidas como parámetros

Cuando recibimos una función como parámetro, no necesitamos volver a declararla.

```js
async function consultar(id, pedir) {
    const resultado = await pedir(id);
    return resultado;
}
```

- pedir: referencia a la función.
- pedir(id): ejecución de la función.
- await pedir(id): ejecución y espera del resultado.

fn es simplemente una variable que contiene una función.

## 6. Ejecutar varias peticiones a la vez

Cuando las peticiones son independientes, debemos ejecutarlas sin esperar individualmente.

```js
const promesas = [];

for (const id of ids) {
    promesas.push(pedir(id));
}

return Promise.all(promesas);
```

Promise.all mantiene el orden original de las promesas, aunque terminen en otro orden.

No debemos utilizar await dentro del bucle.

## 7. Ejecutar peticiones de una en una

Cuando las peticiones deben ejecutarse en orden, utilizamos await dentro del bucle.

```js
for (const elemento of elementos) {
    await enviar(elemento);
}
```

Si una promesa falla y no capturamos el error, la función se rechaza y el bucle se interrumpe.

```text
CONCURRENTE:

Petición 1  ██████████
Petición 2  ██████████
Petición 3  ██████████

SECUENCIAL:

Petición 1  ██████████
Petición 2            ██████████
Petición 3                      ██████████
```

## 8. Diferencias entre los métodos de Promise

| Método | Comportamiento |
|---|---|
| Promise.all() | Todas deben cumplirse. Si alguna falla, se rechaza. |
| Promise.allSettled() | Espera todas, aunque algunas fallen. |
| Promise.race() | La primera que termine determina el resultado. |
| Promise.any() | Se cumple con la primera que tenga éxito. |

Promise.race no cancela las promesas perdedoras.

## 9. Promise.allSettled()

Permite obtener los resultados de todas las promesas, incluidas las que han fallado.

```js
const resultados = await Promise.allSettled(promesas);
```

Ejemplo de resultado:

```js
[
    { status: "fulfilled", value: 25 },
    { status: "rejected", reason: new Error("Error") },
    { status: "fulfilled", value: 15 }
]
```

- status: estado final de la promesa.
- value: resultado si se ha cumplido.
- reason: motivo del rechazo.

```js
if (resultado.status === "fulfilled") {
    console.log(resultado.value);
}
```

Los resultados mantienen el orden de las promesas originales.

## 10. Encadenar peticiones dependientes

Cuando una petición necesita el resultado de otra, debemos esperar primero a la anterior.

```js
const reparacion = await pedirReparacion(id);
const cliente = await pedirCliente(reparacion.cliente);
```

```text
ID
 ↓
Pedir reparación
 ↓
Obtener reparación
 ↓
Obtener identificador del cliente
 ↓
Pedir cliente
 ↓
Obtener cliente
```

Antes de escribir código, debemos identificar qué recibe y qué devuelve cada función.

## 11. Recorrer objetos que contienen funciones

Los objetos normales no pueden recorrerse directamente mediante for...of.

```js
proveedores.entries();       // Incorrecto
Object.entries(proveedores); // Correcto
```

Para obtener la clave y la función:

```js
for (const [nombre, fn] of Object.entries(proveedores)) {
    const promesa = fn(pieza);
}
```

- nombre: clave del objeto.
- fn: función almacenada como valor.
- fn(pieza): ejecuta la función y devuelve una promesa.

## 12. Ámbito de las funciones resolve y reject

Resolve y reject solamente existen dentro del ámbito donde se han declarado.

Si necesitamos rechazar una promesa desde fuera, podemos guardar una referencia.

```js
let rechazar;

const promesa = new Promise((resolve, reject) => {
    rechazar = reject;
});
```

Después podemos utilizar:

```js
rechazar(new Error("Cancelado"));
```

No debemos confundir guardar una función con ejecutarla.

```js
rechazar = reject; // Guardar referencia
rechazar(error);   // Ejecutar función
```

## 13. Cancelar temporizadores

SetTimeout devuelve un identificador de temporizador, no el tiempo transcurrido.

```js
const temporizador = setTimeout(() => {
    console.log("Terminado");
}, 1000);

clearTimeout(temporizador);
```

No podemos comprobar si ha terminado de esta manera:

```js
if (temporizador !== ms) {
    // Incorrecto
}
```

Podemos utilizar una variable booleana para controlar su estado.

```js
let terminado = false;
```