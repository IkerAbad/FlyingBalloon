# FlyingBalloon

Juego 2D de Unity (mayo de 2023), con Unity 2020.3.47f1. Controlas un globo que sube mientras mantienes la barra espaciadora y cae si la sueltas. Por la derecha vienen dinero y bombas: el dinero lanza fuegos artificiales y suena, la bomba explota y acaba la partida. El fondo se repite sin fin. La escena se llama `Challenge 3`, así que parte de un reto de los cursos de Unity Learn.

## Qué hay

- `PlayerControllerX.cs`: impulso inicial, flotar con la barra espaciadora hasta una altura máxima, colisiones con dinero y bombas, partículas y sonidos.
- `SpawnManagerX.cs`: genera dinero y bombas a alturas al azar cada 1,5 segundos mientras no se haya perdido.
- `MoveLeftX.cs` y `RepeatBackgroundX.cs`: mueven los objetos a la izquierda y repiten el fondo.
- `SpinObjectsX.cs`: hace girar objetos.
- `Assets/Scenes/Challenge 3.unity`, prefabs, materiales, partículas y sonidos del reto. Los modelos, texturas y audio son material de Unity para el ejercicio.

No lo he ejecutado desde aquí: Unity no está disponible en mi entorno de revisión, así que no he comprobado que abra y funcione.

## Cómo abrirlo

Abre la carpeta con Unity Hub usando la versión 2020.3.47f1 (u otra 2020.3 compatible) y carga la escena `Assets/Scenes/Challenge 3.unity`.

## Licencia

Mis cambios en los scripts de `Assets/Scripts` son MIT, ver [LICENSE](LICENSE). El material de partida del reto (modelos, texturas, sonidos y el resto de recursos) es de Unity Technologies y de sus autores, y se rige por sus propias condiciones.

---

# FlyingBalloon (English)

A 2D Unity game (May 2023), made with Unity 2020.3.47f1. You control a balloon that rises while you hold the space bar and falls when you let go. Money and bombs come in from the right: money sets off fireworks and a sound, a bomb explodes and ends the game. The background repeats endlessly. The scene is called `Challenge 3`, so it starts from a challenge of the Unity Learn courses.

## What's inside

- `PlayerControllerX.cs`: initial impulse, floating with the space bar up to a maximum height, collisions with money and bombs, particles and sounds.
- `SpawnManagerX.cs`: spawns money and bombs at random heights every 1.5 seconds while the game is not lost.
- `MoveLeftX.cs` and `RepeatBackgroundX.cs`: move objects to the left and repeat the background.
- `SpinObjectsX.cs`: spins objects.
- `Assets/Scenes/Challenge 3.unity`, prefabs, materials, particles and sounds from the challenge. The models, textures and audio are Unity's material for the exercise.

I have not run it from here: Unity is not available in my review environment, so I have not checked that it opens and works.

## Opening it

Open the folder with Unity Hub using version 2020.3.47f1 (or another compatible 2020.3) and load the scene `Assets/Scenes/Challenge 3.unity`.

## License

My changes to the scripts in `Assets/Scripts` are MIT, see [LICENSE](LICENSE). The challenge's starting material (models, textures, sounds and the rest of the assets) belongs to Unity Technologies and its authors and is governed by their own terms.
