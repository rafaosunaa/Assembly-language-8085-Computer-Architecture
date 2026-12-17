# Arquitectura de computadores · 8085 y DLX

![Ensamblador · 8085 · SuperDLX](docs/images/tecnologias.svg)

Dos familias de simuladores permiten observar la misma pregunta a escalas distintas. En el 8085 interesa seguir registros y puertos. En DLX interesa además saber cuándo estará disponible cada operando para la siguiente instrucción.

## Componentes y decisiones técnicas

| Componente | Responsabilidad y comportamiento |
|:---|:---|
| [Entrada y comparación](1%20Practica) | Ocho ficheros `.sim` para el 8085. En `Ejercicio1.sim`, dos lecturas de puerto alimentan una comparación con el valor que se conservó en B. |
| [Datos y registros](Bloque1/ejercicio1.s) | Las palabras `x` e `y` se cargan en R1 y R2. `ADD` produce R3 y `SW` lo deposita en `out` antes de la trampa de salida. |
| [Segmentación](Bloque2/AC-Practicas-Bloq2.pdf) | El guion permite estudiar riesgos de datos, adelantamientos y reordenación. La dependencia entre las cargas y la suma es un primer caso para trazar. |
| [SuperDLX](bloque3/Informe.pdf) | La memoria de validación acompaña a `p1.s` y al material del simulador. Separa el resultado funcional de las medidas de rendimiento. |

**Material complementario** · [Manual de Usuario.htm](bloque3/SuperDLX/Manual%20de%20Usuario.htm)

## Flujo de trabajo

```mermaid
flowchart LR
    A["Cargar operandos"] --> B["Resolver dependencias"]
    B --> C["Sumar"]
    C --> D["Guardar resultado"]
```

## Preparación y ejecución

Para la primera práctica se incluye `8085sim.jar`. En un entorno Java gráfico de confianza, abre el simulador con `java -jar 8085sim.jar` y carga un fichero `.sim`. Los veinte programas `.s` de los otros bloques requieren el simulador DLX correspondiente.

### Ejemplo de uso

En el primer ejercicio DLX, las palabras iniciales 4 y 8 permiten comprobar a mano que `out` debe valer 12. Anota en qué ciclo se escribe R3 y cuándo lo consume el almacenamiento. Los tiempos comentados en el fuente dependen del modelo de ejecución.

## Del registro al puerto de salida

![Traza de 80 a 01 en hexadecimal. Cada columna muestra una escritura, con el bit más significativo arriba.](docs/images/puerto.svg)

En 200 instrucciones, las variantes 3.a y 3.b escribieron 60 veces cada una. Tras `01` la secuencia invierte el sentido y vuelve por `02 04 08 10 20 40 80`. La versión 3.c alternó los puertos 00 y 01 y llegó a 61 escrituras. La versión base se detuvo en 15 escrituras al faltar el salto de retorno.

| Entradas 00, 01 y 02 en hex. | Salida 03 de `Ejercicio2.sim` |
|:---|:---:|
| `00 03 07` | `04` |
| `00 09 01` | `FF` |
| `01 04 04` | `08` |

Los tres ficheros del primer ejercicio tienen contenido idéntico. En DLX, los ejercicios 10 y 11 del primer bloque y el 8 del segundo solo contienen `.data 0`. En el segundo bloque quedan un inmediato incompleto en `ejercicio5.s` y un `divd` sin operandos en `ejercici7.s`. Como referencia para comprobar `p1.s` del tercer bloque, entre sus 100 valores el mínimo 5 aparece tres veces y el máximo 65 aparece dos. El recuento procede de los datos del fuente.

## Verificación y límites

El motor Java ejecutó los ocho .sim con codificación normalizada y un límite de 200 instrucciones por escenario. En el primer ejercicio los pares hexadecimales 03/07, 09/01 y 04/04 dieron 07, 09 y FF en el puerto 03.

**Próximo paso.** SuperDLX queda pendiente de un entorno aislado para los ejecutables antiguos. Comparar ciclos con y sin adelantamiento.

---

Prácticas de Rafael Osuna Ventura. Los guiones, simuladores y trabajos compartidos conservan sus créditos originales · [Licencia](LICENSE)
