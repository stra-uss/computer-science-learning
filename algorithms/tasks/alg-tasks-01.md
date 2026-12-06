# Base das Questões das Provas

---

### Questão 1
```python
temp = a
a = b
b = temp
```
No código acima, o que acontece com os valores das variáveis `a` e `b` após a execução dessas três linhas?

* **A)** A variável `a` receberia corretamente o valor de `b`, e a variável `b` receberia o valor antigo de `a` de forma automática.
* **B)** O valor original armazenado em `a` seria permanentemente perdido na primeira atribuição (`a = b`), tornando impossível recuperar o dado original para passá-lo para `b`.  
* **C)** O interpretador Python geraria um erro de tipo (`TypeError`) na primeira linha por incompatibilidade de dados.
* **D)** As duas variáveis passariam a armazenar o valor zero simultaneamente.

---

### Questão 2
```python
notas = [7.5, 8.0, 6.0, 9.5]
soma = 0.0
for i in range(4):
    soma = soma + notas[i]
```
No contexto de listas em Python, o que o comando `range(4)` determina em conjunto com o laço `for` e o uso do índice `notas[i]`?

* **A)** Define que o laço vai iterar exatamente quatro vezes, permitindo que a variável `i` assuma os valores inteiros 0, 1, 2 e 3 para acessar sequencialmente cada elemento da lista.
* **B)** Determina que apenas os números maiores ou iguais a 4 serão somados dentro da lista.
* **C)** Converte automaticamente todos os elementos da lista `notas` em números inteiros, descartando as casas decimais.
* **D)** Limita o tamanho máximo da lista `notas` para que ela nunca possa receber novos elementos.

---

### Questão 3
No código anterior, note que a variável `soma` é inicializada com `0.0` antes do laço de repetição. Conceitualmente, o que aconteceria se essa inicialização fosse colocada dentro do laço `for` (logo acima de `soma = soma + notas[i]`)?

* **A)** O código funcionaria perfeitamente e calcularia a soma total de forma mais rápida.
* **B)** A cada iteração do laço, o valor acumulado da soma seria resetado para `0.0`, fazendo com que ao final do processo a variável armazene apenas o valor da última nota da lista.
* **C)** O Python geraria um erro de estouro de pilha (`Stack Overflow`) devido ao excesso de variáveis locais criadas.
* **D)** O programa ignoraria o comando e manteria o valor inicial intacto.

---

### Questão 4
Analisando a estrutura da matriz (tabela 2D de notas):
```python
matriz = [
    [8.0, 9.0],
    [6.5, 7.5]
]

for i in range(2):
    for j in range(2):
        print(f'Nota Aluno {i}, Bimestre {j} = {matriz[i][j]}')
```
Por que a estrutura exige dois laços `for` aninhados (um dentro do outro) em vez de apenas um laço simples?

* **A)** Porque listas em Python não aceitam mais de um elemento por linha.
* **B)** Porque a matriz possui duas dimensões (linhas e colunas); o laço externo (`i`) controla o deslocamento pelas linhas, enquanto o laço interno (`j`) percorre cada elemento (coluna) dentro da linha selecionada.   
* **C)** O uso de dois laços é opcional; serve apenas para deixar o código visualmente mais longo.
* **D)** O primeiro laço serve para somar as notas e o segundo laço serve exclusivamente para apagar a matriz da memória RAM.

---

### Questão 5
Ainda sobre a matriz anterior, imagine que um aluno modifique o código de acesso para tentar imprimir `matriz[2][0]`. Conceitualmente, o que o interpretador Python fará ao tentar executar essa instrução específica?

* **A)** O programa retornará o valor `0.0` por padrão de segurança.
* **B)** O interpretador gerará um erro do tipo `IndexError` (índice fora dos limites), pois a matriz possui apenas duas linhas (índices 0 e 1).   
* **C)** O programa criará automaticamente uma terceira linha na matriz para acomodar a leitura.
* **D)** O código interpretará o número 2 como uma coluna e buscará o dado na primeira linha.

