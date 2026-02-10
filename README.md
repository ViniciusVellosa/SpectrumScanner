# 🌈 SpectrumScanner

![Status do Projeto](https://img.shields.io/badge/Status-Concluído-brightgreen)
![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-red?logo=opencv&logoColor=white)

> **Sistema de detecção e segmentação de cores em tempo real via Webcam.**

O **SpectrumScanner** é uma aplicação de Visão Computacional desenvolvida como trabalho final para o curso de Python do SENAI. O sistema captura o feed de vídeo, processa a imagem quadro a quadro e permite ao usuário alternar dinamicamente entre diferentes filtros de cor utilizando atalhos de teclado.

---

## 📸 Demonstração

## ✨ Funcionalidades
* **Detecção em Tempo Real:** Processamento imediato do feed da webcam.
* **Filtros Dinâmicos:** Alternância instantânea entre cores (Vermelho, Azul, Verde, etc.) sem reiniciar o programa.
* **Máscara Binária:** Visualização da segmentação da cor escolhida.
* **Feedback Visual:** Contornos desenhados sobre os objetos detectados.

## 🛠️ Tecnologias Utilizadas
O projeto foi construído utilizando as seguintes bibliotecas:
* **[Python 3.12](https://www.python.org/)** - Linguagem base.
* **[OpenCV](https://opencv.org/)** (`cv2`) - Manipulação de imagem e visão computacional.
* **[NumPy](https://numpy.org/)** - Operações matemáticas e manipulação de arrays/matrizes.
* **[Pygame](https://www.pygame.org/)** - Gerenciamento de interface e captura de eventos do teclado.

## 📂 Estrutura do Projeto
```text
SpectrumScanner/
├── SpectrumScanner.ipynb      # Código Fonte Principal (Versão Final)
├── trabalho final - v1.ipynb  # Versão de testes/prototipagem
└── README.md                  # Documentação do projeto
```

## 🚀 Como Executar
* **Pré-requisitos:**
* Certifique-se de ter o Python instalado.
* Em seguida, instale as dependências:
```bash
pip install opencv-python numpy pygame
```
### Rodando a Aplicação
Como o projeto está em um Jupyter Notebook (`.ipynb`), você precisará do **Jupyter** ou do **VS Code** com a extensão de Python instalada.

1. Clone este repositório:
```bash
git clone [https://github.com/ViniciusVellosa/SpectrumScanner.git](https://github.com/ViniciusVellosa/SpectrumScanner.git)
```
2. Abra o arquivo `SpectrumScanner.ipynb`.
3. Execute todas as células do notebook.
4. A janela da câmera abrirá automaticamente.

## 🎮 Controles
Utilize o teclado para interagir com a aplicação:

| Tecla | Ação / Filtro |
| :---: | :--- |
| **R** | 🔴 Detectar Vermelho |
| **B** | 🔵 Detectar Azul |
| **Y** | 🟡 Detectar Amarelo |
| **G** | 🟢 Detectar Verde |
| **P** | 🟣 Detectar Roxo |
| **O** | 🟠 Detectar Laranja |
| **D** | ⚫ Desativar Filtro (Normal) |
| **Q** | ❌ Encerrar Programa |

## 👥 Autores
* **Vinicius Gussoni Vellosa**
* **Eduardo da Cruz Barbosa**
* **Professor Orientador:** Bruno Tomaz

---
*Desenvolvido para fins acadêmicos - SENAI 2023*
