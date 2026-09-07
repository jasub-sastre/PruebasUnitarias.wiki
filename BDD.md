## BDD por cada regla de negocio (Escenarios Given-When-Then)

### R1 -> Persona nula
**Given** no existe información de la persona (objeto `null`)

**When** se intenta registrar

**Then** el sistema responde `INVALID`

*Test: `shouldReturnInvalidWhenPersonIsNull`*

### R2 -> Id inválido
**Given** una persona con un id igual a 0 (o negativo)

**When** se intenta registrar

**Then** el sistema responde `INVALID`

*Test: `shouldReturnInvalidWhenIdIsNotPositive`*


### R3 -> Persona fallecida
**Given** una persona que no está viva

**When** se intenta registrar

**Then** el sistema responde `DEAD`

*Test: `shouldRejectDeadPerson`*

### R4 -> Edad fuera de rango biológico (borde inferior)
**Given** una persona con edad -1

**When** se intenta registrar

**Then** el sistema responde `INVALID_AGE`

*Test: `shouldRejectInvalidAgeBelowZero`*

### R4 -> Edad fuera de rango biológico (borde superior)
**Given** una persona con edad 121

**When** se intenta registrar

**Then** el sistema responde `INVALID_AGE`

*Test: `shouldRejectInvalidAgeOver120`*

### R5 —> Persona menor de edad
**Given** una persona viva, con edad biológicamente válida, de 17 años

**When** se intenta registrar

**Then** el sistema responde `UNDERAGE`

*Test: `shouldRejectUnderageAt17`*

### R6 —> Id duplicado
**Given** una persona ya registrada exitosamente con un id determinado

**When** se intenta registrar otra persona distinta con el mismo id

**Then** el sistema responde `DUPLICATED`

*Test: `shouldRejectDuplicatedId`*

### R7 —> Camino feliz (borde mínimo de edad)
**Given** una persona viva, con id válido y único, de exactamente 18 años

**When** se intenta registrar

**Then** el sistema responde `VALID`

*Test: `shouldRegisterValidPersonAtMinVotingAge`*

### R7 —> Camino feliz (borde máximo de edad)
**Given** una persona viva, con id válido y único, de exactamente 120 años

**When** se intenta registrar

**Then** el sistema responde `VALID`

*Test: `shouldRegisterValidPersonAtMaxAge`*