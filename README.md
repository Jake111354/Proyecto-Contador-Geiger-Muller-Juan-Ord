# Proyecto 1. Simulación de un contador Geiger--Müller

**Área:** Detectores de partículas — **Nivel:** I--II

Simulación evento a evento de un contador Geiger–Müller: estadística de Poisson, incertidumbre frente al tiempo de adquisición, tiempo muerto, eficiencia, intervalos exactos, validación temporal, fuente decreciente, trenes de pulsos, pulso exponencial idealizado, fondo y comparación Monte Carlo de captura en tres gases y transmisión térmica en diez materiales de pared.

La interfaz interactiva está implementada en `src/captura_gas.py` y se inicia con `python contador_he3_tkinter.py`. Admite He-3, BF₃ natural y N₂ natural, además de geometrías cilíndrica, esférica y de bloque. La geometría solo representa el gas activo; no incluye transporte en blindajes. Para N₂ se usa 3,80 b por molécula, a partir de 1,90 b por átomo de N natural a 2200 m/s según [NIST NCNR](https://www.ncnr.nist.gov/resources/n-lengths/list.html).

La pared opcional se aproxima como un elemento puro homogéneo y solo modela absorción térmica rectilínea, $T=\exp(-\Sigma_a x)$; omite dispersión y no representa una aleación ni un transporte neutrónico completo. Se aplica únicamente a 0,0253 eV; fuera de esa energía no se estima atenuación de pared.

| Material | Masa molar (g/mol) | Densidad (g/cm³) | Absorción térmica (b) |
|---|---:|---:|---:|
| Aluminio (Al) | 26,9815384 | 2,699 | 0,231 |
| Titanio (Ti) | 47,867 | 4,540 | 6,09 |
| Cromo (Cr) | 51,9961 | 7,180 | 3,05 |
| Hierro (Fe) | 55,845 | 7,874 | 2,56 |
| Níquel (Ni) | 58,6934 | 8,902 | 4,49 |
| Cobre (Cu) | 63,546 | 8,960 | 3,78 |
| Zinc (Zn) | 65,38 | 7,133 | 1,11 |
| Circonio (Zr) | 91,224 | 6,506 | 0,185 |
| Tungsteno (W) | 183,84 | 19,30 | 18,3 |
| Plomo (Pb) | 207,2 | 11,35 | 0,171 |

Fuentes: [NIST NCNR, secciones de absorción a 2200 m/s](https://www.ncnr.nist.gov/resources/n-lengths/list.html); [NIST XCOM, densidades elementales](https://physics.nist.gov/PhysRefData/XrayMassCoef/tab1.html); [NIST PML, masas atómicas](https://www.nist.gov/pml/atomic-weights-and-isotopic-compositions-relative-atomic-masses).

## Ejecución

```bash
python3 src/simulacion.py   # datos simulados (datos/) y análisis (resultados/)
python3 src/graficas.py     # figuras (figuras/*.png, *.pdf)
python3 src/informe.py      # informe/informe.pdf, informe/presentacion.pdf y este README
```

Requiere Python 3 con NumPy, SciPy, Pandas y Matplotlib, y LaTeX (latexmk) para los PDF.
Los módulos comunes están en `../../comun/`. Las semillas están en `datos/parametros.json`.

## Resultados principales

- Conteos de Poisson verificados con χ² (p = 0.05–0.66); índice de dispersión 1 dentro del error.
- σ_R/R ∝ t^-0.501 (teoría −0,5); 1 % requiere 400 s con R = 25 s⁻¹.
- Tiempo muerto τ = 100 µs: fórmulas reproducidas; varianza reducida a (1 − mτ)².
- Fondo: fracción óptima de tiempo en la fuente 0.786 (simulada 0.775).
- Eficiencia: la tasa observada sigue εR; Garwood se compara con N ± √N para medias desde 0,25 hasta 50.
- Validación temporal: KS p = 0.731; se calculan además correlación lag-1 y χ² por bloques.
- Fuente decreciente: semivida 60 s; tren de pulsos de amplitud fija (no mide energía).
- Cobertura de N/t ± √N/t: 68.9 % (±1σ), 95.5 % (±2σ).

## Archivos

| Archivo | Tamaño |
|---|---|
| `datos/cuentas_por_intervalo.csv` | 251.1 kB |
| `datos/medidas_60s.csv` | 4.4 kB |
| `datos/parametros.json` | 1.5 kB |
| `datos/tren_pulsos.csv` | 657.6 kB |
| `src/captura_gas.py` | 51.7 kB |
| `src/graficas.py` | 14.7 kB |
| `src/informe.py` | 47.4 kB |
| `src/modelo.py` | 9.1 kB |
| `src/simulacion.py` | 13.4 kB |
| `resultados/cobertura_poisson.csv` | 0.7 kB |
| `resultados/comparacion_gases_materiales.csv` | 1.1 kB |
| `resultados/eficiencia_deteccion.csv` | 0.2 kB |
| `resultados/estadistica_intervalos.csv` | 0.6 kB |
| `resultados/estimacion_tiempo_muerto.csv` | 0.8 kB |
| `resultados/fondo_reparto_tiempo.csv` | 1.2 kB |
| `resultados/fuente_decaimiento.csv` | 0.6 kB |
| `resultados/incertidumbre_vs_tiempo.csv` | 0.6 kB |
| `resultados/resumen.json` | 3.8 kB |
| `resultados/tiempo_muerto.csv` | 1.4 kB |
| `resultados/validacion_intervalos_poisson.csv` | 1.4 kB |
| `resultados/validacion_poisson.csv` | 0.7 kB |
| `resultados/validacion_proceso_poisson.json` | 0.5 kB |
| `figuras/fig01_histogramas_cuentas.pdf` | 38.5 kB |
| `figuras/fig01_histogramas_cuentas.png` | 240.2 kB |
| `figuras/fig02_incertidumbre_tiempo.pdf` | 32.1 kB |
| `figuras/fig02_incertidumbre_tiempo.png` | 80.9 kB |
| `figuras/fig03_tiempo_muerto.pdf` | 31.1 kB |
| `figuras/fig03_tiempo_muerto.png` | 124.8 kB |
| `figuras/fig04_fondo_reparto.pdf` | 19.2 kB |
| `figuras/fig04_fondo_reparto.png` | 66.0 kB |
| `figuras/fig05_medidas_individuales.pdf` | 23.8 kB |
| `figuras/fig05_medidas_individuales.png` | 46.5 kB |
| `figuras/fig06_eficiencia.pdf` | 19.6 kB |
| `figuras/fig06_eficiencia.png` | 53.8 kB |
| `figuras/fig07_estimacion_tiempo_muerto.pdf` | 19.2 kB |
| `figuras/fig07_estimacion_tiempo_muerto.png` | 83.0 kB |
| `figuras/fig08_cobertura_poisson.pdf` | 20.6 kB |
| `figuras/fig08_cobertura_poisson.png` | 56.4 kB |
| `figuras/fig09_validacion_poisson.pdf` | 22.9 kB |
| `figuras/fig09_validacion_poisson.png` | 90.6 kB |
| `figuras/fig10_fuente_decaimiento.pdf` | 15.2 kB |
| `figuras/fig10_fuente_decaimiento.png` | 60.3 kB |
| `figuras/fig11_tren_pulsos.pdf` | 19.2 kB |
| `figuras/fig11_tren_pulsos.png` | 68.8 kB |
| `figuras/fig12_pulso_exponencial.pdf` | 21.2 kB |
| `figuras/fig12_pulso_exponencial.png` | 50.7 kB |
| `figuras/fig13_comparacion_gases_materiales.pdf` | 24.4 kB |
| `figuras/fig13_comparacion_gases_materiales.png` | 138.3 kB |
| `informe/informe.pdf` | informe científico |
| `informe/presentacion.pdf` | presentación final |
