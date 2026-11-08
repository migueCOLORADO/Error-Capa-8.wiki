# Presentación y estructura

Parte de [[Home]]. Fuente: README.md de main (leido 2026-11-07).

Parcial 3 de Sistemas Operativos SO2026B (valor: 25% de la nota), en equipo: Miguel Ángel Colorado Castaño y Sebastián Andrés Ibarra Prada. Tema: **seguridad de archivos mediante intervención en la capa del kernel y mapeo de memoria (`mmap`)**. Referencia base del profesor: [USOS/CapaKernel](https://github.com/evalenciEAFIT/SO2026B/tree/main/USOS/CapaKernel).

Este repositorio parte de una copia de Fear-Compresor (Parcial 2) como **base heredada**: el shell educativo `eafitOS`, el editor de texto por líneas y el compresor Huffman concurrente. Esa base se conserva en la página [[Base heredada|Base-Heredada]]. La implementación del Parcial 3 (Parte III) vive en [`mmapguard/`](https://github.com/migueCOLORADO/Error-Capa-8/tree/main/mmapguard): compila sin advertencias; cargamos la defensa con `sudo` en nuestro WSL2 y las pruebas con root dieron 64 PASS, 0 FAIL. La página [[4. Parte III|4.-Parte-III-Implementacion]] presenta lo medido.

## Estructura del repositorio

| Ruta | Contenido |
| --- | --- |
| `shell/` | Shell educativo `eafitOS`: categorías `datos`, `memoria`, `monitoreo`, `utilidades` y `editor` |
| `editor/` | Editor por líneas (`main.c`, `editor.c`, `lista.c`) y compresor (`huffman.c`, `hilos.c`, `huf_editor.c`), con su `Makefile` |
| `editor/tests/` | `run_tests.sh`, `run_tests_huf.sh` y el CLI de pruebas `huf_cli.c` |
| `editor/docs/` | `REPORTE_TECNICO.md`, `CONCURRENCIA.md`, `FORMATO_HUF.md` |
| `src/capturas/` | Evidencia gráfica de la Parte II (capturas de prompts en `src/capturas/3.1/`) |
| `src/docx/` | `Estrategia Parcial 3.pdf`, el PDF de la estrategia del equipo |

## Autores

**Miguel Ángel Colorado Castaño** ([@migueCOLORADO](https://github.com/migueCOLORADO)) <br>
**Sebastián Andrés Ibarra Prada** ([@saibarrap](https://github.com/saibarrap))

## Información del curso
**Curso:** Sistemas Operativos - SO2026B <br>
**Profesor:** Edison Valencia Díaz <br>
**Universidad:** Universidad EAFIT <br>
**Entrega:** Parcial 3, Seguridad de Archivos mediante Intervención en la Capa del Kernel y Mapeo de Memoria (mmap) <br>
**Ciclo:** 2026-2
