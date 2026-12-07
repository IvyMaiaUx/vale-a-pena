# Fórmula inicial: Match e Transparência

Data do desenho: 2026-12-06

## Princípio

O produto mostra duas notas separadas:

1. **Match**: quanto o currículo atende aos requisitos declarados da vaga. Não é chance de contratação.
2. **Transparência**: quanto o anúncio revela informações úteis e atuais para a pessoa decidir se vale gastar tempo.

Localização, turno, salário mínimo, tipo de contrato e empresa confidencial também funcionam como filtros pessoais. Eles não devem ficar escondidos dentro de uma média.

## 1. Match com o currículo: 0 a 100

| Categoria | Peso |
|---|---:|
| Requisitos obrigatórios | 35 |
| Experiência e atividades | 30 |
| Habilidades e ferramentas | 20 |
| Formação e certificações | 10 |
| Diferenciais | 5 |
| **Total** | **100** |

### Pontuação de cada item

- Atende com evidência: 1,0
- Atende parcialmente: 0,5
- Não encontrado no currículo: 0
- Informação desconhecida: item sai do denominador e reduz a confiança da nota

### Força da evidência

- Experiência real na atividade: 1,0
- Curso, certificação ou projeto prático: 0,7
- Palavra citada sem contexto: 0,4

Projeto de portfólio não conta como experiência profissional. Ele conta como evidência de conhecimento.

### Fórmula

```text
Match bruto =
  soma(peso do item x atendimento x força da evidência)
  / soma(pesos dos itens avaliáveis)
  x 100
```

Se a vaga não declara uma categoria, os pesos são redistribuídos entre as categorias declaradas. A pessoa não é penalizada porque o anúncio omitiu informação.

### Travas de requisito obrigatório

- Falta requisito eliminatório claro, como CNH, formação mínima ou experiência mínima explícita: nota limitada a 59 e alerta vermelho.
- Está cursando quando a vaga exige formação concluída: nota limitada a 74 e alerta amarelo.
- Experiência é chamada de necessária, mas sem tempo ou atividade específica: nota limitada a 69.

### Confiança da nota

A confiança depende da qualidade do currículo importado e do detalhamento da vaga.

- **Alta**: currículo legível e vaga detalhada. Mostra um número.
- **Média**: faltam alguns dados. Mostra número e aviso.
- **Baixa**: vaga vaga ou currículo mal extraído. Mostra faixa, por exemplo 82% a 91%, e usa o limite inferior para ordenar.

Isso evita que uma vaga com quase nenhum requisito pareça perfeita só porque pede pouca coisa.

### Leitura do Match

- 85 a 100: aderência forte
- 70 a 84: boa aderência
- 55 a 69: aderência parcial
- Abaixo de 55: aderência fraca

## 2. Transparência da vaga: 0 a 100

| Informação | Peso |
|---|---:|
| Empresa final identificada | 20 |
| Salário ou faixa salarial | 15 |
| Horário e escala | 15 |
| Local de trabalho | 10 |
| Contrato e benefícios | 10 |
| Data de publicação e atualidade | 10 |
| Requisitos e atividades claros | 10 |
| Etapas, testes e tempo estimado | 10 |
| **Total** | **100** |

### Regras principais

**Empresa, até 20 pontos**

- Empresa final identificada: 20
- Recrutadora identificada e segmento da cliente informado: 10
- Só recrutadora identificada: 8
- Só segmento da empresa: 4
- Empresa confidencial ou ausente: 0
- Empresa final não identificada recebe selo vermelho e pode ser escondida pelo filtro pessoal. Não há teto adicional: a perda dos 20 pontos já diferencia a vaga sem apagar as outras informações que ela revela.

**Salário, até 15 pontos**

- Valor ou faixa clara: 15
- Faixa muito ampla: 10
- “Compatível com o mercado”: 3
- “A combinar” ou ausente: 0

**Horário e escala, até 15 pontos**

