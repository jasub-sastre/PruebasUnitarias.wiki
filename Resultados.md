Luego de finalizar todas las pruebas, incluyendo las de propiedades (con jqwik), se realizó una evaluación de la cobertura y la calidad de nuestras pruebas sobre nuestro código. A continuación un análisis de lo más importante.

## Análisis de resultados JaCoCo
<img width="1090" height="185" alt="image" src="https://github.com/user-attachments/assets/3d1a6fd7-1df5-4a44-a9e1-c7d4e9daa852" />
Estos fueron los resultados. Es importante ver que la carpeta service tiene un 100% de cobertura, pues ahí es donde está alojada Registry, donde se encuentra nuestra lógica. Lo que este porcentaje nos dice no es necesariamente que nuesta prueba es la mejor, sino que tenemos un altísimo porcentaje de código cubierto por unestras pruebas; la calidad las veremos con otras técnicas a continuación.
Sin embargo, sí hubo código si cubrir en la carpeta model, más específicamente en la clase Person, los métodos getName() y getGender() nunca fueron tocados:
<img width="982" height="230" alt="image" src="https://github.com/user-attachments/assets/5fef396a-3910-4a48-9f74-f22630c0483f" />
Si bien sí es una falta de cobertura técnicamente, para las reglas predefinidas de nuestro negocio es poco relevante, por lo que se decide mantenerlo así por ahora.

## Análisis de mutantes sobrevivientes (PIT)
<img width="980" height="241" alt="image" src="https://github.com/user-attachments/assets/0878d3e6-787d-408e-b6e7-a9185449b87d" />


**Resultado:** 2 mutantes sobrevivientes, ambos en la clase `Person.java`, y ambos marcados como `NO_COVERAGE` (no `SURVIVED`).

| Línea | Mutante | Método |
|---|---|---|
| 19 | retorno cambiado a `""` | `getName()` |
| 31 | retorno cambiado a `null` | `getGender()` |

**Razón por la que sucede esto**
`Registry.registerVoter()` nunca usa el nombre ni el género de la persona — las 7 reglas solo dependen de `id`, `age` y `alive`. Como esas líneas nunca se ejecutan en ningún test, PIT ni siquiera puede intentar matarlas: por eso el estado es `NO_COVERAGE`, no `SURVIVED`. Es el mismo hueco que ya se veía en JaCoCo (83% de cobertura en `model`).

**Eso no hace que mi prueba sea débil**
Ahí está la diferencia entre *coverage* y *mutation testing*:
- Si tuviera una prueba que invocara a `getGender()` sin comprobar el valor (sin `assertEquals`), el mutante habría sobrevivido de verdad, lo cual significaría que es una prueba débil.
- Pero el problema real es que la línea nunca se ejecutó, punto. No hay prueba débil, hay prueba inexistente.

Prueba de esto: el resto de la clase (`getId`, `getAge`, `isAlive`) sí tiene sus mutantes matados (`KILLED`), incluyendo las dos variantes de `isAlive()` (true→false y false→true). Y el *Test Strength* del paquete `model` es 100%: de lo que sí se ejecuta, todo está bien probado.

**Decisión:** no agregué tests para `getName()`/`getGender()` a propósito. Son getters sin lógica de negocio — cubrirlos solo inflaría el número sin probar nada real. El mutation score que importa es el de `service` (100%, toda la lógica de las 7 reglas), y el 92% global ya refleja bien la calidad de las pruebas.