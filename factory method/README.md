# Plataforma Universitaria — Patrón Factory Method (Java)

Proyecto de la materia de **Patrones de Diseño**. Implementa el patrón creacional
**Factory Method (Método Fábrica)** con la temática de una **plataforma universitaria**,
mediante dos casos de uso:

1. **Notificaciones** (correo, SMS y push) — caso de uso principal.
2. **Emisión de documentos académicos** (constancia, boleta y credencial) — caso de uso a elección.

Todo el código, comentarios, variables y textos están en **español**. El proyecto usa solo el JDK
(sin Maven ni librerías externas) para poder compilarse y probarse en cualquier equipo.

## Requisitos

- JDK 17 o superior (probado con OpenJDK 21).
- Bash (Linux, macOS o Git Bash en Windows) para el flujo agéntico.

## Ejecución rápida

```bash
# Flujo agéntico completo: analiza, compila, prueba, ejecuta la demo y verifica la documentación
bash scripts/flujo_agentico.sh
```

Ejecución manual paso a paso:

```bash
mkdir -p salida/clases
javac -encoding UTF-8 -d salida/clases $(find src -name "*.java")

# Pruebas automáticas (termina con código 1 si alguna falla)
java -cp salida/clases edu.plataforma.factorymethod.PruebasFactoryMethod

# Demostración de ambos casos de uso
java -cp salida/clases edu.plataforma.factorymethod.aplicacion.AplicacionDemo
```

## Estructura de archivos

```
plataforma-universitaria-factory-method/
├── README.md                          ← este archivo
├── .gitignore                         ← ignora la carpeta generada «salida/»
├── scripts/
│   └── flujo_agentico.sh              ← flujo agéntico: analizar → compilar → probar → demo → documentar → informe
├── src/
│   ├── main/java/edu/plataforma/factorymethod/
│   │   ├── notificaciones/            ← CASO DE USO 1
│   │   │   ├── Notificacion.java                    (Producto: interfaz)
│   │   │   ├── NotificacionBase.java                (validaciones comunes, método plantilla)
│   │   │   ├── NotificacionCorreo.java              (Producto concreto)
│   │   │   ├── NotificacionSms.java                 (Producto concreto)
│   │   │   ├── NotificacionPush.java                (Producto concreto)
│   │   │   ├── CreadorNotificacion.java             (Creador abstracto + método fábrica)
│   │   │   ├── CreadorNotificacionCorreo.java       (Creador concreto)
│   │   │   ├── CreadorNotificacionSms.java          (Creador concreto)
│   │   │   └── CreadorNotificacionPush.java         (Creador concreto)
│   │   ├── documentos/                ← CASO DE USO 2
│   │   │   ├── Estudiante.java                      (record con los datos del estudiante)
│   │   │   ├── DocumentoAcademico.java              (Producto: interfaz)
│   │   │   ├── ConstanciaEstudios.java              (Producto concreto)
│   │   │   ├── BoletaCalificaciones.java            (Producto concreto)
│   │   │   ├── CredencialEstudiantil.java           (Producto concreto)
│   │   │   ├── CreadorDocumento.java                (Creador abstracto + método fábrica)
│   │   │   ├── CreadorConstanciaEstudios.java       (Creador concreto)
│   │   │   ├── CreadorBoletaCalificaciones.java     (Creador concreto)
│   │   │   └── CreadorCredencialEstudiantil.java    (Creador concreto)
│   │   └── aplicacion/
│   │       └── AplicacionDemo.java                  (Cliente: demuestra ambos casos de uso)
│   └── test/java/edu/plataforma/factorymethod/
│       └── PruebasFactoryMethod.java                (18 pruebas automáticas, sin dependencias)
├── docs/
│   ├── patron-factory-method.md       ← definición conceptual del patrón
│   ├── casos-de-uso.md                ← descripción de ambos casos de uso y trazabilidad con pruebas
│   ├── flujo-agentico.md              ← explicación del flujo agéntico
│   ├── infografia-factory-method.svg  ← infografía del patrón (vectorial)
│   ├── infografia-factory-method.png  ← infografía del patrón (imagen)
│   └── uml/
│       ├── diagramas-uml.md           ← clases, secuencia y casos de uso (Mermaid, se ven en GitHub)
│       ├── clases-notificaciones.puml
│       ├── clases-documentos.puml
│       ├── secuencia-notificar.puml
│       └── casos-de-uso.puml
└── salida/                            ← se genera al ejecutar (clases, resultados, documentos, informe)
```