- Horário e escala completos: 15
- Só horário comercial ou turno genérico: 8
- “A combinar” ou ausente: 0

**Local, até 10 pontos**

- Bairro e cidade: 10
- Só cidade: 6
- Região ampla: 3
- Ausente: 0

**Contrato e benefícios, até 10 pontos**

- Tipo de contrato: 5
- Benefícios listados: 5

**Data e atualidade, até 10 pontos**

- Data de publicação conhecida: 5
- Até 7 dias: mais 5
- De 8 a 15 dias: mais 4
- De 16 a 30 dias: mais 2
- Mais de 30 dias: mais 0
- Vaga com mais de 90 dias: nota total limitada a 49
- Vaga com mais de 180 dias: nota total limitada a 39

**Requisitos e atividades, até 10 pontos**

Avalia se o anúncio separa obrigatório de desejável e explica o trabalho real, em vez de usar só frases genéricas.

**Processo seletivo, até 10 pontos**

- Etapas listadas: 5
- Testes identificados: 3
- Número de perguntas ou tempo estimado: 2
- Se não houver teste nas etapas públicas, a interface diz “nenhum teste listado”, nunca “não tem teste”.

### Penalidades

- Informações contraditórias entre fontes: menos 10
- Mesma vaga duplicada sem indicar a fonte original: menos 5
- Republicação detectada sem avisar que é republicação: menos 10

### Leitura da Transparência

- 85 a 100: muito transparente
- 70 a 84: boa
- 50 a 69: parcial
- Abaixo de 50: pouca informação

## 3. Recomendação combinada

Não tirar uma média simples das duas notas.

| Match | Transparência | Recomendação |
|---:|---:|---|
| 75 ou mais | 70 ou mais | Vale se inscrever |
| 75 ou mais | 50 a 69 | Vale, mas confira o que está escondido |
| 75 ou mais | Abaixo de 50 | Cuidado: bom perfil, vaga mal explicada |
| 55 a 74 | 70 ou mais | Tentar se gostar da vaga e ajustar o currículo |
| Abaixo de 55 | Qualquer | Provavelmente pular |
| Trava eliminatória | Qualquer | Não atende requisito obrigatório |

Filtros pessoais podem mudar a recomendação. Exemplo: se a pessoa marcou “esconder empresa confidencial”, a vaga nem entra na lista principal, mesmo com Match alto.

## 4. Calibração com os links testados

Notas recalculadas pela fórmula, usando o perfil conhecido de Isabelle apenas para simulação de requisitos. Distância e turno não entraram no Match.

| Vaga testada | Match | Transparência | Leitura |
|---|---:|---:|---|
| Gupy, Damásio Motopeças | 82 | 73 | Vale se inscrever, mas salário não informado |
| Pandapé, ManpowerGroup | 82 a 91 | 59 | Bom perfil, empresa final e turno escondidos |
| InfoJobs/Indeed, Curicica | 90 | 66 | Match alto, vaga antiga e empresa final não identificada |
| RioVagas, Oswaldo Cruz | 86 | 72 | Recente e detalhada, mas empresa não identificada |
| LinkedIn, Jobbol | 68 | 34 | Experiência necessária, salário, data e empresa final escondidos |
| LinkedIn, Grupo Comolatti | 88 | 49 | Bom perfil, mas vaga de 2025 e sem salário |

## 5. O que a interface deve explicar

Cada nota precisa abrir uma explicação curta:

- **Você tem:** ensino médio, Excel, conferência e organização de estoque.
- **Falta ou está parcial:** experiência formal como estoquista.
- **A vaga esconde:** salário e tempo dos testes.
- **Alertas:** publicada há 17 dias, empresa final não identificada, mesma vaga encontrada em três sites.

A porcentagem sem explicação vira só um número bonito. A explicação é o produto.

## 6. Segundo teste da fórmula, 2026-12-06

