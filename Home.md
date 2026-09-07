# TALLER DE PRUEBAS UNITARIAS 
##### *Jasub Sastre; único integrante.*

***

En este taller se trabajará el ciclo de TDD (Red -> Green -> Refactor) de manera repetida en un contexto simplificado de una registraduría, junto con otros aspectos del Desarrollo Manejado por Pruebas (TDD). 

## Inicio
### Resumen del dominio
En nuestro entorno tenemos la siguiente estructura:
``` 
src/
 ├─ main/java/edu/unisabana/tyvs/
 │   ├─ domain/
 │   │   ├─ model/              # Person, Gender, RegisterResult
 │   │   └─ service/            # Registry
 └─ test/java/edu/unisabana/tyvs/
     ├─ domain/
     │   └─ service/            # RegistryTest y RegistryPropertiesTest
```

Las clases dentro de `model/`funcionan cada una para lo siguiente:
- Person: clase encargada de modelar la estructura básica de una persona, junto con todos sus atributos.
- Gender: enum con un listado de posibles géneros.
- RegisterResult: enum con un listado de posibles resultados de registro. 
Por otro lado, la clase Registry es la encargada de ejecutar el proceso de registro basado en las condiciones dadas por el negocio; es en la que se encuentra la lógica del programa.
Dentro de `test/java/edu/unisabana/tyvs/domain/service` existen 2 clases:
- RegistryTest: es la clase de tests donde se llevan a cabo pruebas por ejemplo, sobre casos concretos.
- RegistryPropertiesTest: clase donde se encuentran las prubas basadas en propiedades. Usando la librería jqwik, esta clase genera cientos de combinaciones para intentar probar que una determinada regla se cumple **siempre**, en vez de hacer la prueba para un caso particular.

Las condiciones para que un usuario se registre exitosamente se dan por las **reglas del negocio**, que son las siguientes:

| # | Regla de negocio | Resultado |
|---|---|---|
| R1 | La persona no puede ser nula | `INVALID` |
| R2 | El número de documento debe ser positivo (`id > 0`) | `INVALID` |
| R3 | La persona debe estar viva | `DEAD` |
| R4 | La edad debe ser biológicamente posible (`0 ≤ edad ≤ 120`) | `INVALID_AGE` |
| R5 | La persona debe ser mayor de edad (`edad ≥ 18`) | `UNDERAGE` |
| R6 | Solo se permite una inscripción por número de documento | `DUPLICATED` |
| R7 | Si cumple todas las anteriores, queda registrada | `VALID` |

**Importancia del orden de evaluación:** el orden en el que están listadas las reglas no es un detalle accidental, es una decisión de diseño. El objetivo es que, si alguna de estas reglas falla, se retorne el primer valor que la hizo fallar. Es decir, que en el caso de una persona **muerta de 15 años** lo que devuelve es `DEAD`, no `UNDERAGE`, porque R3 se evalúa antes que R5. Este orden fue predefinido por las necesidades del negocio.


### Alcance del taller
Como el objetivo de este taller es practicar los principios más importantes de TDD, la clase Registry se evaluará como una clase de dominio puro, sin conexión a alguna infraestructura real. Los objetos `Person` se construyen directamente en el código de test. El único caso particular es al probar R6, porque Registry mantendrá un estado en memoria (por ejemplo, un conjunto de ids ya registrados) que existe solo mientras corre cada prueba.
  