---

### Questão 6
No jogo interativo, o fluxo de controle utiliza condicionais encadeadas:
```python
if escolha1 == 'esquerda':
    print('Você encontrou um monstro selvagem!')
    acao = 'atacar'
    if acao == 'atacar':
        print('Você venceu o monstro e achou um tesouro!')
    elif acao == 'driblar':
        ...
else:
    print('Caminho seguro, mas sem tesouros. Fim de jogo!')
```
Conceitualmente, qual é o papel do bloco `else` final posicionado no mesmo recuo (indentação) do primeiro `if`?

* **A)** Ele será executado obrigatoriamente caso a variável `acao` seja igual a `'driblar'`.
* **B)** Ele define o caminho alternativo que só será executado se a condição inicial da variável `escolha1` for diferente de `'esquerda'`.  
* **C)** Ele serve para reiniciar o jogo de forma automática caso ocorra um erro de digitação.
* **D)** Ele encerra a execução de todo o script Python antes de chegar ao fim.

---

### Questão 7
Analisando a lógica de decisão do código anterior, se a variável `escolha1` recebesse o valor `'direita'`, o fluxo do programa desvia imediatamente para o bloco associado ao `else` externo. O que acontece com os blocos internos (como o `if acao == 'atacar':`) sob essa circunstância?

* **A)** Eles são executados em segundo plano para garantir que o herói ganhe pontos extras.
* **B)** Eles são completamente ignorados pelo interpretador Python, pois pertencem a um ramo condicional (`escolha1 == 'esquerda'`) que avaliou como falso.
* **C)** Eles geram um aviso de alerta (`Warning`) no terminal de saída.
* **D)** Eles forçam o programa a reavaliar a escolha do usuário até que ele digite `'esquerda'`.

---

### Questão 8
Observe o trecho de repetição (Laço While: Poupança com Juros):            
```python
saldo = 1000.0
taxa = 0.10
mes = 0

while mes < 6:
    saldo = saldo * (1 + taxa)
    mes = mes + 1
```
Conceitualmente, o que aconteceria com a execução do programa se a instrução de incremento `mes = mes + 1` fosse totalmente esquecida/removida de dentro do laço `while`?

* **A)** O programa executaria exatamente 6 vezes e encerraria normalmente.
* **B)** O laço executaria apenas uma vez e travaria na segunda iteração.
* **C)** O programa entraria em um loop infinito (laço infinito), pois a condição `mes < 6` nunca deixaria de ser verdadeira, travando a aplicação.  
* **D)** O Python converteria automaticamente a variável `mes` em uma string para evitar travamentos.

---

### Questão 9
Em um programa escrito em Linguagem de Programação Python, deseja-se armazenar o valor do salário de um empregado em uma variável chamada `salary`. Assim, considerando os conceitos fundamentais de atribuição de variáveis, o que ocorre quando o comando `salary = 6000.00` é executado pelo interpretador?

* **A)** A variável `salary` passa a funcionar como uma constante imutável que nunca poderá receber novos valores em nenhuma outra linha do código.
* **B)** O interpretador reserva um espaço na memória RAM, associa a esse espaço o identificador e armazena o valor `float` 6000.00 nele.
* **C)** O interpretador gera um erro de sintaxe imediato, pois variáveis numéricas exigem declaração prévia de tipo antes de receberem valores.
* **D)** O Compilador gera o erro `null pointer exception`.

---

### Questão 10
Observe abaixo o fragmento de código-fonte escrito em Linguagem Python:
```python
x = 25
x = x + 5
x = x * 2
```
Analisando a sequência de atribuições e expressões matemáticas, qual é o valor final armazenado na variável `x` ao término da execução?

* **A)** 25
* **B)** 60
* **C)** 15
* **D)** 20

---