| Vaga testada | Match | Transparência | Leitura |
|---|---:|---:|---|
| Gupy/Indeed, G2L Auxiliar de Operações | 68 a 78 | 46 | Recente e empresa identificada, mas salário, turno, contrato e etapas não apareceram na leitura |
| Gupy, Afya Assistente Administrativo | 86 | 39 | Bom perfil e etapas claras, mas publicação de 2025-03-19 e sem salário ou horário |
| InfoJobs, Auxiliar Conferente confidencial | 69 | 36 | Experiência necessária limita o Match; empresa, horário e etapas escondidos |
| RioVagas, Assistente Administrativo em Santíssimo | 90 | 74 | Recente, salário, horário e requisitos claros; empresa final não identificada |
| RioVagas, Auxiliar de Operações Logísticas hospitalar | 88 | 64 | Recente e detalhada, mas empresa não identificada e local só como Zona Sul |
| InfoJobs, Auxiliar de Logística em Bom Jardim | até 59, pendente | 49 | CNH A/B e residência local precisam de confirmação; publicação de 2026-08-28 |

Aprendizados do segundo teste:

- Empresa não identificada não deve ter teto adicional de Transparência. Uma vaga detalhada do RioVagas ficaria igual a uma vaga vaga e confidencial, apagando diferenças reais. O filtro pessoal resolve a preferência sem distorcer a nota.
- Requisito obrigatório desconhecido no perfil não é o mesmo que requisito ausente. CNH, residência e disponibilidade devem gerar pergunta de confirmação antes de aplicar a trava definitiva.
- Página que não entrega salário, turno, contrato ou etapas na leitura pública reduz a confiança da extração. O app deve dizer “não encontrado na página”, não afirmar que a empresa não informou em nenhum lugar.
- Datas diferentes para a mesma vaga em fontes diferentes devem ser mostradas como conflito de fonte, com a data mais antiga conhecida destacada.

## 7. Indicadores da pessoa candidata

O painel não deve premiar inscrição em massa. Ele deve mostrar esforço, retorno e qualidade das escolhas.

### Volume e funil

- Total de vagas inscritas: geral, últimos 7 dias e últimos 30 dias
- Em andamento
- Testes pendentes
- Entrevistas marcadas
- Propostas recebidas
- Encerradas, recusadas e sem retorno
- Banco de talentos

### Retorno e tempo

- Taxa de qualquer retorno
- Taxa de avanço de etapa
- Taxa de entrevista
- Taxa de proposta
- Tempo mediano até o primeiro retorno
- Candidaturas sem retorno há 7, 14 e 30 dias
- Tempo estimado gasto em formulários e testes

Taxas só devem usar candidaturas antigas o bastante para ter chance de retorno. Inscrição feita ontem não entra no denominador da taxa de retorno de 14 dias.

### Qualidade das escolhas

- Match médio das vagas inscritas
- Transparência média das vagas inscritas
- Percentual de inscrições com Match de 75 ou mais
- Percentual de inscrições em vagas com empresa identificada
- Percentual com salário informado
- Idade média da vaga no momento da inscrição
- Duplicadas evitadas
- Retorno por faixa de Match, para validar se a fórmula prevê avanço melhor que o acaso
- Retorno por fonte, cargo e empresa

### Alertas acionáveis

- Teste vencendo
- Entrevista próxima
- Candidatura parada há muito tempo
- Vaga encerrada ou republicada
- Prazo de inscrição terminando
- Mesma vaga encontrada em outro site

### Exemplo com dados conhecidos da Gupy

Em 2026-12-05, Isabelle tinha 175 candidaturas na Gupy: 48 em andamento, 6 em banco de talentos e 121 finalizadas. Como a Gupy não mostrava a data de inscrição de cada candidatura, não dava para calcular ritmo semanal nem tempo até retorno. O produto resolve isso registrando a data quando a pessoa marca “me inscrevi” ou importa a candidatura.
