## ¿Qué escenarios no se cubrieron y por qué?
No se cubrió el escenario en el que se toma en cuenta el nombre y/o el género de la persona para definir algún procedimiento. No se cubrió este escenario porque los intereses de la registraduría predefinidos no abarcaban estos aspectos.

## ¿Qué defectos reales detectaron los tests?
Debido a que la lógica del código necesaria para pasar los tests no era muy compleja, en realidad no recuerdo algún problema real identificado por las pruebas. Sin embargo, haber hecho primero las pruebas, como indica TDD, sí permitió pensar mucho mejor en la implementación desde el principio para que pasara el test. Por ejemplo, para el caso de la regla R4 (tests shouldRejectInvalidAgeOver120 y shouldRejectInvalidAgeBelowZero) inicialmente pensé en implementar una lógica como esta: 
`if (!(p.getAge()<120) &&! (p.getAge()>0) )`
Pero después de pensar en que el test no pasaría porque estaba incluyendo el "AND", cambié la lógica para que el test pudiera ser pasado.

## ¿Cómo mejorarías la clase Registry para facilitar su prueba?
`Registry` ya es una clase pequeña y con relativamente pocas ramas condicionales, por lo que abstrarer responsabilidades de ella misma no sería óptimo. Lo único que sí cambiaría ahora sería escribir cada condicional existente en una sola línea respectivamente, para así facilitar su lectura, aunque ya está comentada y separada.
Si en el futuro aumentaran las reglas de negocio, se podría pensar en extraer la lógica de las reglas cada una o por grupos para mantener el SRP (Single Responsibility Principle)