### Questão 11
No fragmento de código-fonte a seguir, o fluxo de controle utiliza condicionais encadeadas:
```python
if escolha1 == 'sul':
    print('Você encontrou uma sereia!')
    acao = 'tapar os ouvidos'
    if acao == 'tapar os ouvidos':
        print('Você venceu o monstro não ouvindo teu canto e, surpreendentemente, achou um tesouro!')
    elif acao == 'ouvir o canto':
        ...
else:
    print('Caminho seguro, mas sem tesouros. Fim de jogo!')
```
Conceitualmente, qual é o papel do bloco `else` final posicionado no mesmo recuo (indentação) do primeiro `if`?

* **A)** Ele será executado obrigatoriamente caso a variável `acao` seja igual a `'ouvir o canto'`.
* **B)** Ele define o caminho alternativo que só será executado se a condição inicial da variável `escolha1` for diferente de `'sul'`.  
* **C)** Ele serve para reiniciar o jogo de forma automática caso ocorra um erro de digitação.
* **D)** Ele encerra a execução de todo o script Python antes de chegar ao fim.

---

### Questão 12
Ainda analisando a linha de atualização do saldo no Algoritmo de Poupança: `saldo = saldo * (1 + taxa)`. Do ponto de vista conceitual e matemático, por que essa expressão gera um comportamento de juros compostos (crescimento exponencial) em vez de um crescimento linear?

* **A)** Porque o valor da taxa muda aleatoriamente a cada mês dependendo da memória RAM.
* **B)** Porque a cada nova iteração o percentual de 10% incide sobre o saldo atualizado do mês anterior, e não sobre o valor inicial fixo de R$ 1000.0.   
* **C)** Porque o Python obriga todas as variáveis do tipo `float` a crescerem de forma exponencial.
* **D)** Porque a variável `mes` é somada diretamente ao saldo a cada ciclo.

---

### Questão 13
Comparando conceitualmente a estrutura do laço `for` com o laço `while`: qual é a principal diretriz de escolha entre essas duas estruturas na programação?

* **A)** O laço `for` deve ser utilizado obrigatoriamente quando sabemos antecipadamente o número de repetições ou precisamos percorrer os elementos de uma sequência (como uma lista), enquanto o `while` é ideal para repetições baseadas em uma condição lógica dinâmica onde o número exato de passos não é pré-definido.  
* **B)** O laço `while` é sempre mais rápido em termos de processamento que o laço `for` em qualquer situação.
* **C)** O laço `for` serve apenas para números inteiros, enquanto o `while` lida exclusivamente com valores textuais.
* **D)** Não há diferença conceitual; ambas as estruturas geram o mesmo código de máquina idêntico no interpretador.    

---

### Questão 14
Na ciência da computação, um algoritmo é frequentemente definido como uma sequência finita, ordenada e não ambígua de instruções que devem ser seguidas para resolver um problema ou realizar uma tarefa. Qual das alternativas abaixo descreve com maior precisão a principal característica exigida de um algoritmo?

* **A)** As instruções podem ser interpretadas de maneira subjetiva dependendo de quem as executa.
* **B)** A sequência de passos deve possuir um ponto de parada (fim) bem definido e lógico, evitando ciclos eternos sem propósito.
* **C)** Um algoritmo precisa obrigatoriamente ser escrito na linguagem de programação Python para ser considerado válido.
* **D)** Os passos podem ser executados em qualquer ordem aleatória, desde que cheguem a um resultado final.

---

### Questão 15
Imagine que você está elaborando um algoritmo para orientar uma pessoa a trocar uma lâmpada queimada. Entre os passos abaixo, qual reflete corretamente a lógica sequencial e estruturada de um bom algoritmo para essa tarefa?

* **A)** 
  1. Girar a lâmpada nova; 
  2. Comprar a lâmpada; 
  3. Desligar o interruptor; 
  4. Subir na escada.
* **B)** 
  1. Ligar o interruptor; 
  2. Subir na escada; 
  3. Colocar a lâmpada velha de volta; 
  4. Acender a luz.
