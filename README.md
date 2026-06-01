# Sistema de Gestión de Pedidos – Validación Arquitectónica con ArchUnit y ADR

## Información General

**Asignatura:** Patrones de Diseño
**Actividad:** Post-Contenido 2 – Unidad 12
**Proyecto:** Validación Arquitectónica con ArchUnit y ADR
**Tecnologías:** Java 17, Spring Boot 3, Maven, JUnit 5, ArchUnit 1.2.1, GitHub Actions, SonarQube

---

# Objetivo

Implementar reglas de validación arquitectónica utilizando ArchUnit sobre el sistema de gestión de pedidos desarrollado en el Post-Contenido 1, documentar las decisiones arquitectónicas mediante Architecture Decision Records (ADR) y automatizar su verificación mediante GitHub Actions.

---

# Arquitectura del Proyecto

```text
src/main/java/com/empresa/pedidos

├── dominio
│   ├── Pedido
│   ├── TipoPedido
│   ├── EstadoPedido
│   └── puertos
│       ├── RepositorioPedidos
│       ├── ProcesadorPedido
│       └── ServicioNotificacion
│
├── aplicacion
│   └── ServicioPedidos
│
├── adaptadores
│   ├── procesadores
│   ├── factory
│   ├── facade
│   └── rest
│
└── infraestructura
    ├── persistencia
    └── notificaciones
```

La arquitectura sigue el estilo Hexagonal (Ports and Adapters), donde el dominio permanece independiente de frameworks y detalles de infraestructura.

---

# Dependencia ArchUnit

Se agregó la siguiente dependencia en el archivo pom.xml:

```xml
<dependency>
    <groupId>com.tngtech.archunit</groupId>
    <artifactId>archunit-junit5</artifactId>
    <version>1.2.1</version>
    <scope>test</scope>
</dependency>
```

---

# Validación Arquitectónica

La arquitectura se protege mediante reglas ejecutables de ArchUnit.

## Regla 1 – Dominio Aislado

### Objetivo

Garantizar que el dominio no dependa de infraestructura ni adaptadores.

### Implementación

```java
@ArchTest
static final ArchRule dominioAislado =
    noClasses()
        .that()
        .resideInAPackage("..dominio..")
        .should()
        .dependOnClassesThat()
        .resideInAnyPackage(
            "..infraestructura..",
            "..adaptadores..",
            "javax.persistence..",
            "org.springframework.mail..");
```

### Beneficio

Mantiene el dominio independiente de frameworks externos.

---

## Regla 2 – Controladores Solo Acceden a la Facade

### Objetivo

Evitar que los controladores accedan directamente a infraestructura o servicios internos.

### Implementación

```java
@ArchTest
static final ArchRule controladorSoloFacade =
    classes()
        .that()
        .resideInAPackage("..adaptadores.rest..")
        .should()
        .onlyAccessClassesThat()
        .resideInAnyPackage(
            "..adaptadores.facade..",
            "..dominio..",
            "org.springframework.web..",
            "java..");
```

### Beneficio

Reduce el acoplamiento y centraliza la lógica en la fachada.

---

## Regla 3 – Los Puertos Son Interfaces

### Objetivo

Garantizar que los contratos del dominio se definan mediante interfaces.

### Implementación

```java
@ArchTest
static final ArchRule puertosComoInterfaces =
    classes()
        .that()
        .resideInAPackage("..dominio.puertos..")
        .should()
        .beInterfaces();
```

### Beneficio

Favorece la inversión de dependencias y el desacoplamiento.

---

## Regla 4 – Procesadores Implementan el Puerto

### Objetivo

Verificar que todas las estrategias implementen el contrato ProcesadorPedido.

### Implementación

```java
@ArchTest
static final ArchRule procesadoresImplementanPuerto =
    classes()
        .that()
        .resideInAPackage("..adaptadores.procesadores..")
        .should()
        .implement(ProcesadorPedido.class);
```

### Beneficio

Garantiza consistencia en el patrón Strategy.

---

## Regla 5 – Infraestructura No Accede a REST

### Objetivo

Impedir dependencias inversas desde infraestructura hacia controladores.

### Implementación

