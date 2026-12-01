# Modelagem Computacional de Difusão de Cloretos, Autocicatrização e Confiabilidade Estrutural

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Repositório do algoritmo computacional desenvolvido no âmbito da dissertação de mestrado:
> **"Previsão de vida útil e avaliação de ciclo de vida de concretos autocicatrizantes sob ataque de Cloretos"**  
> **Programa de Pós-Graduação em Engenharia Civil (PPGEC)**  
> **Universidade Federal do Espírito Santo (UFES)**  
> **Autor:** Nasa Soares Santana | **Orientadora:** Prof.ª Dr.ª Geilma Vieira (2026)

---

## 📌 Visão Geral

Este repositório disponibiliza os algoritmos computacionais em *Python* desenvolvidos para a previsão do período de iniciação da corrosão em estruturas marinhas de concreto armado:
1. **Modelagem Determinística 1D (MDF):** Solucionador da Segunda Lei de Fick via formulação implícita de Crank-Nicolson acoplada à variação térmica sazonal de Vitória/ES (INMET 1991–2020) e rampa linear de acúmulo superficial de cloretos *C*<sub>s</sub>(*t*);
2. **Validação Numérica:** Confronto automatizado com o software *Life-365* (v2.2.3), atingindo erro médio de apenas 2,47%;
3. **Análise de Sensibilidade Paramétrica:** Avaliação comparativa dos cenários C1 (35 mm / CAA III), C2 (45 mm / CAA III) e C3 (45 mm / CAA IV - zona de respingos de maré);
4. **Confiabilidade Estocástica (Monte Carlo):** Simulação de 100.000 realizações por cenário (1,5 milhão no total) com integração temporal por Duhamel para obtenção de *P*<sub>f</sub>(*t*) e corte normativo em *P*<sub>f,máx</sub> = 10% (β ≈ 1,3, *fib* Bulletin 34).

---

## 🧱 Concretos e Condições Experimentais (Santos, 2025)

* **REF:** Concreto referência (100% Cimento Portland CP V-ARI);
* **CV 50%:** Substituição de 50% de cimento por cinza volante (*m* = 0,60);
* **EAF 75%:** Substituição de 75% de cimento por escória de alto-forno (*m* = 0,60);
* **SA 10%:** Substituição de 10% de cimento por sílica ativa (*m* = 0,20);
* **AC 1%:** Incorporação de 1% de aditivo autocicatrizante cristalizante (*m* = 0,20).

Condições avaliadas:
* **F0:** Condição íntegra;
* **F1:** Fissuras de abertura entre 0,1 e 0,2 mm pós-cicatrização;
* **F2:** Fissuras de abertura entre 0,3 e 0,4 mm pós-cicatrização.

---

## 🚀 Como Executar

### Pré-requisitos
Instale as dependências necessárias via terminal:
```bash
pip install numpy scipy matplotlib
