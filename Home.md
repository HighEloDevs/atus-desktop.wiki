O **A**nalysis **T**ool for **U**ndergrad **S**tudents (ATUS) é uma ferramenta desenvolvida por estudantes da Universidade de São Paulo, com o objetivo de facilitar a análise de dados feita por estudantes de física experimental no início do curso.

Os cursos de física experimental necessitam de análise e tratamento de dados, para determinar se um modelo físico consegue explicar um fenômeno observado. Normalmente, isso é feito com a utilização de técnicas de regressão linear ajustando os dados obtidos ao modelo teórico e obtendo informações estatísticas que informem o quão bem esse modelo consegue se ajustar aos dados. Existem várias técnicas para realização desse ajuste, como a utilização do método dos mínimos quadrados. Um estudante experiente sabe programar e usar bibliotecas para realizar esse tipo de análise e gerar os gráficos necessários e prosseguir com suas análises. Incentivamos aos estudantes que aprendam a programar em sua linguagem favorita, porém, por compreender que o início do curso possuí muitas disciplinas que exigem tempo de estudo, como cálculo, o uso do ATUS pula a parte da programação, permitindo que o aluno possa ir direto ao ponto com suas análises.

Para usar essa wiki, você pode navegar pelas barras laterais ou usar esse índice:


- [Instalação](https://github.com/HighEloDevs/Analysis-Tool-for-Undergrad-Students/wiki/Instala%C3%A7%C3%A3o)
- Interface
- Gráfico simples
- Composição de gráficos
- Calculadora de intervalos de confiança
- Histogramas
- Reporte de bugs e sugestões


# Exemplo

Em um experimento de posição de um objeto em função do tempo, um estudante obteve os seguintes dados:

##### Tabela 1 - Dados de posição em função do tempo onde u.a.1 e u.a.2 são unidades arbitrárias de tempo 1 e 2 respectivamente
|Tempo (u.a.1) $\sigma t$ = 0.1 (u.a.1)| Posição (u.a.2) $\sigma y$ = 0.01 (u.a.2)|
|:---:|:---:|
|0.398 | -0.3|
|0.998 | -2.0|
|1.296 | -1.8|
|1.800 | -0.4|
|2.001 | 0.5|
|2.503 | 1.9|
|2.900 | 1.7|
|3.002 | 1.6|
|3.596 | -0.5|

o estudante quer determinar a velocidade angular $\omega$ desse objeto, sabendo que o movimento esperado segue $y = a*cos(\omega t + \phi)$. O código em python que pode ser usado para determinar esses valores e obter um gráfico é :

```
import numpy as np
import matplotlib.pyplot as plt
from scipy.odr import ODR, Model, RealData

# Função de ajuste
def my_func(beta, x):
    a, b, c = beta
    return a*np.cos(b * x + c)

# Dados de exemplo

x = np.array([0.199, 0.398, 0.998, 1.296, 1.8, 2.001, 2.503, 2.9, 3.002, 3.596])
y = np.array([0.4, -0.3, -2.1, -1.7, -0.3, 0.7, 2, 1.7, 1.6, -0.4])
sigma_x = np.array([0.01, 0.01, 0.01, 0.01, 0.01, 0.01, 0.01, 0.01, 0.01, 0.01])
sigma_y = np.array([0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1])

# Definindo o modelo para ODR
model = Model(my_func)

# Dados reais com incertezas
data = RealData(x, y, sx=sigma_x, sy=sigma_y)

# Inicializando ODR com chutes iniciais para a, b e c
beta0 = [2.0, 2.0, 0.9]
odr = ODR(data, model, beta0=beta0)

# Executando o ajuste
output = odr.run()

# Parâmetros ajustados e suas incertezas
a, b, c = output.beta
sigma_a, sigma_b, sigma_c = np.sqrt(np.diag(output.cov_beta))

# Cálculo do chi² e graus de liberdade
residuals = y - my_func([a, b, c], x)
chi2 = np.sum((residuals / sigma_y) ** 2)
dof = len(y) - len(output.beta)

# Exibição dos resultados
print(f"Coeficiente a: {a} ± {sigma_a}")
print(f"Coeficiente b: {b} ± {sigma_b}")
print(f"Coeficiente c: {c} ± {sigma_c}")
print(f"Chi²: {chi2}")
print(f"Graus de liberdade: {dof}")

# Gerando o gráfico
x_fit = np.linspace(min(x) - 1, max(x) + 1, 400)
y_fit = my_func([a, b, c], x_fit)

plt.errorbar(x, y, xerr=sigma_x, yerr=sigma_y, fmt='.', label='Dados com incertezas', capsize=5)
plt.plot(x_fit, y_fit, label=f'Ajuste', color='red')

# Adicionando títulos e legendas
plt.xlabel('x')
plt.ylabel('y')
plt.title('')
plt.legend(loc='upper left') 
plt.grid(True)
plt.ylim(-2.2, 3.5) 

# Exibindo o gráfico
plt.show()
```
Ao final da execução, teremos o gráfico presente na Figura 1 com os resultados de ajuste presentes na Tabela 2.

![image](https://github.com/HighEloDevs/Analysis-Tool-for-Undergrad-Students/assets/38392025/affee67e-e56b-4b65-bc9a-a726e7b755b2)
##### Figura 1 - Gráfico da posição do corpo em função do tempo

##### Tabela 2 - valores numéricos do resultados do ajuste
|||
|:---:|:---:|
|Coeficiente a:| 2.0146910841622727 ± 0.0490103744149841|
|Coeficiente b:| 1.9860207442387987 ± 0.018420207050690217|
|Coeficiente c:| 0.9944148997282221 ± 0.039041341871833266|
|Chi²:| 12.76764349289411|
|Graus de liberdade:| 7|

Nessa situação, o aluno precisa processar os dados, saber usar uma ide, programar e eventualmente depurar seu código. Usando o ATUS, só é necessário fornecer os dados e a função de ajuste (Figura 2).

![image](https://github.com/HighEloDevs/Analysis-Tool-for-Undergrad-Students/assets/38392025/d94af708-bb73-44b1-abe2-0c7e9c12b856)
##### Figura 2 - Interface do ATUS para elaboração de gráficos com ajuste realizado

Os resultados numéricos obtidos pelo ATUS são os mesmo, como consta na Tabela 3.

##### Tabela 3 - valores numéricos do resultados do ajuste realizados pelo ATUS
|||
|:---:|:---:|
|Coeficiente a:| 2.0146910841622727 ± 0.0490103744149841|
|Coeficiente b:| 1.9860207442387987 ± 0.018420207050690217|
|Coeficiente c:| 0.9944148997282221 ± 0.039041341871833266|
|Chi²:| 12.76764349289411|
|Graus de liberdade:| 7|

Essa ferramenta permite a obtenção de parâmetros e ajuste de gráficos com poucos cliques, permitindo que o tempo seja usado para discussão dos problemas observados. 