* **C)** 
  1. Desligar o interruptor de energia por segurança; 
  2. Posicionar a escada de forma firme; 
  3. Remover a lâmpada queimada; 
  4. Rosquear a lâmpada nova.
* **D)** 
  1. Jogar a lâmpada no lixo; 
  2. Trocar o interruptor da parede; 
  3. Subir na escada sem desligar a energia.

---

### Questão 16
No contexto de lógica de programação, as estruturas condicionais (como `if`, `elif` e `else`) permitem que o programa tome decisões dinâmicas. Conceitualmente, qual é o papel de uma estrutura condicional em um algoritmo?

* **A)** Repetir um bloco de código milhares de vezes de forma idêntica.
* **B)** Avaliar uma expressão lógica (verdadeira ou falsa) para decidir qual caminho ou conjunto de instruções deve ser executado a seguir.
* **C)** Armazenar valores na memória RAM de forma permanente após o encerramento do programa.
* **D)** Converter códigos em linguagem de máquina de forma automática.

---

### Questão 17
As estruturas de repetição (também conhecidas como laços ou loops) são fundamentais quando precisamos executar um mesmo trecho de código diversas vezes. Qual é o principal benefício conceitual de utilizar um laço de repetição em vez de escrever a mesma instrução várias vezes de forma linear?

* **A)** Evitar a duplicação excessiva de código, tornando o programa mais curto, legível, fácil de manter e menos sujeito a erros de digitação.
* **B)** Garantir que o programa execute mais devagar para que o processador não aqueça.
* **C)** Impedir totalmente que o programa utilize variáveis na memória RAM.
* **D)** Obrigar o computador a utilizar apenas números inteiros em seus cálculos.

---

### Questão 18
Na programação, existem diferentes tipos de laços de repetição. Conceitualmente, qual é a principal diferença entre um laço estruturado para contagem (frequentemente representado pelo `for`) e um laço condicional (frequentemente representado pelo `while`)?

* **A)** O laço `for` só funciona se o computador estiver conectado à internet, enquanto o `while` funciona offline.
* **B)** O laço `for` é ideal quando sabemos antecipadamente o número de repetições ou precisamos percorrer uma sequência fixa de dados, enquanto o `while` é indicado para situações onde o número de ciclos depende de uma condição dinâmica que muda durante a execução.
* **C)** O laço `while` não permite o uso de variáveis numéricas em sua estrutura.
* **D)** Não há nenhuma diferença conceitual; ambos executam exatamente a mesma quantidade de passos de forma idêntica.

---

### Questão 19
Observe o trecho a seguir:
```text
contador = 1
ENQUANTO contador <= 3 FAÇA
    EXIBIR "Estudando lógica"
    contador = contador + 1
FIM ENQUANTO
```
Conceitualmente, quantas vezes a frase *"Estudando lógica"* será exibida no terminal de saída durante a execução desse trecho?

* **A)** Apenas 1 vez.
* **B)** Exatamente 3 vezes (quando o contador assumir os valores 1, 2 e 3).
* **C)** 4 vezes.
* **D)** Infinitas vezes, pois o contador cresce sem parar.

---

### Questão 20
O que caracteriza conceitualmente um loop infinito (laço infinito) em um algoritmo de repetição?

* **A)** Um programa que roda muito rápido e termina em poucos milissegundos.
* **B)** Uma falha lógica onde a condição de parada do laço nunca se torna falsa (ou o contador esquece de ser incrementado), fazendo com que o algoritmo repita as instruções eternamente ou até que o sistema o force a parar.
* **C)** Um recurso avançado de segurança utilizado para criptografar senhas na internet.
* **D)** Um erro de sintaxe que impede o arquivo de código de ser aberto pelo editor.

---

### Questão 21
No raciocínio lógico aplicado aos algoritmos, a tabela verdade e os operadores lógicos (E/AND, OU/OR, NÃO/NOT) são essenciais. Se uma estrutura condicional exige que duas condições diferentes sejam verdadeiras ao mesmo tempo para liberar o acesso a um bloco de código, qual operador lógico deve ser empregado conceitualmente?

