# Métodos Numéricos (SCC-1017) - Actividad 6.3: Sistemas de EDOs y RK4 Vectorial (Circuito RLC)

Implementación en Java del método numérico de **Runge-Kutta de 4to orden (RK4) en forma vectorial** para resolver el sistema de ecuaciones diferenciales ordinarias de primer orden equivalente a la respuesta libre de un circuito RLC serie ($L = 1\text{ H}$, $R = 0.4\ \Omega$, $C = 1\text{ F}$).

## Archivos del Repositorio
* `src/RK4CircuitoRLC.java`: Código fuente con la evaluación del sistema de primer orden, el integrador RK4 vectorial y la comparación contra la solución analítica exacta.
* `README.md`: Documentación con instrucciones de clonación, compilación, ejecución y salida obtenida.

## Instrucciones de Clonación, Compilación y Ejecución

1. **Clonar el repositorio desde la terminal y entrar al directorio del código fuente:**

   ```bash
   git clone https://github.com/alelwc2-dotcom/RK4-Circuito-RLC.git
   cd RK4-Circuito-RLC/src
