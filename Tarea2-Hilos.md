# Tarea 2 - Implementacion de hilos en PythonPlantsVsZombies

En este proyecto se modifico el juego `PythonPlantsVsZombies` para aplicar programacion concurrente usando hilos. La idea principal fue separar algunas tareas de control del juego en hilos independientes, sin modificar la logica principal de dibujo y actualizacion de Pygame.

## Objetivo

El objetivo fue implementar hilos, bloqueos, semaforos, barreras y colas compartidas para controlar eventos del juego, como la generacion de zombis, la generacion de soles y la configuracion especial de disparos.

## Generador de oleadas de zombis

Se creo un hilo separado llamado `ZombieWaveGenerator`. Este hilo se encarga de controlar el tiempo de aparicion de los zombis definidos en el nivel.

El funcionamiento es el siguiente:

1. El juego principal sigue ejecutandose normalmente.
2. El hilo de oleadas espera el tiempo indicado para cada zombi.
3. Cuando se cumple el tiempo, el hilo agrega una orden a una cola compartida.
4. El hilo principal lee esa cola y crea el zombi en pantalla.

La creacion real del zombi se mantiene en el hilo principal, porque Pygame debe actualizar sprites y graficos desde el flujo principal del juego.

Para esta funcionalidad se usaron:

- `threading.Thread`: para ejecutar el generador de oleadas en paralelo.
- `Queue`: para almacenar las ordenes de creacion de zombis.
- `Lock`: para proteger el acceso a la cola y al estado compartido.
- `Semaphore`: para avisar al hilo principal que existen ordenes pendientes.
- `Barrier`: para sincronizar el inicio del hilo con el inicio del nivel.
- `Event`: para detener el hilo cuando termina o cambia el estado del juego.

En consola se muestran mensajes como:

```text
[HILO OLEADAS] Orden creada: Zombie en fila 2
[HILO PRINCIPAL] Creando zombi: Zombie en fila 2
```

## Generador de soles

Tambien se implemento un hilo separado llamado `SunGenerator`. Este hilo controla la generacion periodica de soles en los niveles donde aplica.

El funcionamiento es similar al de los zombis:

1. El hilo de soles espera un intervalo de tiempo.
2. Cuando se cumple el intervalo, agrega una orden a una cola compartida.
3. El hilo principal lee la cola.
4. El hilo principal crea el sol y lo agrega al grupo de sprites.

La creacion del sprite `Sun` tambien se mantiene en el hilo principal para evitar problemas con Pygame.

En consola se muestran mensajes como:

```text
[HILO SOLES] Orden creada: generar sol
[HILO PRINCIPAL] Creando sol en celda (3, 1)
```

## Tercera bala con mas daño y efecto de fuego

Se agrego un hilo llamado `FireShotConfigurator`, encargado de configurar los disparos especiales de las plantas.

Cada planta que dispara guisantes envia una solicitud al hilo configurador. Este hilo cuenta los disparos de cada planta y determina si el disparo debe ser normal o especial.

La regla implementada fue:

- Cada tercer disparo se convierte en una bala de fuego.
- La bala de fuego causa mas daño que una bala normal.
- La bala de fuego se muestra con un tinte naranja/rojizo.

Las constantes agregadas fueron:

```python
BULLET_DAMAGE_FIRE = 3
FIRE_BULLET_FREQUENCY = 3
```

Esta funcionalidad aplica a:

- `PeaShooter`
- `RepeaterPea`
- `ThreePeaShooter`

En consola se muestra:

```text
[HILO DISPAROS] Tercer disparo configurado como fuego con dano 3
```

## Archivos modificados

Los principales archivos modificados fueron:

- `source/state/level.py`: se agregaron los hilos de oleadas de zombis y generacion de soles.
- `source/component/plant.py`: se agrego el hilo configurador de disparos y la bala de fuego.
- `source/constants.py`: se agregaron constantes para el dano y la frecuencia de la bala de fuego.

## Conclusion

Con estas modificaciones, el juego conserva su funcionamiento original, pero ahora algunas decisiones de tiempo y configuracion se realizan mediante hilos independientes. El hilo principal sigue siendo responsable de crear, actualizar y dibujar los elementos graficos, mientras que los hilos secundarios producen ordenes o configuraciones que se comunican mediante colas compartidas y mecanismos de sincronizacion.
