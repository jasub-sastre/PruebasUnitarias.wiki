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
  

## 2. Historia TDD
En esta sección se documentará cada iteración TDD se dio.

### a. R2 -> Regla `id debe ser positivo`
#### RED
Para esta regla, se inició creando un test que se pasa cuando el id es mayor a cero (numero entero `int`), por lo que arrojaría rojo, puesto que aún no se había implementado código. Se utilizó el siguiente código:
```
@Test
    @DisplayName("Un id menor o igual a cero se rechaza con INVALID")
    void shouldReturnInvalidWhenIdIsNotPositive() {
        // Arrange
        Person person = new Person("Beto", 0, 25, Gender.MALE, true);

        // Act
        RegisterResult result = registry.registerVoter(person);

        // Assert
        assertEquals(RegisterResult.INVALID, result);
    }
```
*Nótese que se usó el valor 0 como id, pues es el valor que está más cerca de la frontera entre lo que debería ser válido y lo que no, es la clase de equivalencia más "peligrosa"*
#### GREEN
Luego de comprobar que el test falló, se creó la función que cumple con el test:
```
if (p.getId() <= 0){
            return RegisterResult.INVALID; // Esta es la regla 2, un id menor o igual a 0 es inválido
        }
```
De esta manera, al ejecutar `mvn clean test`, el test resulta ser aprobado. 
 
#### REFACTOR
En este caso, el código para que el test pase está lo suficientemente optimizado, no es necesario hacer alguna refactorización. Por esta razón, no se hará nada en esta fase.

### R4 -> Comprobar edad biológicamente posible.
Seguimos con R4 porque R3 ya estaba implementado :)
#### RED
Se decidió dividir este test en 2: uno que se pase cuando recibe AGE_INVALID teniendo una edad mayor a 120 y otro que lo hace cuando la persona tiene una edad menor a 0:
```
@Test
@DisplayName("Una edad negativa se rechaza con INVALID_AGE")
void shouldRejectInvalidAgeBelowZero() {
    // Arrange
    Person person = new Person("Diana", 3, -1, Gender.FEMALE, true);

    // Act
    RegisterResult result = registry.registerVoter(person);

    // Assert
    assertEquals(RegisterResult.INVALID_AGE, result);
}

@Test
@DisplayName("Una edad mayor a 120 se rechaza con INVALID_AGE")
void shouldRejectInvalidAgeOver120() {
    // Arrange
    Person person = new Person("Elena", 4, 121, Gender.FEMALE, true);

    // Act
    RegisterResult result = registry.registerVoter(person);

    // Assert
    assertEquals(RegisterResult.INVALID_AGE, result);
}
```
Como no hay lógica implementada aún en Registry.java, la prueba no pasa.

#### GREEN
Se escribe el código mínimo para pasar la prueba; fue este:
```
// Regla de edad biológicamente posible (R4)
if (p.getAge() < 0 || p.getAge() > 120) {
    return RegisterResult.INVALID_AGE;
}
```
Ahora ya se pasa la prueba. Nótese que las edades 0 y 120 son válidas, tal como se definió en las reglas de negocio.

#### REFACTOR 
Aunque el código ya está bastante bien optimizado, se decidió que ls valores mínimos y máximos de edad se pondrían como constantes:
```
private static final int MIN_AGE = 0;
private static final int MAX_AGE = 120;
if (p.getAge() < MIN_AGE || p.getAge() > MAX_AGE) {
            return RegisterResult.INVALID_AGE;
        }
```
Con esto ya tenemos este ciclo completo.

### R5 -> Persona mayor de edad o si no, `UNDERAGE`
#### RED
Se crea el test que si no recibe UNGERAGE no se pasa:
```
@Test
@DisplayName("Una persona de 17 años se rechaza con UNDERAGE")
void shouldRejectUnderageAt17() {
    // Arrange
    Person person = new Person("Fabián", 5, 17, Gender.MALE, true);
    // Act
    RegisterResult result = registry.registerVoter(person);
    // Assert
    assertEquals(RegisterResult.UNDERAGE, result);
}
```
En este punto, sin implementación, el test no pasa, queda en rojo.

#### GREEN
El código propuesto para pasar la prueba simplemente arroja un UNDERAGE si la edad está por debajo de 18:
```
// Regla de mayoría de edad (R5)
        if (p.getAge()<18){
            return RegisterResult.UNDERAGE;
        }
```
Después de esto, el test pasa con GREEN.

