<div align="center">
  
<img width="70%" alt="2" src="https://github.com/user-attachments/assets/fb8fed68-d86c-4810-af62-bbe7fac5b930" />

</div>

🇺🇸
1. [What Is SiftPipe?](#what-is-siftpipe)
2. [What Is SiftPipe For?](#what-is-siftpipe-for)
3. [What Problem Does SiftPipe Solve?](#what-problem-does-siftpipe-solve)
4. [What Design Principles Underlie SiftPipe?](#what-design-principles-underlie-siftpipe)
5. [How Does SiftPipe Accomplish Its Goals?](#how-does-siftpipe-accomplish-its-goals)

🇦🇷
1. [¿Qué es SiftPipe?](#qué-es-siftpipe)
2. [¿Para qué sirve SiftPipe?](#para-qué-sirve-siftpipe)
3. [¿Qué problema resuelve SiftPipe?](#qué-problema-resuelve-siftpipe)
4. [¿Qué principios de diseño sigue SiftPipe?](#qué-principios-de-diseño-sigue-siftpipe)
5. [¿Cómo logra SiftPipe sus objetivos?](#cómo-logra-siftpipe-sus-objetivos)

---

## What Is SiftPipe?  

SiftPipe is a tool that automatically looks for security weaknesses in web applications. Instead of a person manually trying to break into a site, SiftPipe uses AI to read the code, find likely weak spots, try realistic attacks, and check whether they actually worked.

## What Is SiftPipe For?
* Tests whether AI can genuinely help with security testing — not just in theory, but on real, working applications.
* Built as a thesis project, meant to be explained and evaluated by a committee.
* Never touches someone else's live website — everything it attacks runs on its own machine.
* Uses its own private copies of two real applications as its only targets.

## What Problem Does SiftPipe Solve?
Manually testing an app for security holes takes a skilled person a lot of time, and it's easy to miss things or forget to re-check after changes. SiftPipe turns that into something repeatable: run it once, get a full report of what was tried, what worked, and how serious each issue is — without someone doing the tedious parts by hand.

## What Design Principles Underlie SiftPipe?
A few rules guided how it was built: keep evidence for every finding, so nothing relies on "trust me"; never give one piece of the system more power than it strictly needs, so a bug in one part can't take over everything else; and be upfront about which shortcuts are fine for a small test project versus what a real company's live product would actually need.

## How Does SiftPipe Accomplish Its Goals?
It works as a pipeline: first it reads the target's code, then it explores the live app to find pages and forms, then it tries real attacks against them, and finally it turns the results into a plain report. Each step is its own separate piece, so any one part can be checked, replaced, or improved on its own.

***

## ¿Qué es SiftPipe?
SiftPipe es una herramienta que busca automáticamente fallas de seguridad en aplicaciones web. En lugar de que una persona intente vulnerar un sitio a mano, SiftPipe usa inteligencia artificial para leer el código, detectar posibles puntos débiles, probar ataques realistas y verificar si realmente funcionaron.

## ¿Para qué sirve SiftPipe?
* Evalúa si la inteligencia artificial puede ayudar de verdad en pruebas de seguridad, no solo en teoría, sino sobre aplicaciones reales y en funcionamiento.
* Es un proyecto de tesis, pensado para poder explicarse y defenderse ante un tribunal.
* Nunca toca el sitio web de otra persona: todo lo que ataca corre en su propia máquina.
* Usa copias privadas propias de dos aplicaciones reales como únicos objetivos.

## ¿Qué problema resuelve SiftPipe?
Probar manualmente una aplicación en busca de fallas de seguridad le lleva mucho tiempo a una persona capacitada, y es fácil pasar algo por alto u olvidarse de volver a revisar después de un cambio. SiftPipe convierte ese proceso en algo repetible: se ejecuta una vez y se obtiene un informe completo de qué se probó, qué funcionó y qué tan grave es cada problema, sin que nadie tenga que hacer las partes tediosas a mano.

## ¿Qué principios de diseño sigue SiftPipe?
Algunas reglas guiaron su construcción: guardar evidencia de cada hallazgo, para que nada dependa solo de la palabra de alguien; nunca darle a una parte del sistema más poder del que necesita, para que un error en una pieza no pueda tomar control de todo lo demás; y ser honestos sobre qué atajos son aceptables para un proyecto de prueba pequeño, a diferencia de lo que necesitaría el producto real de una empresa en producción.

## ¿Cómo logra SiftPipe sus objetivos?
Funciona como un pipeline (una secuencia de pasos): primero lee el código del objetivo, después explora la aplicación en vivo para encontrar páginas y formularios, luego intenta ataques reales contra ellos y, finalmente, convierte los resultados en un informe claro. Cada paso es una pieza independiente, así que se puede revisar, reemplazar o mejorar una sola parte sin tocar el resto.




