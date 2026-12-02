# Organização do Semestre CN

Repositório de Cálculo Numérico (UNIFESP, turma da tarde, Profa. Raquel Jahara Lobosco). Reúne as atividades feitas no semestre, na ordem em que foram feitas, cada uma com o link e uma explicação do que ela faz.

Autor: Luiz Ricardo Pereira Salles  
RA: 187569

## Índice rápido

| Ordem | Atividade | Tema | Onde está |
|-------|-----------|------|-----------|
| 1 | [Atividade Literatura Matemática](#atividade-literatura-matemática) | Ruggiero e Lopes, livro de Cálculo Numérico | [`literatura/ruggiero-lopes.md`](literatura/ruggiero-lopes.md) |
| 2 | [Atividade 1](#atividade-1-erros-numéricos-em-biofluidodinâmica) | Erros numéricos em biofluidodinâmica | Notebook neste repositório |
| 3 | [Atividade 2](#atividade-2-estabilidade-numérica-e-overflow) | Estabilidade numérica e overflow | Notebook neste repositório |
| 4 | [Atividade 3](#atividade-3) | Resolução em Mathcha | Mathcha |
| 5 | [Animação da Eliminação de Gauss](#animação-da-eliminação-de-gauss) | Eliminação de Gauss passo a passo | Colab |
| 6 | [Atividade: Sistemas Lineares](#atividade-sistemas-lineares) | Lista de exercícios 1 a 5 | Notebook neste repositório |
| 7 | [Atividade 19/10/2026: Gauss-Seidel](#atividade-19102026-gauss-seidel) | Método iterativo para sistemas lineares | Colab |
| 8 | [Polinômio de Lagrange](#polinômio-de-lagrange) | Interpolação polinomial | Notebook neste repositório |
| 9 | [Erro de interpolação](#erro-de-interpolação) | Lagrange × splines numa barra aquecida | Notebook neste repositório |

Os notebooks foram feitos em Python (NumPy, pandas, Matplotlib, e SciPy nos de interpolação) e rodam no Google Colab, executando as células na ordem. Os links "Abrir no Colab" abaixo funcionam porque este repositório é público.

---

## Atividade Literatura Matemática

- Ficha completa: [`literatura/ruggiero-lopes.md`](literatura/ruggiero-lopes.md)

**O que é.** Primeira atividade do semestre: escolher uma literatura matemática ligada ao cálculo numérico e montar uma página de descrição dela. O livro escolhido foi **Cálculo Numérico: Aspectos Teóricos e Computacionais**, de Márcia A. Gomes Ruggiero e Vera Lúcia da Rocha Lopes (2ª edição, Makron Books / Pearson, 406 páginas).

É o livro-texto de várias disciplinas de Cálculo Numérico no Brasil e segue a ordem de um curso típico: erros e ponto flutuante, zeros de funções, sistemas lineares, interpolação, ajuste de curvas por mínimos quadrados e integração numérica. A ficha traz os dados da edição, os capítulos e tópicos, os pontos fortes e limites do livro, os livros que costumam acompanhá-lo e as fontes consultadas. Ela também mostra qual capítulo do livro está por trás de cada atividade seguinte.

## Atividade 1: erros numéricos em biofluidodinâmica

- Notebook: [`Calculo_Numerico (1).ipynb`](https://github.com/Luizsallesunifesp/Calculo-numerico/blob/main/Calculo_Numerico%20%281%29.ipynb)
- [Abrir no Colab](https://colab.research.google.com/github/Luizsallesunifesp/Calculo-numerico/blob/main/Calculo_Numerico%20%281%29.ipynb)
- Feita em dupla com Matheus Bueno Christovão.

**O que faz.** Mede como a representação numérica gera erro em cálculos simples ligados a fluidos e sangue. O notebook cria duas funções, `truncar` e `calcular_erros`, que dão o erro absoluto, o erro relativo e o erro percentual, e depois usa essas funções em cinco partes:

- **Parte A:** truncamento e arredondamento de três valores (3,14159265; 98,76543; 0,00498765) com 0 a 4 casas decimais, com gráfico do erro em escala logarítmica.
- **Parte B:** dez medidas de pressão arterial sistólica. Compara média e desvio-padrão dos dados originais, arredondados e truncados. Não faz interpretação médica, só o efeito da representação.
- **Parte C:** vazão em tubo de pequeno diâmetro pela relação de Hagen–Poiseuille, Q = π r⁴ Δp / (8 μ L), com a precisão das variáveis e a sensibilidade da vazão ao raio.
- **Parte D:** escoamento em um nanocateter (r = 50 nm, L = 10 µm). Estuda o erro geométrico, compara `float32` com `float64` e mostra a perda de significância por cancelamento.
- **Parte E:** quadro-síntese em PNG e um GIF demonstrativo, seguidos das respostas às questões e da conclusão.

## Atividade 2: estabilidade numérica e overflow

- Notebook: [`relatorio_cn2 (1).ipynb`](https://github.com/Luizsallesunifesp/Calculo-numerico/blob/main/relatorio_cn2%20%281%29.ipynb)
- [Abrir no Colab](https://colab.research.google.com/github/Luizsallesunifesp/Calculo-numerico/blob/main/relatorio_cn2%20%281%29.ipynb)
- Feita em dupla com Matheus Bueno.

**O que faz.** Simula o escoamento de Couette transiente entre placas paralelas, ou seja, a difusão da velocidade entre uma placa em movimento e outra parada. O esquema é Euler explícito no tempo com diferenças finitas centrais no espaço, e o objetivo é ver como o passo de tempo afeta a estabilidade.

- A condição de estabilidade é r = ν Δt / Δy² ≤ 1/2. Com 21 pontos de malha, Δt máximo = 1,25 × 10⁻³ s.
- Quatro testes: Δt = 0,001 s (estável) e Δt = 0,002 s (instável), cada um em `float32` e `float64`. Os casos instáveis estouram: no passo 121 em `float32` e no passo 917 em `float64`.
- Refina a malha para 41 pontos e mostra que o limite de Δt cai de forma quadrática.
- Compara o perfil numérico com o perfil estacionário u(y) = U (1 − y/H).
- Conclusão do relatório: instabilidade e overflow são fenômenos diferentes, e trocar `float32` por `float64` só adia a falha. O que corrige é reduzir o passo de tempo.

## Atividade 3

- Documento no Mathcha: <https://www.mathcha.io/editor/7NNqeiQvIj9iVqI6W2lMru2JpwqMI5PXkgtJwvwK3>

**O que faz.** Resolução da atividade 3 da disciplina, escrita no Mathcha, um editor de documentos com fórmulas matemáticas. É o registro das contas e da justificativa de cada passo.

<!-- Completar com o tema específico da atividade 3. -->

## Animação da Eliminação de Gauss

- Colab: <https://colab.research.google.com/drive/1ZfVZwLUdmSkUfQqKzZmZ5yP9ZR5j_yYR?authuser=1#scrollTo=jmgeYjyIdoXe>

**O que faz.** Anima a eliminação de Gauss, o método direto para resolver sistemas lineares A x = b. A animação mostra, passo a passo, as operações entre linhas L_i ← L_i − m L_k que zeram os elementos abaixo de cada pivô até a matriz aumentada ficar triangular superior. Depois vem a substituição regressiva, que encontra as incógnitas de baixo para cima. Ver o método em movimento ajuda a entender por que um pivô nulo ou muito pequeno atrapalha e quando é preciso trocar linhas.

<!-- Completar com o sistema usado na animação. -->

## Atividade: Sistemas Lineares

- Notebook: [`Sistemas_Lineares_Luiz_Ricardo_Salles.ipynb`](https://github.com/Luizsallesunifesp/Calculo-numerico/blob/main/Sistemas_Lineares_Luiz_Ricardo_Salles.ipynb)
- [Abrir no Colab](https://colab.research.google.com/github/Luizsallesunifesp/Calculo-numerico/blob/main/Sistemas_Lineares_Luiz_Ricardo_Salles.ipynb)

**O que faz.** Resolve os exercícios 1 a 5 do arquivo `calculo_numerico-atividade-5-10.pdf`, com a parte conceitual e as contas à mão nas células de texto e a implementação em Python (só NumPy).

1. Escrever sistemas na forma matricial A x = b.
2. Eliminação de Gauss resolvida à mão, com a solução (2, 3, −1).
3. Número de soluções: um exemplo de cada caso (infinitas, nenhuma e única), classificados pelo posto das matrizes.
4. Função `gauss_sem_pivoteamento`, que monta a matriz aumentada, elimina abaixo dos pivôs e faz a substituição regressiva. Compara o resultado com `numpy.linalg.solve` e confere o resíduo A x − b.
5. Modelo de balanço térmico com três temperaturas. Resolve à mão e em Python, e obtém T₁ = T₂ = T₃ = 5.

## Atividade 19/10/2026: Gauss-Seidel

- Colab: <https://colab.research.google.com/drive/1PB-7pF1M8F2x0h4cg3rZMZUU_EgqkX7X?authuser=1>

**O que faz.** Aplica o método de Gauss-Seidel, um método iterativo para sistemas lineares. Em vez de eliminar variáveis como na eliminação de Gauss, parte de uma estimativa inicial e atualiza as incógnitas uma a uma, usando já os valores novos das anteriores na mesma iteração. Repete até a diferença entre duas iterações ficar abaixo de uma tolerância. Costuma convergir quando a matriz é diagonalmente dominante, e é útil em sistemas grandes e esparsos, onde os métodos diretos ficam caros.

<!-- Completar com o sistema, a tolerância e o número de iterações da atividade. -->

## Polinômio de Lagrange

- Notebook: [`atividadeluiz.ipynb`](https://github.com/Luizsallesunifesp/Calculo-numerico/blob/main/atividadeluiz.ipynb)
- [Abrir no Colab](https://colab.research.google.com/github/Luizsallesunifesp/Calculo-numerico/blob/main/atividadeluiz.ipynb)

**O que faz.** Atividade em grupo, organizada em seções, sobre interpolação polinomial.

- Quando interpolar é pouco confiável (poucos pontos, ruído, extrapolação).
- Existência e unicidade do polinômio interpolador. Para os pontos (−2, 9), (−1, 4), (0, 1), (1, 0), o polinômio obtido é P(x) = x² − 2x + 1, e o coeficiente de x³ sai na ordem de 10⁻¹⁶, que é arredondamento.
- Teste do que acontece ao acrescentar um ponto novo, e comparação do resultado com GeoGebra e WolframAlpha.
- Sensibilidade a um dado: mudar y(2) de 2,7 para 3,2 altera a estimativa em x = 1,5 de 2,3125 para 2,59375, e a curva muda no intervalo inteiro. A explicação usa a forma de Lagrange.
- Fenômeno de Runge: com nós igualmente espaçados o erro piora com mais pontos. Compara com nós de Chebyshev e com spline cúbica.

## Erro de interpolação

- Notebook: [`Tarefa_Interpolacao_Erros_Luiz_Ricardo.ipynb`](https://github.com/Luizsallesunifesp/Calculo-numerico/blob/main/Tarefa_Interpolacao_Erros_Luiz_Ricardo.ipynb)
- [Abrir no Colab](https://colab.research.google.com/github/Luizsallesunifesp/Calculo-numerico/blob/main/Tarefa_Interpolacao_Erros_Luiz_Ricardo.ipynb)

**O que faz.** Tarefa investigativa sobre reconstruir a temperatura de uma barra aquecida de 6 m (T(0) = 18 °C, T(L) = 20,4 °C, com fonte de calor interna) a partir de sensores. Um perfil analítico serve de referência para medir o erro de cada método: Lagrange global (forma baricêntrica), splines linear, quadrática e cúbica natural. As métricas são erro máximo, MAE e RMSE.

- **Etapa 1:** sete sensores exatos e igualmente espaçados.
- **Etapa 2:** efeito do número e da posição dos sensores (N = 5, 9, 13, 17), com nós equiespaçados e de Chebyshev-Lobatto.
- **Etapa 3:** N de 4 a 40, comparando erro e tempo de construção e avaliação.
- **Experimento com ruído:** leituras com desvio-padrão de 0,20 °C, comparando Lagrange, spline cúbica e spline suavizante.
- **Etapa 4:** recomendação técnica. Com sensores ruidosos, não usar interpolação exata como regra.
