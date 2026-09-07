## 3. Clases de Equivalencia y Valores Límite

| # | Variable / Condición | Clase de equivalencia | Válida/Inválida | Resultado esperado | Valores límite | Test asociado |
|---|---|---|---|---|---|---|
| 1 | `Person` | Objeto nulo | Inválida | `INVALID` | N/A (no aplica límite numérico) | `shouldReturnInvalidWhenPersonIsNull` |
| 2 | `id` | `id ≤ 0` | Inválida | `INVALID` | Borde: `id = 0` | `shouldReturnInvalidWhenIdIsNotPositive` |
| 2 | `id` | `id > 0` | Válida | (continúa evaluación) | Borde: `id = 1` | *(cubierto indirectamente en cada test que agregó exitosamente a una Persona, por ejemplo, `shouldRegisterValidPersonAtMaxAge`)* |
| 3 | `isAlive` | `false` (persona muerta) | Inválida | `DEAD` | N/A (booleano, sin límite numérico) | `shouldRejectDeadPerson` |
| 4 | `edad` | `edad < 0` | Inválida | `INVALID_AGE` | Borde: `edad = -1` | `shouldRejectInvalidAgeBelowZero` |
| 4 | `edad` | `0 ≤ edad ≤ 120` | Válida (rango biológico) | (continúa evaluación) | Bordes: `edad = 0`, `edad = 120` | `shouldRegisterValidPersonAtMaxAge` (borde superior) |
| 4 | `edad` | `edad > 120` | Inválida | `INVALID_AGE` | Borde: `edad = 121` | `shouldRejectInvalidAgeOver120` |
| 5 | `edad` | `0 ≤ edad < 18` | Inválida (menor) | `UNDERAGE` | Borde: `edad = 17` | `shouldRejectUnderageAt17` |
| 5 | `edad` | `edad ≥ 18` | Válida (mayor de edad) | (continúa evaluación) | Borde: `edad = 18` | `shouldRegisterValidPersonAtMinVotingAge` |
| 6 | `id` (repetido) | Id ya registrado previamente | Inválida | `DUPLICATED` | N/A (depende de estado, no de valor numérico límite) | `shouldRejectDuplicatedId` |
| 6 | `id` (único) | Id nunca antes registrado | Válida | (continúa evaluación) | N/A | `shouldRegisterTwoDifferentValidPeople` |
| 7 | Todas las anteriores cumplidas | Camino "feliz completo" | Válida | `VALID` | Bordes ya cubiertos en R4/R5 | `shouldRegisterValidPerson`, `shouldRegisterValidPersonAtMinVotingAge`, `shouldRegisterValidPersonAtMaxAge` |