```java
@ArchTest
static final ArchRule infraNoAccedeRest =
    noClasses()
        .that()
        .resideInAPackage("..infraestructura..")
        .should()
        .accessClassesThat()
        .resideInAPackage("..adaptadores.rest..");
```

### Beneficio

Preserva la dirección correcta de dependencias.

---

# Ejecución de las Reglas

Ejecutar únicamente las pruebas arquitectónicas:

```bash
mvn test -Dtest=ReglasArquitectura
```

Resultado esperado:

```text
Tests run: 5
Failures: 0
Errors: 0
Skipped: 0
```

---

# Integración Continua con GitHub Actions

Archivo:

```text
.github/workflows/arquitectura.yml
```

Contenido:

```yaml
name: Validacion Arquitectonica

on:
  push:
    branches:
      - main
      - develop

  pull_request:
    branches:
      - main

jobs:
  arquitectura:

    runs-on: ubuntu-latest

    steps:

      - uses: actions/checkout@v4

      - name: Configurar Java 17
        uses: actions/setup-java@v4
        with:
          java-version: 17
          distribution: temurin

      - name: Cache Maven
        uses: actions/cache@v3
        with:
          path: ~/.m2
          key: ${{ runner.os }}-maven-${{ hashFiles('**/pom.xml') }}

      - name: Ejecutar reglas ArchUnit
        run: mvn test -Dtest=ReglasArquitectura --no-transfer-progress

      - name: Ejecutar suite completa
        run: mvn verify --no-transfer-progress
```

---

# Prueba de Violación Arquitectónica

Se realizó una prueba controlada introduciendo una dependencia indebida desde el dominio hacia infraestructura.

## Resultado

Pipeline fallido:

```text
Architecture Violation

Rule dominioAislado was violated
```

Posteriormente se eliminó la dependencia y el pipeline volvió a ejecutarse correctamente.

---

# ADRs Implementados

La carpeta docs/adr contiene tres decisiones arquitectónicas:

```text
docs/
└── adr
    ├── ADR-001.md
    ├── ADR-002.md
    └── ADR-003.md
```

---

## ADR-001

Arquitectura Hexagonal para aislar el dominio.

### Motivación

Mantener el dominio independiente de Spring y JPA.

### Resultado

Mayor facilidad para pruebas unitarias y reemplazo de infraestructura.

---

## ADR-002

Combinación Factory + Strategy para procesamiento de pedidos.

### Motivación

Eliminar condicionales y cumplir Open/Closed Principle.

### Resultado

Nuevos tipos de pedido pueden agregarse sin modificar código existente.

---

## ADR-003

Uso de Spring Events como implementación Observer.

### Motivación

Desacoplar la lógica de notificaciones.

### Resultado

Posibilidad de agregar nuevos canales sin modificar la fachada.

---

# Evidencia de GitHub Actions

## Pipeline Exitoso

Captura:

```text
capturas/pipeline-verde.png
```

Muestra:

* Build exitoso
* Reglas ArchUnit aprobadas
* Suite de pruebas aprobada

---

## Pipeline Fallido

Captura:

```text
capturas/pipeline-rojo.png
```

Muestra:

* Violación de arquitectura detectada
* Build detenido automáticamente

---

# Estructura Final del Proyecto

```text
README.md

docs/
└── adr/
    ├── ADR-001.md
    ├── ADR-002.md
    └── ADR-003.md

.github/
└── workflows/
    └── arquitectura.yml

src/
├── main/
└── test/
    └── ReglasArquitectura.java

capturas/
├── pipeline-verde.png
├── pipeline-rojo.png
└── archunit-tests.png
```

---

# Commits Realizados

```text
feat: implementar reglas de validación con ArchUnit

docs: agregar ADR-001 ADR-002 y ADR-003

test: introducir violación arquitectónica intencional

revert: corregir violación arquitectónica

ci: integrar ArchUnit en GitHub Actions
```

---

# Conclusiones

La incorporación de ArchUnit permitió convertir decisiones arquitectónicas en reglas verificables automáticamente. Gracias a GitHub Actions, cualquier violación de la arquitectura es detectada durante el proceso de integración continua. Complementariamente, los ADRs documentan el razonamiento detrás de las decisiones técnicas, facilitando el mantenimiento y la incorporación de nuevos desarrolladores al proyecto.
