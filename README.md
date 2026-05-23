# Proyecto: Aplicaciones de Secuencia Fibonacci y Numeros Primos en la Vida Cotidiana 

## Descripción
Este proyecto integra **matemáticas aplicadas, seguridad informática, análisis de mercado y música** en un entorno web modular.  
Se utilizan secuencias como **Fibonacci** y **números primos** para demostrar aplicaciones prácticas en:
- Generación de contraseñas seguras.
- Retrocesos y proyecciones en mercados financieros.
- Representación de intervalos y ritmos musicales.

El diseño visual está inspirado en la paleta **Mercedes F1** , con un estilo minimalista y responsivo.

---

##  Estructura del proyecto
- `index.html` → Página principal con secciones organizadas.
- `style.css` → Estilos visuales (paleta Mercedes F1, tipografías Google Fonts, diseño responsivo).
- `codigo.js` → Algoritmo de generación de contraseñas usando Fibonacci y primos.
- `mercado.js` → Algoritmo de retrocesos y proyecciones de Fibonacci aplicado a precios de mercado.
- `musica.js` → Algoritmo para mostrar intervalos armónicos y polirritmos visuales.
- `README.md` → Documento explicativo del proyecto.

---

##  Algoritmos

### 1. Generador de contraseñas (`codigo.js`)
- Combina **Fibonacci** y **números primos** con una semilla textual y el tiempo actual.
- Usa operaciones XOR y conversión a **Base62** para dispersión.
- Opciones de personalización: incluir símbolos, mayúsculas, números.
- Estima la entropía en bits para medir seguridad.

**Explicación:**  
Este algoritmo demuestra cómo secuencias matemáticas pueden aumentar la variabilidad y evitar patrones predecibles en contraseñas.

---

### 2. Retrocesos y proyecciones de mercado (`mercado.js`)
- Calcula **niveles de retroceso de Fibonacci** entre un máximo y un mínimo.
- Genera **proyecciones alcistas y bajistas** usando razones entre términos consecutivos.
- Dibuja un gráfico con niveles, precios y etiquetas.

**Explicación:**  
Este algoritmo muestra cómo los ratios de Fibonacci se aplican en análisis técnico para identificar soportes, resistencias y posibles escenarios de precio.

---

### 3. Algoritmo musical (`musica.js`)
- Representa intervalos armónicos con proporciones matemáticas:
  - Octava (2:1), Quinta justa (3:2), Tercera mayor (5:4).
- Genera un ciclo rítmico de 15 pulsos, marcando múltiplos de 3 y 5.
- Visualiza polirritmos mediante elementos HTML estilizados.

**Explicación:**  
Este algoritmo conecta matemáticas con música, mostrando cómo las proporciones y ciclos numéricos crean armonía y ritmo.

---

##  Diseño
- Paleta inspirada en **Mercedes F1**: negro profundo, gris plata, verde Petronas.
- Tipografías: *Inter*, *Roboto*, *Montserrat*.
- Layout responsivo con **grid** y **flexbox**.
- Secciones organizadas en paneles con explicaciones y resultados.
- Media query para 4 tipos de pantalla

---

##  Uso
1. Abrir `index.html` en un navegador.
2. Explorar las secciones:
   - Generador de contraseñas.
   - Retrocesos y proyecciones de mercado.
   - Intervalos y ritmos musicales.
3. Revisar cada panel de **Algoritmo** para ver el código y explicación.

---

##  Objetivo 
Este proyecto busca demostrar cómo las **secuencias matemáticas** pueden aplicarse en distintos campos:
- Seguridad informática.
- Finanzas.
- Música.
Además, integra **programación web modular** (HTML, CSS, JS separados) y documentación clara para evaluación académica.

