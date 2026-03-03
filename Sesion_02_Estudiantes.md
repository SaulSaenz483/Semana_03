| <div align="right"><img src="../Logo-UNA-Rojo_FondoTransparente%20(2).png" width="120" alt="Logo UNA" /></div> | | <p align="right"><img src="../images.jpeg" width="120" alt="Logo EscINF" /></p> |
|:----------------------------------------------------|:-------------------------------------------------------------:|------------------------------------------------------------:|

**Programa de curso** · **Programación II**  
**Carrera:** Ingeniería de Sistemas de Información con grado en Bachillerato y salida lateral de Diplomado en Programación de Aplicaciones Informáticas.

---

# Semana 2 – Sesión 2 (Estudiantes)

**Duración:** 2 horas  
**Tema:** Principios informales (KISS, YAGNI) y formales (SOLID)

---

## Explicación (resumen)

- **KISS:** Mantener soluciones simples. **YAGNI:** No implementar lo que aún no se necesita.
- **SOLID:** S (una responsabilidad), O (abierto/cerrado), L (Liskov), I (interfaces segregadas), D (inversión de dependencias).

---

## Espacio para tu código

### Ejercicio 1: Responsabilidad única

Dos clases: una que solo calcula (por ejemplo precio con IVA) y otra que solo imprime. No mezcle cálculo e impresión en una sola clase.

```cpp
// CalculadorPrecio y ImpresorFactura (o similar)

```

### Ejercicio 2: Abierto/cerrado con herencia

Interfaz `Notificador` con `enviar(string)`. Al menos una implementación (por ejemplo Consola). Otra clase que extienda sin modificar el código existente.

```cpp
// Notificador, NotificadorConsola y posible extensión

```

### Ejercicio 3: Liskov – Figura, Rectangulo, Cuadrado

Jerarquía donde las derivadas pueden sustituir a la base sin romper el contrato. Use `Figura` (abstracta) con `area()` y derive `Rectangulo` y `Cuadrado`. Constructores con asignación en el cuerpo (no `ancho(a), alto(h)`).

```cpp
// Figura, Rectangulo, Cuadrado; función que recibe Figura& e imprime area()

```

---

## Criterios de validación (para el profesor)

- [ ] SOLID aplicado en al menos un ejemplo
- [ ] Constructores sin sintaxis tipo `b(base), h(alt)` en herencias
- [ ] Uso de `using namespace std;`
