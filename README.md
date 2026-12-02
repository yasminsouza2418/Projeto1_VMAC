# Projeto1_VMAC
Calibração de câmera e visão estéreo/SfM

Tópicos Especiais em Eletrônica (VMAC)

Calibração de uma câmera de celular com o método de Zhang e reconstrução 3D, a partir de duas vistas, de um pôster plano, com avaliação contra medidas feitas com régua.

## Arquivos
- `MnPj1.ipynb`: notebook com todo o código (calibração, auditoria, reconstrução e avaliação).
- `dados_mnpj1.zip`: fotos de calibração (`calib/`) e da cena (`cena/`).

## Como rodar
1. Abra o notebook no Google Colab.
2. Execute todas as células, na ordem.
3. Quando a primeira célula pedir, envie o arquivo `dados_mnpj1.zip`.

## Ambiente
Python 3.13, OpenCV 5.0.0, NumPy e Matplotlib (já disponíveis no Colab).
