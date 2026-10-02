# Preparar el plan de estudios

El plan de estudios dice **qué materias se dictan en cada grado y cuántas horas a la semana**. Es la entrada principal
del generador: si el plan está bien, el horario sale bien.

**Quién:** coordinador de la sede o administrador.
**Dónde:** menú **Plan de estudios**, con el año lectivo y la sede elegidos en la barra superior.

## Crear el plan del año

1. Si la sede no tiene plan para el año, pulse **Crear plan de estudios**.
2. **Nombre**: opcional; se propone *Plan de estudios 2026 - Sede Principal*.
3. **Copiar de**: elija el plan del año anterior para partir de sus materias, horas y reglas. Déjelo vacío para empezar
   en blanco.
4. Pulse **Crear**.

> [!TIP]
> Copiar el plan anterior es lo más rápido: normalmente solo cambian unas pocas celdas de un año a otro.

## Agregar o cambiar una materia en un grado

Haga clic en la celda de la materia y el grado. Se abre el editor:

| Campo | Qué poner |
|---|---|
| **Forma de dictarla** | **Regular**: ocupa horas de la jornada. **Transversal**: no tiene horas propias; elija en qué materia **se integra**. **Contrajornada**: se dicta en otra jornada; elija la **jornada donde se dicta**. |
| **Intensidad horaria semanal** | Horas por semana. |
| **Máx. horas por día** | Por ejemplo 2, para que Matemáticas no caiga 3 horas el mismo día. |
| **Máx. horas seguidas** | 2 permite bloques dobles; 1 obliga a separarlas. |
| **Espacio requerido** | Si necesita una sala especial: sala de informática, laboratorio, biblioteca, cancha… |
| **IH distinta por periodo** | Solo si en algún periodo cambia la intensidad; vacío = la general. |
| **Nota para el documento** | Aclaración que se imprime con el plan. |

Pulse **Guardar**. Para quitar la materia de ese grado, use el botón de eliminar del editor.

> [!NOTE]
> Con **Máx. horas por día = 2** y **Máx. horas seguidas = 2**, si la materia cae 2 horas en un día, el generador
> las pone **seguidas** (bloque doble).

## Comprobar los totales

La última fila de la tabla suma las horas semanales de cada grado (solo las materias regulares).

> [!IMPORTANT]
> El total de cada grado no puede superar las horas de clase de la semana (en el colegio de ejemplo,
> 8 × 5 = **40**). Si las supera, las horas que no caben quedan **sin ubicar**.

Con el selector **IH general / Periodo 1 / Periodo 2…** vea los totales de cada periodo; en naranja, las horas
ajustadas para ese periodo.

## Aprobar el plan

Cuando esté listo, pulse **Aprobar**: el plan queda bloqueado y nadie lo cambia por error mientras se arman los
horarios. Para corregirlo, pulse **Reabrir**, haga el cambio y vuelva a aprobarlo.

> [!NOTE]
> Se puede generar un horario con el plan en borrador (útil para probar), pero lo recomendable es aprobarlo antes de
> generar el horario definitivo.

Para el nombre del plan y las notas generales que se imprimen al pie, use **Nombre y notas**.

**Siguiente:** [[Configurar docentes y disponibilidad|Configurar-docentes-y-disponibilidad]].