#### REFACTOR
Como el código ya está bastante limpio y eficiente, lo único que se movera en esta sección será nuevamente asignar 18 a una constante de mínima edad para votar:
```
MIN_VOTING_AGE = 18;
/*...*/
if (p.getAge()<MIN_VOTING_AGE) //...
```

### R6 -> Validación de duplicados
Se hará con base al número de documento, tal como se define en las reglas del negocio. Esta regla es distinta a las demás porque requiere que Registry tenga un campo de *estado*, es decir, memoria que persiste entre llamadas.
#### RED

```
@Test
@DisplayName("Un id ya registrado se rechaza con DUPLICATED")
void shouldRejectDuplicatedId() {
    // Arrange
    Person first = new Person("Gabriel", 6, 30, Gender.MALE, true);
    Person duplicate = new Person("Helena", 6, 40, Gender.FEMALE, true);
    // Act
    registry.registerVoter(first);
    RegisterResult result = registry.registerVoter(duplicate);
    // Assert
    assertEquals(RegisterResult.DUPLICATED, result);
}
```
Nótese que primero se registra exitosamente una persona que pasa todos los filtros anteriores (R1->R5) y luego se intenta agregar otra persona que también pase las reglas anteriores per o tenga el mismo ID. Si el test no recibe un `DUPLICATED` como respuesta a esa acción, el test no se pasa.

#### GREEN
Para que el test pase, se implementa primero un código para "guardar" todos los ids que se registren exitosamente, y luego se implementa la lógica que valida cuando una nueva Persona tiene un mismo id:
```
private final Set<Integer> registeredIds = new HashSet<>(); // un conjunto donde se insertarán todos los ids exitosamente registrados.

if (registeredIds.contains(p.getId())) { // se compara si el nuevo id ya existe en el conjunto de ids
    return RegisterResult.DUPLICATED;
} 
// por último, para que funcione el test y para mantener la lógica limpia, si no está repetido y cumple las condiciones, el id se agrega al set:
registeredIds.add(p.getId());

``` 
De esta manera, el test ahora sí se aprueba.
Nota: también fue necesario añadir los imports java.util.Set y java.util.HashSet, para poder usar el Set.

#### REFACTOR
El código implementado es suficientemente eficiente. No hay necesidad de ajustar algo extra. 


### R7 -> Se registra exitosamente al cumplir el resto de condiciones
Como para esta regla no hay que crear un test nuevo, el ciclo TDD no va a tener que hacerse tal como se hizo anteriormente, porque ya no tendría sentido hacer un RED para un test que no tendría que fallar en este momento y para el que después no vamos a cambiar la lógica (return RegisterResult.VALID). Por lo tanto, lo que sí se va a hacer es evaluar algunos casos especiales para confirmar que no hayan bugs:
```
// Caso de persona == 18 años
@Test
@DisplayName("Una persona de exactamente 18 años se registra como VALID")
void shouldRegisterValidPersonAtMinVotingAge() {
    // Arrange
    Person person = new Person("Ismael", 7, 18, Gender.MALE, true);
    // Act
    RegisterResult result = registry.registerVoter(person);
    // Assert
    assertEquals(RegisterResult.VALID, result);
}

// Caso de persona == 120 años
@Test
@DisplayName("Una persona de exactamente 120 años se registra como VALID")
void shouldRegisterValidPersonAtMaxAge() {
    // Arrange
    Person person = new Person("Julia", 8, 120, Gender.MALE, true);
    // Act
    RegisterResult result = registry.registerVoter(person);
    // Assert
    assertEquals(RegisterResult.VALID, result);
}

// Caso de dos personas distintas y válidas que se registran como VALID
@Test
@DisplayName("Dos personas distintas y válidas se registran ambas como VALID")
void shouldRegisterTwoDifferentValidPeople() {
    // Arrange
    Person first = new Person("Karina", 9, 25, Gender.FEMALE, true);
    Person second = new Person("Leo", 10, 35, Gender.MALE, true);
    // Act
    RegisterResult resultFirst = registry.registerVoter(first);
    RegisterResult resultSecond = registry.registerVoter(second);
    // Assert
    assertEquals(RegisterResult.VALID, resultFirst);
    assertEquals(RegisterResult.VALID, resultSecond);
}

``` 
Como después de correr estos tests específicos, el resultado es VERDE, ya podemos decir que todas las iteraciones se han culminado exitosamente.