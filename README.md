 # SCA Automation Engine: DevSecOps Supply Chain Security

**Un motor de orquestación para el Análisis de Composición de Software (SCA), diseñado para la integración agnóstica en pipelines de CI/CD.**


El **SCA Automation Engine** es una solución de infraestructura como código que implementa controles de seguridad automatizados ("Security Quality Gates") en la cadena de suministro de software.

Utilizando **Trivy** (Aqua Security) como núcleo de detección, esta herramienta mitiga el riesgo de **Componentes Vulnerables y Desactualizados** (OWASP A06:2021) mediante el análisis estático de manifiestos de dependencias y contenedores, forzando la detención de despliegues (`Build Failure`) ante la detección de vulnerabilidades críticas.

##  Capacidades Técnicas

|Capacidad|Descripción Técnica|
|---|---|
|**Aprovisionamiento Efímero**|Detección automática del entorno y aprovisionamiento _just-in-time_ del binario de escaneo, optimizado para _runners_ de CI/CD volátiles.|
|**Filtrado de Ruido (Signal-to-Noise)**|Lógica de supresión de alertas de severidad baja/media. El motor solo reporta vulnerabilidades **CRITICAL** y **HIGH** accionables.|
|**Auditoría Estructurada**|Generación dual de artefactos: **JSON** (para ingestión en SIEM/Dashboards como DefectDojo) y **HTML** (para cumplimiento normativo).|
|**Integración de Quality Gate**|Gestión estricta de códigos de salida (`exit codes`). Retorna `1` ante hallazgos positivos, bloqueando la promoción de código inseguro.|

##  Arquitectura de Funcionamiento

El flujo de ejecución sigue el principio de **"Shift-Left Security"**:

1. **Inicialización:** Verificación de dependencias y descarga de la base de datos de vulnerabilidades (CVEs).
    
2. **Descubrimiento:** Identificación automática de vectores de ataque (`requirements.txt`, `package.json`, `Dockerfile`, `pom.xml`).
    
3. **Análisis:** Correlación de versiones de dependencias contra bases de datos de inteligencia de amenazas (NVD, Red Hat, GitHub Advisory).
    
4. **Decisión:** Evaluación de políticas de bloqueo basada en la severidad.
    

## 🛠️ Instalación y Despliegue Local

### Prerrequisitos del Entorno

- Sistema Operativo tipo Unix (Linux/MacOS) o WSL.
    
- Conectividad a Internet (para actualización de DB de vulnerabilidades).
    
- `curl` o `wget`.
    

### Ejecución Manual (Proof of Concept)

Para validar la postura de seguridad de un repositorio local:

```
# 1. Clonar el repositorio del motor
git clone [https://github.com/tu-usuario/devsecops-sca-scanner.git](https://github.com/tu-usuario/devsecops-sca-scanner.git)

# 2. Configurar permisos de ejecución
chmod +x devsecops-sca-scanner/scan-deps.sh

# 3. Ejecutar el análisis en el directorio objetivo
cd mi-proyecto-inseguro
../devsecops-sca-scanner/scan-deps.sh
```

##  Integración Continua (CI/CD Pipeline)

El motor está diseñado para ser invocado como un paso de bloqueo en flujos de trabajo modernos.

### GitHub Actions (Ejemplo de Producción)

Implementación de un **Job de Seguridad** que impide el _merge_ de Pull Requests con dependencias comprometidas.

```
name: DevSecOps Pipeline
on: [pull_request]

jobs:
  supply-chain-security:
    name: SCA Gate (Trivy Wrapper)
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Source Code
        uses: actions/checkout@v3

      - name: Ejecutar Motor SCA
        id: sca_scan
        # Ejecución remota directa para garantizar la última versión del motor
        run: |
          curl -sfL [https://raw.githubusercontent.com/tu-usuario/devsecops-sca-scanner/main/scan-deps.sh](https://raw.githubusercontent.com/tu-usuario/devsecops-sca-scanner/main/scan-deps.sh) | bash

      - name: Archivar Evidencia de Auditoría
        if: always() # Guarda el reporte incluso si el gate falla
        uses: actions/upload-artifact@v3
        with:
          name: sca-compliance-report
          path: reports/
```

##  Evidencia y Reportes (Artifacts)

El motor genera evidencia forense en el directorio `./reports` con _timestamps_ únicos para garantizar la trazabilidad.

### Ejemplo de Salida en Consola (Fallo de Gate)
```
[INFO] Iniciando escaneo de superficie de ataque: .
[INFO] Política de Bloqueo: CRITICAL, HIGH
...
Target: requirements.txt
---------------------------------------
Library     Vulnerability   Severity   Status
Django      CVE-2019-14234  CRITICAL   Fixed in 2.2.4
Requests    CVE-2018-18074  HIGH       Fixed in 2.20.0
---------------------------------------
[ERROR]  Auditoría SCA Fallida. Se detectaron vulnerabilidades críticas.
[INFO] Reporte JSON generado en: ./reports/sca_report_20231025.json
Process exited with code 1
```
![Salida de Consola](assets/images/tablaReports.png)

### Artefactos de Auditoría (JSON)

El sistema genera archivos JSON estructurados listos para ser consumidos por herramientas de visualización o SIEMs:

![Reporte JSON](assets/images/json.png)

##  Estructura del Proyecto

```
.
├── scan-deps.sh          # Motor lógico principal (Bash)
├── assets/               # Recursos estáticos y evidencia visual
├── scripts/  
├── .github/              # Definiciones de CI/CD internas
├── LICENSE               # Definición de propiedad intelectual (MIT)
└── README.md             # Documentación técnica
```

##  Licencia y Uso

Este proyecto se distribuye bajo la licencia **MIT**, permitiendo su uso libre en entornos comerciales y privados como componente de estrategias de defensa en profundidad.
