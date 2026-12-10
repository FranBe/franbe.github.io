---
title: 👩🏼‍🏫 Pymol
summary: Software para visualización de estructuras moleculares
date: 2023-10-24
math: true
authors:
  - me
tags:
  - Bioinformática
  - Proteómica
  - Software
image:
  caption: 'Molecule structure in Pymol'
cover:
  image: "https://pymol.org/wp-content/uploads/sites/4/2026/12/alpha_fold_Q16548.png"
  position:
    x: 50
    y: 40
  overlay:
    enabled: true
    type: "gradient"
    opacity: 0.4
    gradient: "bottom"
  fade:
    enabled: true
    height: "80px"
  icon:
    name: "✨"
---


PyMol es un software de animación y visualización de estructuras moleculares, mantenido principalmente por la empresa [Schrodinger.](https://www.schrodinger.com/platform/products/pymol/)


## Descarga normal

Se puede realizar desde la web oficial https://pymol.org/#download



## Alternativa: pymol-open-source

Al ser un producto de una empresa privada, como en la mayoría de los casos, el software requiere licencia. Es posible pedir una licencia de uso estudiantil, sin embargo existe otra alternativa.

Desde la web oficial de PyMol se puede ver que el proyecto también tiene participación de la comunidad *open source*, por ende existe una versión del programa mantenida tanto por la empresa como por usuarios. Se puede ver este proyecto desde el [repositorio oficial](https://github.com/schrodinger/pymol-open-source). Desde allí se indican los pasos de instalación, se comparten ejemplos, configuración y otros detalles. Sin embargo, hay una forma simple de instalar el software, que se detallará a continuación.

### Conda

La instalación se puede hacer a través de [Conda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html), ya sea usando *Anaconda* o *miniconda*, o bien, como mi caso, usando *Miniforge*, que es la alternativa de la comunidad. Se pueden consultar los pasos para instalarlo [aquí](https://github.com/conda-forge/miniforge)


### Configuración

Creación del entorno virtual, con nombre *"pymol"*:

```bash
conda create -n pymol python=3.11
```

Activación del entorno:

```bash
conda activate pymol
```

### Instalación

Instalación del la librería y paquetes necesarios:

```bash
conda install conda-forge::pymol-open-source
```

El link oficial del paquete se puede ver desde la web oficial de [Anaconda](https://anaconda.org/channels/conda-forge/packages/pymol-open-source/overview)
### Ejecución 

Para abrir la interfaz gráfica, se puede hacer simplemente:

```bash
pymol
```

De otro modo, se puede usarlo desde la línea de comandos. Consultar la ayuda para más detalles:

```bash
pymol --help
```


