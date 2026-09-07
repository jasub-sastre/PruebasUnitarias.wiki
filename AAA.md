## Ejemplo concreto de uso de AAA
A se refiere a Arrange, Act, Assert, es decir:
1. Preparar
2. Actuar
3. Afirmar/corroborar
Es una estructura usada para hacer pruebas asegurando su calidad.

Un ejemplo en este proyecto es el siguiente (se encuentra en RegistryTest.java):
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
Nótese cómo primero se prepara en el entorno (Arrange) lo necesario para que se pueda ejecutar el resto de la prueba. Luego, se ejecuta la acción a evaluar (Act), en este caso, fue intentar registrar una persona luego de haber registrado otra antes con el mismo id; esto debería arrojar `DUPLICATED`. Finalmente, en assert, corroboramos que en realidad se está obteniendo el resultado esperado de la acción que se hizo en la sección Act.
Usando esta misma lógica de Arrange, Act y Assert, se construyeron el resto de pruebas, esas fueron las pautas para crear las pruebas.