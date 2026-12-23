# SOC Home Lab con Wazuh

## Objetivo
Laboratorio para practicar detección, triaje e investigación
de incidentes como analista SOC L1.

## Tecnologías
Wazuh 4.14, Ubuntu Server, Kali Linux, VirtualBox, Apache, MITRE ATT&CK

## Casos investigados
| ID | Incidente | MITRE | Informe |
|---|---|---|---|
| INC-001 | Fuerza bruta SSH | T1110.001 | [Ver](Incidentes/INC-001-fuerza-bruta-ssh.pdf) |
| INC-002 | Usuario con privilegios | T1136.001 | [Ver](Incidentes/INC-002-usuario-sospechoso.pdf) |
| INC-003 | Manipulación de archivos (FIM) | T1565.001 | [Ver](Incidentes/INC-003-manipulacion-archivos.pdf) |
| INC-004 | SQL Injection | T1190 | [Ver](Incidentes/INC-004-sql-injection.pdf) |

## Qué aprendí
- A diferenciar señal de ruido en un SIEM con cientos de eventos.
- Que no todas las técnicas de ataque se detectan con las reglas por defecto (XSS y path traversal no fueron detectados en INC-004).
- A mapear hallazgos a MITRE ATT&CK y a marcos de cumplimiento (PCI DSS, NIST).
- A decidir cuándo un incidente debe escalarse a L2.