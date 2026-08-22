# 🕸️ Detecção de Comunidades

## 📌 Visão Geral

Este projeto implementa o algoritmo de **Label Propagation** para detecção de comunidades em grafos.

O algoritmo utiliza a propagação iterativa de rótulos entre vértices. Inicialmente, cada vértice recebe um rótulo próprio. A cada iteração, os vértices são visitados em uma ordem aleatória e atualizam seus rótulos de acordo com o rótulo mais frequente entre seus vizinhos.

---

## 🛠️ Tecnologias Utilizadas

- **Python 3**
- **NumPy** 
- **NetworkX** 
- **Matplotlib** 
- **Conda** 
- **Jupyter Notebook** 

---

## 📋 Pré-requisitos

Antes de começar, certifique-se de ter instalado:

- [Miniconda](https://docs.conda.io/en/latest/miniconda.html) ou [Anaconda](https://www.anaconda.com/download)

---

## 📥 Instalação

### 1. Clone o repositório

```bash
git clone https://github.com/MarinaWang11/DataScience.git
````

Entre na pasta do projeto:

```bash
cd DataScience
```

---

### 2. Crie o ambiente Conda

Crie um ambiente chamado `propagacao`:

```bash
conda create -n propagacao python=3.12
```

Ative o ambiente:

```bash
conda activate propagacao
```

---

### 3. Instale as dependências

Instale as bibliotecas necessárias:

```bash
conda install numpy matplotlib networkx jupyter ipykernel
```

Registre o ambiente como um kernel do Jupyter:

```bash
python -m ipykernel install --user --name propagacao --display-name "Python (propagacao)"
```

---

## ▶️ Execução

Com o ambiente ativado:

```bash
conda activate propagacao
```

Inicie o Jupyter Notebook:

```bash
jupyter notebook
```

Abra o arquivo:

```text
deteccaoComunidades.ipynb
```

No Jupyter, selecione o kernel:

```text
Python (propagacao)
```

Depois, execute as células do notebook.

---


## 📊 Resultados

### 1.  Redes Duas Comunidades

![alt text](image0.png)

O primeiro teste foi realizado sobre uma rede simples composta por 6 vértices e 6 arestas, estruturada em duas comunidades fracamente conectadas. O algoritmo convergiu após 2 iterações. Os rótulos finais foram [3, 3, 3, 4, 4, 4], indicando a identificação de duas comunidades distintas: os vértices 0, 1 e 2 receberam o rótulo 3, enquanto os vértices 3, 4 e 5 receberam o rótulo 4. A visualização confirma a separação das duas comunidades por meio das diferentes cores.

### 2.  Rede2

![alt text](image1.png)

O segundo teste foi realizado sobre uma rede com 7 vértices e 10 arestas. O algoritmo convergiu após 3 iterações. Os rótulos finais foram [0, 0, 0, 0, 6, 6, 6], resultando em duas comunidades: uma formada pelos vértices 0, 1, 2 e 3, e outra formada pelos vértices 4, 5 e 6. A representação gráfica evidencia a divisão entre os dois grupos, demonstrando que o algoritmo foi capaz de identificar a estrutura comunitária presente na rede.

### 3.  Zachary

![alt text](image2.png)

O terceiro teste utilizou o dataset Zachary, composto por 34 vértices e 77 arestas. Por apresentar uma estrutura consideravelmente maior que as redes anteriores, o experimento permite observar o comportamento do algoritmo em uma rede mais complexa. O Label Propagation convergiu após 5 iterações e identificou três grupos distintos de rótulos. O rótulo 6 foi atribuído a 12 vértices, o rótulo 1 a 5 vértices e o rótulo 23 a 17 vértices. A visualização permite observar esses grupos por meio das diferentes cores, evidenciando a formação de comunidades na rede.

---

## ⚠️ Dificuldades

Durante a implementação e execução dos testes, algumas dificuldades foram encontradas. Inicialmente, houve problemas relacionados à configuração do ambiente de execução, principalmente na instalação e reconhecimento das bibliotecas NumPy, NetworkX e Matplotlib pelo ambiente Conda utilizado no Jupyter Notebook. Foi necessário configurar corretamente o ambiente propagacao e selecionar o kernel correspondente para que as bibliotecas fossem reconhecidas.

Também foram encontrados problemas relacionados à leitura dos arquivos .csv. Apesar de os arquivos estarem na mesma pasta do projeto, o Jupyter Notebook inicialmente não conseguia localizá-los, sendo necessário verificar o diretório de execução utilizado pelo Python e ajustar o caminho dos arquivos.

Durante a implementação do algoritmo, também foram necessários alguns ajustes no código, principalmente relacionados à inicialização dos rótulos, à obtenção dos vizinhos a partir da matriz de adjacência e ao cálculo da moda dos rótulos dos vizinhos. Além disso, como o Label Propagation utiliza uma ordem aleatória de atualização dos vértices e escolhas aleatórias em situações de empate, os resultados podem variar entre diferentes execuções. Por esse motivo, foi necessário considerar a aleatoriedade do algoritmo durante a análise dos resultados.

Por fim, a principal dificuldade conceitual esteve relacionada à interpretação dos rótulos gerados. Os valores atribuídos aos vértices não representam comunidades com números fixos; portanto, o fato de uma comunidade receber o rótulo 3 em uma execução e 6 em outra não significa que o resultado seja diferente. A análise deve considerar quais vértices foram agrupados, e não apenas o valor numérico do rótulo.

---

## 👩‍💻 Autora

**Marina Wang**

*Universidade Federal de São João del-Rei (UFSJ)*