## Cómo se aplica el patrón

| Rol del patrón | Notificaciones | Documentos |
|---|---|---|
| Producto | `Notificacion` | `DocumentoAcademico` |
| Productos concretos | `NotificacionCorreo`, `NotificacionSms`, `NotificacionPush` | `ConstanciaEstudios`, `BoletaCalificaciones`, `CredencialEstudiantil` |
| Creador | `CreadorNotificacion` | `CreadorDocumento` |
| **Método fábrica** | `crearNotificacion()` | `crearDocumento()` |
| Creadores concretos | `CreadorNotificacionCorreo`, `…Sms`, `…Push` | `CreadorConstanciaEstudios`, `…BoletaCalificaciones`, `…CredencialEstudiantil` |

Ejemplo de uso:

```java
CreadorNotificacion creador = new CreadorNotificacionSms();      // el cliente solo elige el creador
String comprobante = creador.notificar("7711234567", "Inscripción confirmada");
// El creador llama a crearNotificacion() y la subclase decide que el producto es NotificacionSms.
```

Más detalle: [`docs/patron-factory-method.md`](docs/patron-factory-method.md) y la
[infografía](docs/infografia-factory-method.png).

## Documentación

| Documento | Contenido |
|---|---|
| [`docs/patron-factory-method.md`](docs/patron-factory-method.md) | Definición, problema, estructura, ventajas y desventajas |
| [`docs/casos-de-uso.md`](docs/casos-de-uso.md) | Actores, flujos, reglas de negocio y trazabilidad con las pruebas |
| [`docs/uml/diagramas-uml.md`](docs/uml/diagramas-uml.md) | Diagramas UML de clases, secuencia y casos de uso |
| [`docs/flujo-agentico.md`](docs/flujo-agentico.md) | Etapas ("agentes") del flujo automatizado |
| [`docs/infografia-factory-method.png`](docs/infografia-factory-method.png) | Infografía conceptual del patrón |

## Pruebas

`PruebasFactoryMethod` ejecuta 18 pruebas: tipo de producto fabricado por cada creador, validaciones
de destinatario, límite de 160 caracteres del SMS, bitácora inmutable, uso polimórfico, contenido
de cada documento, promedio de la boleta, guardado en disco y validación del estudiante.
Resultado esperado: `Resumen: 18 pruebas, 18 correctas, 0 fallidas.`

## Cómo extender el proyecto

Gracias al patrón, agregar un tipo nuevo **no modifica ninguna clase existente**.

**Ejemplo: nuevo canal de notificación WhatsApp**

1. Crear `NotificacionWhatsapp extends NotificacionBase` (validar teléfono y definir `entregar`).
2. Crear `CreadorNotificacionWhatsapp extends CreadorNotificacion` con
   `crearNotificacion() { return new NotificacionWhatsapp(); }`.
3. Agregar sus pruebas en `PruebasFactoryMethod` y ejecutar `bash scripts/flujo_agentico.sh`.

**Ejemplo: nuevo documento «Carta de buena conducta»** — mismo procedimiento con
`DocumentoAcademico` y `CreadorDocumento`.

## Subir el proyecto al repositorio

```bash
git init
git add .
git commit -m "Factory Method: notificaciones y documentos académicos"
git branch -M main
git remote add origin <URL-DE-TU-REPOSITORIO>
git push -u origin main
```
