# Inteligência Artificial na coleta seletiva escolar

| Identificação | Preenchimento |
|---|---|
| Nome completo | Pedro Henrique |
| Turma | 3°A |
| Data da atividade | 04/12/2026 |
| Data de entrega | |
| Usuário GitHub | `sacreintention` |
| Repositório | [sacreintention/compensacao-ia](https://github.com/sacreintention/compensacao-ia) |

**Ferramenta do teste** · ChatGPT (Codex) em 04/12/2026.

[Acesse a resolução completa em PDF](resolucao.pdf).

## 1–2. Problema e papel da IA

Neste cenário simulado, uma escola de ensino médio quer testar em cinco dias letivos a coleta seletiva de papel, plástico e metal no pátio. A turma dispõe de três lixeiras reaproveitadas, papel, canetas e voluntários. A dificuldade é orientar o descarte e acompanhar se os materiais vão para a lixeira certa com os recursos já disponíveis.

A IA pode montar o roteiro da semana, sugerir frases para os cartazes e propor uma forma de medir o resultado. A escola precisa confirmar o que a coleta local aceita, combinar a retirada, dividir as tarefas e acompanhar o que realmente acontece no recreio.

## 3. Estratégias dos prompts

- **P1 · Simples.** Uma pergunta aberta sobre como organizar a campanha.
- **P2 · Contexto e formato.** Acrescenta os materiais, o prazo de uma semana, as lixeiras disponíveis e o pedido de uma tabela com três colunas.
- **P3 · Estruturado.** O papel é educador ambiental. O contexto define público, cinco dias letivos e recursos disponíveis. A tarefa é montar a campanha, um indicador e três frases. O formato pede tabela e frases em padrão fixo. As restrições são linguagem direta, sem compras, sem manuseio de resíduos descartados pelos alunos e sem números ou referências inventados. A técnica é dar um modelo de frase para a resposta imitar.

Os três prompts e as respostas integrais estão em [prompts.md](prompts.md). Os testes foram feitos em sessões independentes de assistentes do Codex. O enunciado pede uma ferramenta gratuita em novas conversas. Para reproduzir exatamente esse procedimento, aplique os mesmos prompts em três conversas novas da mesma ferramenta gratuita e reavalie o resultado com as respostas obtidas.

## 4. Comparação dos testes

| Critério | P1 | P2 | P3 |
|---|---:|---:|---:|
| Precisão | 4 | 4 | 4 |
| Clareza | 4 | 5 | 5 |
| Utilidade para o problema | 2 | 3 | 5 |
| **Total (de 15)** | **10** | **12** | **14** |

Precisão avalia a adequação ao cenário e o cuidado com as orientações. Clareza avalia quão fácil é seguir o plano. Utilidade avalia a possibilidade de executar a proposta com o prazo e os recursos disponíveis.

O **P3** foi o mais útil. Entregou cinco dias letivos, definiu responsabilidades, usou os recursos previstos e sugeriu medir os acertos por observação. Perdeu um ponto de precisão por deixar ambíguo o exemplo da lata de tinta. O P1 trouxe um plano organizado com quatro semanas. O P2 definiu dias e responsáveis, marcou o início para o dia 7 e pressupôs uma balança. A pesagem informa quantos quilos foram recolhidos. Para o objetivo do piloto, interessa saber quantos descartes foram feitos na lixeira certa.

## 5. Verificação de informações

| Trecho do P3 | Resultado da checagem |
|---|---|
| “folha de caderno limpa e seca” e “guardanapo usado” | Confirmado para a referência consultada. Papel seco e limpo é aceito na coleta seletiva paulistana, e guardanapos sujos vão para o lixo comum. [Prefeitura de São Paulo, Coleta e Descartes][coleta] |
| “garrafa PET vazia” e “embalagem com restos de comida” | PET aparece entre os recicláveis. A embalagem precisa estar vazia e sem resíduos de alimento antes de ir para o coletor. [Ministério do Meio Ambiente, O que é reciclagem][mma] |
| “latinha de bebida vazia” e “lata de tinta” | A lata de bebida é aceita. O exemplo da tinta está genérico. Para o cartaz escolar, a orientação é deixar a lata com sobra de tinta fora do coletor e consultar a destinação específica da localidade. [Ministério do Meio Ambiente][mma] · [Prefeitura de São Paulo, recipientes com sobras de tinta][tinta] |

O projeto usa São Paulo como referência de checagem. A localização da escola foi deixada em aberto. O indicador do P3 é uma amostra dos descartes identificados no recreio. Registre o total observado junto com a porcentagem. Se o total for zero, registre “sem observações” no período.

## 6. Conclusão de referência

O mesmo tema produziu planos com prazos e recursos diferentes.  
A pergunta aberta trouxe ideias para começar uma campanha maior.  
Indicar os materiais e o formato facilitou a leitura do segundo teste.  
Delimitar os cinco dias e os recursos aproximou a resposta do cenário.  
No terceiro teste, as tarefas ficaram distribuídas por dia e por equipe.  
Observar a separação mede melhor o objetivo deste piloto do que pesar os sacos.  
Ainda assim, essa porcentagem representa só os descartes observados.  
A checagem de fontes confirmou exemplos de papel, plástico e metal.  
Ela também mostrou que “lata de tinta” pede uma orientação mais específica.  
Confirmar as regras da coleta, revisar o cartaz e interpretar os dados cabe às pessoas.  
Em uma campanha real, eu registraria totais sem nomes nem imagens de colegas.  
Antes de entregar, eu explicaria com minhas palavras como fiz o teste e usei a IA.

As seis [questões de interpretação e reflexão](questoes.md) estão em um arquivo separado. As fontes e o registro de evidências estão em [evidencias/fontes.md](evidencias/fontes.md).

**Registro de apoio de IA** · O Codex ajudou a montar o caso simulado, executar os três testes, organizar a comparação e redigir as sugestões. Revise a análise e escreva sua conclusão pessoal antes de entregar.

[coleta]: https://coleta.prefeitura.sp.gov.br/
[mma]: https://www.gov.br/mma/pt-br/assuntos/educacao-ambiental/glossario-ea/o-que-e-reciclagem/o-que-reciclagem
[tinta]: https://legislacao.prefeitura.sp.gov.br/lei-15121-de-22-de-janeiro-de-2010/consolidado
