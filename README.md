<div align="center" class="text-center">
  <h1>42-Leaffliction</h1>
  
  <img alt="last-commit" src="https://img.shields.io/github/last-commit/socallmebertille/42-Leaffliction?style=flat&amp;logo=git&amp;logoColor=white&amp;color=0080ff" class="inline-block mx-1" style="margin: 0px 2px;">
  <img alt="repo-top-language" src="https://img.shields.io/github/languages/top/socallmebertille/42-Leaffliction?style=flat&amp;color=0080ff" class="inline-block mx-1" style="margin: 0px 2px;">
  <img alt="repo-language-count" src="https://img.shields.io/github/languages/count/socallmebertille/42-Leaffliction?style=flat&amp;color=0080ff" class="inline-block mx-1" style="margin: 0px 2px;">
  <p><em>Built with the tools and technologies:</em></p>
  <img alt="Markdown" src="https://img.shields.io/badge/Markdown-000000.svg?style=flat&amp;logo=Markdown&amp;logoColor=white" class="inline-block mx-1" style="margin: 0px 2px;">
  <img alt="GNU%20Bash" src="https://img.shields.io/badge/GNU%20Bash-4EAA25.svg?style=flat&amp;logo=GNU-Bash&amp;logoColor=white" class="inline-block mx-1" style="margin: 0px 2px;">
  <img alt="Python" src="https://img.shields.io/badge/python-2496ED.svg?style=flat&amp;logo=python&amp;logoColor=white" class="inline-block mx-1" style="margin: 0px 2px;">
</div>

<h2>Table of Contents</h2>
<ul class="list-disc pl-4 my-0">
  <li class="my-0"><a href="#overview">Overview</a></li>
  <ul class="list-disc pl-4 my-0">
    <li class="my-0"><a href="#project-installation">Project installation</a></li>
    <li class="my-0"><a href="#few-python-notions">Few Python notions</a></li>
    <li class="my-0"><a href="#computer-vision">Computer vision</a></li>
  </ul>
  <li class="my-0"><a href="#project">Project</a>
  <ul class="list-disc pl-4 my-0">
    <li class="my-0"><a href="#architecture">Architecture</a></li>
    <li class="my-0"><a href="#usage">Usage</a></li>
    <li class="my-0"><a href="#"></a></li>
    <li class="my-0"><a href="#models-and-results">Models and results</a></li>
  </ul>
  </li>
</ul>

<h2>Overview</h2>
<h3>Project installation</h3>

```bash
uv venv                                         # creation
source .venv/bin/activate                       # activation

uv pip install -r requirements.txt              # installation of dependencies (-r : read requirements from file)
```

<h3>Few Python notions</h3>

<h3>Computer vision</h3>

<h2>Project</h2>
<h3>Architecture</h3>

```bash
leaffliction/
├── Augmentation.py
├── Distribution.py
├── images/                         # Datasets
│   ├── Apple_Black_rot/
│   ├── Apple_healthy/
│   ├── Apple_rust/
│   ├── Apple_scab/
│   ├── Grape_Black_rot/
│   ├── Grape_Esca/
│   ├── Grape_healthy/
│   └── Grape_spot/
├── predict.py
├── train.py
└── Transformation.py
```

<h3>Usage</h3>

```bash
usage: train.py [-h]

Leaffliction

options:
  -h, --help          show this help message and exit
```

<h3></h3>

<h3>Models and results</h3>
