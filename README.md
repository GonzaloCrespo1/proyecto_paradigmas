# Hill Slingers

Artillería 3D por turnos contra un bot que aprende. Proyecto final de la asignatura Paradigmas y Técnicas de Programación (ICAI, curso 26/27).

## Integrantes

- **Mateo Gómez-Acebo Girardet**
- **Gonzalo Crespo Comín**

Repositorio: https://github.com/GonzaloCrespo1/proyecto_paradigmas

## El juego

El jugador y el bot están cada uno en su colina, con una colina grande en medio que oculta al rival. Solo se ve una columna de luz sobre su zona y una guía corta del propio tiro, así que hay que estimar ángulo y fuerza y corregir turno a turno.

**Hecho:** bucle de partida con menú, turnos, fin y reinicio; apuntado con teclado y bot; física del disparo; cámaras, rival oculto, escenario e interfaz.
**Previsto:** vida y daño, victoria y derrota, armas con habilidades y bot que aprende (hoy elige su tiro al azar).

## Diseño de arquitectura

- Diagrama de clases UML: [PDF](docs/uml/Hill_Slingers_UML_parcial.pdf) y [fuente de draw.io](docs/uml/Hill_Slingers_UML_parcial.drawio)
- Descripción del proyecto (objetivo, funcionamiento y esquema general): dentro del [zip de la Entrega 1](docs/entrega1/1_MateoGomezAcebo_GonzaloCrespoComin_HillSlingers_26_27.zip)
- Cuaderno de desarrollo por fases: [docs/pdf](docs/pdf)

Patrones implementados: State, Observer, Singleton, Command, Strategy y Factory.

## Cómo ejecutarlo

1. Abrir la carpeta del repositorio con Unity **6000.6.7f1**.
2. Abrir la escena de `Assets/_Project/Scenes` y pulsar Play.

| Tecla | Acción |
|---|---|
| Espacio (en el menú) | Empezar la partida |
| W / S o flechas | Elevación |
| A / D o flechas | Giro horizontal |
| Espacio (mantener) | Cargar la fuerza |
| Enter | Disparar |
| R (al terminar) | Reiniciar |

## Cómo trabajamos

### Ramas
- `main` siempre compila y se puede jugar. No se hace push directo a `main`.
- Una rama por fase, con el nombre `fase-N-nombre` (por ejemplo `fase-2-flujo-partida`).
- Cada fase termina con un pull request revisado por la otra persona. Al unirlo a `main` se pone la etiqueta `fase-N`.

### Commits
- Un commit por subpaso del plan como mínimo, y más si hace falta.
- El mensaje describe en pocas palabras qué se ha hecho. Ejemplo: `estados de partida`. La relación entre subpasos y commits queda registrada en el cuaderno de desarrollo.

### Unity y git
- Se suben siempre los archivos `.meta`, junto a su script o asset.
- No se suben `Library`, `Temp`, `Logs`, `UserSettings` ni `obj`: ya los ignora el `.gitignore`.
- Mover o renombrar archivos siempre desde la ventana Project de Unity, nunca desde el Explorador.
- Una sola persona toca una escena a la vez; lo demás va en prefabs.
- Hacer pull antes de empezar a trabajar.

## Estructura del proyecto

```
Assets/_Project/
  Scenes/      escenas
  Scripts/
    Core/      flujo de la partida y eventos
    Gameplay/  terreno, armas, proyectiles y vida
    AI/        bot
    UI/        interfaz
  Data/        datos de armas y configuración
  Prefabs/     prefabs
docs/          diseño, cuaderno de desarrollo y entregas
```

## Convenciones de código
- Clases, interfaces y métodos en `PascalCase`; las interfaces empiezan por `I` y solo declaran métodos.
- Variables en `camelCase`; los campos privados llevan `_` delante.
- Un archivo por clase, con el mismo nombre que la clase.
- Antes de unir una rama se revisa: una responsabilidad por clase, sin código duplicado (DRY), sin código "por si acaso" (YAGNI), sin cadenas del tipo `a.b().c().d()` (Ley de Deméter) y con los eventos desuscritos al destruir el objeto.