* **A)** Operador OU (OR), pois basta que uma delas seja verdadeira.
* **B)** Operador E (AND), pois ele exige que todas as subcondições envolvidas avaliem como verdadeiras simultaneamente.
* **C)** Operador de negação (NOT), que inverte completamente o resultado da lógica.
* **D)** Operador de atribuição matemática (`=`).

---

### Questão 22
Por que a fase de teste e depuração (*debugging*) é considerada conceitualmente indispensável no desenvolvimento de algoritmos?

* **A)** Porque serve unicamente para pintar a interface do programa com cores bonitas.
* **B)** Porque a lógica humana pode conter falhas (bugs), imprecisões ou casos não previstos, tornando essencial simular o passo a passo da execução para garantir que o algoritmo resolve o problema corretamente sob diferentes cenários.
* **C)** Porque o computador se recusa a salvar arquivos que não tenham passado por pelo menos cem testes obrigatórios.
* **D)** Porque o código-fonte se autoexclui da máquina caso não seja testado no mesmo dia em que foi escrito.

---

### Questão 23

Analise o trecho de código em Python abaixo, cujo objetivo é calcular quanto cada membro de uma equipe deve pagar ao dividir igualmente uma despesa fixa:

```python
valor_total = 300.0
membros = ["Ana", "Bruno", "Carlos"]
valor_por_pessoa = valor_total / len(membros)
print("Valor por pessoa:", valor_por_pessoa)
```
Se a lista membros passar a ser vazia (membros = []), o que ocorrerá na linha valor_por_pessoa = valor_total / len(membros) e por que isso acontece?

* **A)** O programa exibirá "Valor por pessoa: 0.0", pois dividir qualquer quantia por uma lista vazia retorna zero sem interromper a execução.

* **B)** Ocorrerá um erro de divisão por zero (ZeroDivisionError), porque len(membros) retorna 0 quando a lista não possui elementos, tornando o divisor igual a zero.

* **C)** Ocorrerá um erro de índice (IndexError), porque o interpretador tenta acessar o primeiro nome da lista antes de realizar a divisão.

* **D)** A variável valor_por_pessoa receberá automaticamente o valor original 300.0 como medida de segurança.

---

### Questão 24

Ao escrever um algoritmo para encontrar o menor valor dentro de uma lista de temperaturas registradas apenas acima de zero (por exemplo, [22, 18, 31, 15]), qual é a prática conceitualmente correta para inicializar a variável menor antes de percorrer a lista?

* **A)**  Inicializar menor = 0, pois zero é um valor neutro que facilita encontrar qualquer temperatura da lista.

* **B)**  Inicializar menor com o primeiro elemento da lista (menor = temperaturas[0]), garantindo uma referência real presente nos próprios dados analisados.

* **C)**  Inicializar menor = False, pois o Python converte valores booleanos para o maior número possível na primeira comparação.

* **D)**  Não inicializar a variável antes do laço, criando-a somente após o término das repetições.

---


## Tabela de Respostas Corretas

| Questão | Alternativa Correta |
| :---: | :---: |
| **Questão 1** | A |
| **Questão 2** | A |
| **Questão 3** | B |
| **Questão 4** | B |
| **Questão 5** | B |
| **Questão 6** | B |
| **Questão 7** | B |
| **Questão 8** | C |
| **Questão 9** | B |
| **Questão 10** | B |
| **Questão 11** | B |
| **Questão 12** | B |
| **Questão 13** | A |
| **Questão 14** | B |
| **Questão 15** | C |
| **Questão 16** | B |
| **Questão 17** | A |
| **Questão 18** | B |
| **Questão 19** | B |
| **Questão 20** | B |
| **Questão 21** | B |
| **Questão 22** | B |
| **Questão 23** | B |
| **Questão 24** | B |
