# Contributing Guidelines

> Bilingual guide for contributors. ES first, EN below.

---

## 🇪🇸 Español

### Bienvenido

Gracias por tu interés en mejorar este repositorio. Las contribuciones de
la comunidad son lo que mantiene viva la documentación técnica útil.

### Tipos de contribución que valoramos

| Tipo | Descripción |
|---|---|
| 🐛 **Bug reports** | Procedimientos que no funcionan en tu entorno |
| 📝 **Correcciones** | Errores de tipeo, comandos obsoletos, enlaces rotos |
| 🆕 **Nuevas guías** | Procedimientos para hardware o software no cubierto |
| 🌍 **Traducciones** | Ampliación a otros idiomas (francés, alemán, italiano...) |
| 🔄 **Validaciones** | Confirmación de que un procedimiento funciona en tu entorno |
| 📊 **Datos comparativos** | Benchmarks, configuraciones alternativas testeadas |

### Cómo contribuir

#### Para correcciones pequeñas (typos, comandos, enlaces)

1. Haz fork del repositorio
2. Edita el archivo directamente en GitHub o localmente
3. Crea un Pull Request con descripción breve
4. Esperamos respuesta en menos de 7 días

#### Para nuevas guías

1. Abre primero un **Issue** describiendo lo que propones
2. Esperamos discusión sobre alcance y enfoque
3. Una vez acordado, haz fork y submit del PR
4. Sigue el formato de las guías existentes (ver "Estilo" abajo)

#### Para reportar un bug en un procedimiento

1. Abre un **Issue** usando la plantilla "Bug report"
2. Incluye:
   - Tu hardware exacto (CPU, GPU, motherboard, RAM)
   - Versión del hipervisor (ESXi build, Proxmox version)
   - Versión del software relevante (ROCm, CUDA, kernel)
   - Pasos exactos que seguiste
   - Resultado esperado vs resultado obtenido
   - Logs relevantes (sanitizados)

### Estilo y convenciones

#### Formato de guías

Todas las guías siguen esta estructura:

```markdown
# Título de la guía
## Subtítulo descriptivo

> **Status note: cuándo se operó esta configuración y estado actual**

[Badges]

---

## Overview / Resumen
## Prerequisites / Requisitos previos
## Procedure / Procedimiento
## Verification / Verificación
## Common Issues / Problemas comunes
## Disclaimer

---

**Authored by:** TOWIN-IA Technical Team
**Maintained by:** TYBSI SL · Zamora, Spain
**License:** Apache-2.0
```

#### Sanitización obligatoria

Antes de hacer commit, verifica que el contenido NO incluya:

- ❌ IPs internas reales
- ❌ MAC addresses reales
- ❌ Claves criptográficas (SSH, WireGuard, certificados, tokens)
- ❌ Hostnames específicos de tu organización
- ❌ Nombres de personas (sustituir por roles genéricos)
- ❌ Credenciales literales (sustituir por placeholders como `<credential>`)

#### Idioma

- **Inglés** es el idioma técnico principal del repositorio
- **Español** se acepta para documentos derivados o de contexto
- Las traducciones se ubican en subcarpetas (`guides/.../es/`, `guides/.../fr/`)

### Código de conducta

- Trato respetuoso entre contribuidores
- Discusiones técnicas sobre méritos del contenido, no sobre personas
- Reconocimiento del trabajo previo cuando se mejora una guía existente
- No tolerancia con comportamientos discriminatorios o acoso

### Atribución

Tu contribución será reconocida en:
- El historial de commits del repositorio (Git)
- La sección de Acknowledgments del README cuando aplique
- Cualquier guía que crees nueva (te listamos como co-author si tu PR es
  significativo)

### Licencia de las contribuciones

Al enviar un Pull Request, aceptas que tu contribución se publique bajo
la licencia **Apache-2.0** del repositorio. No requerimos firma de CLA
formal — el acto de hacer PR es suficiente.

---

## 🇬🇧 English

### Welcome

Thank you for your interest in improving this repository. Community
contributions are what keep useful technical documentation alive.

### Types of contribution we value

| Type | Description |
|---|---|
| 🐛 **Bug reports** | Procedures that do not work in your environment |
| 📝 **Corrections** | Typos, outdated commands, broken links |
| 🆕 **New guides** | Procedures for hardware or software not covered |
| 🌍 **Translations** | Expansion to other languages (French, German, Italian...) |
| 🔄 **Validations** | Confirmation that a procedure works in your environment |
| 📊 **Comparative data** | Benchmarks, tested alternative configurations |

### How to contribute

#### For small corrections (typos, commands, links)

1. Fork the repository
2. Edit the file directly in GitHub or locally
3. Open a Pull Request with a brief description
4. We aim to respond within 7 days

#### For new guides

1. Open an **Issue** first describing what you propose
2. Discussion happens around scope and approach
3. Once agreed, fork and submit a PR
4. Follow the format of existing guides (see "Style" below)

#### For reporting a bug in a procedure

1. Open an **Issue** using the "Bug report" template
2. Include:
   - Your exact hardware (CPU, GPU, motherboard, RAM)
   - Hypervisor version (ESXi build, Proxmox version)
   - Relevant software versions (ROCm, CUDA, kernel)
   - Exact steps you followed
   - Expected vs obtained result
   - Relevant logs (sanitized)

### Style and conventions

#### Guide format

All guides follow this structure:

```markdown
# Guide title
## Descriptive subtitle

> **Status note: when this configuration was operated and current status**

[Badges]

---

## Overview
## Prerequisites
## Procedure
## Verification
## Common Issues
## Disclaimer

---

**Authored by:** TOWIN-IA Technical Team
**Maintained by:** TYBSI SL · Zamora, Spain
**License:** Apache-2.0
```

#### Mandatory sanitization

Before committing, verify content does NOT include:

- ❌ Real internal IPs
- ❌ Real MAC addresses
- ❌ Cryptographic keys (SSH, WireGuard, certificates, tokens)
- ❌ Organization-specific hostnames
- ❌ Personal names (substitute with generic roles)
- ❌ Literal credentials (substitute with placeholders like `<credential>`)

#### Language

- **English** is the main technical language of the repository
- **Spanish** is accepted for derivative or context documents
- Translations go in subfolders (`guides/.../es/`, `guides/.../fr/`)

### Code of conduct

- Respectful treatment between contributors
- Technical discussions on the merits of content, not people
- Acknowledgment of prior work when improving an existing guide
- Zero tolerance for discriminatory behavior or harassment

### Attribution

Your contribution will be acknowledged in:
- The repository commit history (Git)
- The README Acknowledgments section when applicable
- Any new guide you create (we list you as co-author for significant PRs)

### License of contributions

By submitting a Pull Request, you agree that your contribution is
published under the **Apache-2.0** license of the repository. We do not
require a formal CLA — the act of submitting a PR is sufficient.

---

## Contact

For questions that do not fit Issues:

- 🌐 [towinia.es](https://towinia.es)
- ✉️ onpremise@towinia.es

---

**TOWIN-IA Technical Team · TYBSI SL · Zamora, Spain · License Apache-2.0**
