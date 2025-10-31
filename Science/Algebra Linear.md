# Vetores

Vetores são pontos no plano cartesiano multidimensionais
- Ou setas partindo da origem até aquele ponto
Todo plano de N dimensões tem N vetores implícitos (formadores) indo da origem até 1 em apenas 1 dimensão
O vetor vai de [0, 0, 0] até [1, 0, 0]
O vetor \u0135 até [0, 1, 0]
O vetor ^k até [0, 0, 1]
\u2026
=> São vetores-*coluna*, não linha
Pensar em vetores coluna faz bem mais sentido na multiplicaãão de matrizes, jã que M2*M1 = coluna1-de-M1*M2 + coluna2*M2 + \u2026 
=> Todo ponto no plano é uma combinaãão linear deles
ou seja: [x, y, z] = x*ã + y*\u0135 + z*^k
Todo plano pode ser descrito por uma matriz identidade
[ [1, 0, \u2026, 0], [0, 1, \u2026, 0], \u2026, [0, 0, \u2026, 1] ] 
Vetores formadores de plano precisam ser linearmente independentes, ou seja, não estarem sobre a mesma linha
Ou seja: ã(\u30e8 k | v1 = k*v2)
Caso contrãrio, eles seriam escalares um do outro

# Transformações lineares

Transformação significa aplicação de uma função  
- Recebem um vetor e retornam um vetor diferente    
- Chamadas transformações porque representam movimentos
 Linear significa as restrições  
- O plano resultante tem a origem no mesmo ponto e continua tendo linhas retas, paralelas e igualmente espaçadas
- As linhas incluem as diagonais  
- são feitas no próprio plano

Ou seja, elas podem ser interpretadas como alterações nos pontos finais dos vetores implícitos 
- Qualquer ponto no plano continua igualmente representado por
	`[	 x * i, 	 y * j,	z * k	 ]`
- a única diferença são i, j, k

Ou seja, a matriz representante do plano transformado é a matriz identidade transformada
- com cada coluna correspondendo ao ponto novo dos eixos, 

Multiplicar pela matriz resultante equivale à transformação  
- A multiplicação de vetores é sempre lida da direita para esquerda, e não é comutativo
- E multiplicar por múltiplas matrizes equivale a fazer múltiplas transformações   
## Determinante    

Representa o aumento de área (ou volume, …) no gráfico   
- Se for 0, significa que tornou algum dos vetores formadores linearmente dependentes, 
	- então reduziu a dimensionalidade do plano.
- Se for negativo, inverteu alguma orientação  
Ou o valor da área formada pelos ponto `[1, 1, …, 1]` originais, agora transformados

Ex:
- multiplicar um plano P (2D) por M = `[ [3, 0], [0, 2] ]` vai aumentar a área de qualquer "quadrado" em 6
- Porque P' = P * M = M    
- então
	- i' = `[3, 0]` (seta reta de tamanho 3 sobre y);
	- j' = `[0, 2]` (seta reta de tamanho 2 sobre x);    
- e a área formada entre i' e j' = 6.
    

Por isso o determinante de um escalar é eles mesmo,
- já que originalmente a área desses pontos é 1    
- Por isso que o produto de determinantes
	- equivale ao determinante dos produtos de matrizes

- Para
$$
M = [ [a, b], [c, d] ];
$$
$$
det(M) = a*d - c*b
$$
    
- Ou seja:
    
$$
(Tamanho - Horizontal - de - j)
*
(Tamanho - Vertical - de - i)
$$
$$
-
$$
$$
(Tamanho - Horizontal - de - i)
*
(Tamanho - Vertical - de - j)
$$  

- ⇒ 
    
- Para

$$
M = [ [a, b, c], [d, e, f], [g, h, m] ];
$$
$$
> det(M) =
a*det( [ [e, f], [h, m] ] )
-
d*det( [ [b, c], [h, m] ] )
+
g*det( [ [b, c], [e, f] ] )    
$$

- Ou seja
	- Volume relativo a i 
	- +
	+ Volume relativo a k 
	+ -
	- Volume relativo a j
- Para evitar dupla contagem 

- Ex:
$$
vetor = [-1, 2] = v
$$
$$
transformacao = [ [1, -2], [3, 0] ]
$$
	- Nesse caso,
$$
i = [1, -2]
$$
$$
j = [3, 0]
$$
->
$$
v = [ [1, -2], [3, 0] ] * [-1, 2]
$$
$$
= [5, 2]
$$
$$
= -1*i + 2*j
$$
$$
= -1*[1, -2] + 2*[3, 0]
$$
$$
= [5, 2]
$$