# A IA certa para cada tarefa, pelo menor custo

Estudo do comportamento de modelos de IA diante de tarefas reais, para escolher, tarefa por tarefa, o modelo que entrega o resultado certo pelo menor custo.

> Repositório de apresentação. O código e os dados brutos são fechados.

## O problema

Quem usa IA na empresa costuma escolher o modelo pela fama ou pelo preço da tabela. Nos dois casos, paga caro onde um modelo barato resolveria, ou confia num modelo barato onde ele erra calado.

A pergunta deste estudo não é "qual IA é a melhor". É **"qual IA faz esta tarefa, do jeito certo, pelo menor custo"**.

## Como o estudo funciona

- **Mesma tarefa, mesmas condições:** todos os modelos recebem o mesmo pedido, a mesma ferramenta (executar Python) e uma pasta de trabalho limpa por execução.
- **Resultado conferido em disco, não na palavra do modelo:** o que vale é o arquivo criado, o conteúdo comparado byte a byte e o lugar onde ele foi parar.
- **Resposta certa definida antes de rodar:** o gabarito existe antes da primeira chamada, e o protocolo é escrito antes do resultado.
- **Repetição:** cada modelo roda a mesma tarefa mais de uma vez, para separar erro de acaso de erro de comportamento.
- **Avaliação às cegas:** os modelos aparecem com apelidos (nomes de instrumentos musicais) durante a análise, para o nome não influenciar a leitura.
- **Custo medido por execução**, em dólar, com o número de passos que cada modelo precisou.
- **Escada de dificuldade:** a tarefa sobe um eixo por vez (por exemplo, de uma ação para duas), para ver exatamente onde cada modelo para de acertar.

## O que já apareceu

**O mesmo resultado custa até 73 vezes mais.** Numa tarefa de duas ações (criar uma pasta e, dentro dela, um arquivo com um texto exato), 13 de 14 modelos acertaram. O mais barato entre os que acertaram custou US$ 0,00009 por execução; o mais caro, US$ 0,0066.

**A bateria inteira custou US$ 0,0147.** Testar 14 modelos numa tarefa saiu por menos de dois centavos de dólar. Medir antes de escolher é barato; escolher errado em produção, não.

**Modelo que diz que fez nem sempre fez.** Um modelo respondeu "criei a pasta e o arquivo com o conteúdo pedido". O código estava correto e o texto, exato, mas tudo foi parar no lugar errado. A resposta era verdadeira do ponto de vista dele e falsa no lugar que importa. Por isso a conferência é feita no disco.

**Uma execução só engana.** Numa tarefa simples (contar os arquivos de uma pasta), um modelo errou uma vez em três. Com uma execução só, o registro diria que ele não sabe fazer a tarefa.

**Erro de caminho se repete.** Um mesmo modelo falhou por caminho de pasta em três rodadas seguidas, mesmo com o caminho completo escrito nas instruções. Isso é comportamento, não acaso, e pede uma correção no ambiente, não no modelo.

## Para que serve

- Escolher o modelo de cada etapa de uma automação pelo custo real, não pelo preço da tabela.
- Saber onde um modelo barato precisa de ajuda (ferramenta, instrução ou conferência) para entregar o mesmo resultado.
- Ter evidência por escrito antes de colocar IA em produção.

## Modelos avaliados

Modelos de vários provedores, por API direta e pela OpenRouter, de modelos de 8 bilhões de parâmetros aos modelos de ponta.

## Tecnologias

Python, APIs de modelos de linguagem, OpenRouter, execução isolada por tarefa, registro de cada passo em JSONL.

---

Ivana Cruz · Código fechado · Todos os direitos reservados.
