# MVP: Vale a pena?

Data: 2026-12-06

## Promessa do MVP

A pessoa cola o link de uma vaga, importa o currículo em PDF e descobre, em menos de um minuto, se vale gastar tempo se inscrevendo.

O MVP não tenta agregar todas as vagas da internet. Ele analisa vagas que a pessoa já encontrou.

## Público inicial

Pessoas buscando vagas de entrada em logística e administração no Rio de Janeiro e Baixada Fluminense.

## Fluxo principal

1. Importar currículo em PDF.
2. Revisar e corrigir o perfil extraído.
3. Definir preferências: cidade, turno, salário mínimo, contrato e empresa confidencial.
4. Colar o link da vaga.
5. Ver o card com Match, Transparência, alertas e explicação.
6. Salvar, descartar ou marcar como inscrita.
7. Acompanhar status e indicadores no funil.

## P0: entra no MVP

### Entrada

- Colar link público da vaga
- Colar texto da vaga quando o link não puder ser lido
- Importar currículo em PDF
- Editar manualmente o perfil extraído

### Análise da vaga

- Cargo
- Empresa final e recrutadora, separadas
- Local
- Salário ou ausência de salário
- Horário e escala
- Tipo de contrato e benefícios
- Data de publicação conhecida, estimada ou desconhecida
- Requisitos obrigatórios e desejáveis
- Etapas e testes listados publicamente
- Nível de confiança da leitura

### Notas e explicação

- Match com o currículo
- Transparência da vaga
- Recomendação combinada
- O que a pessoa tem
- O que falta ou está parcial
- O que precisa confirmar
- O que a vaga esconde
- Alertas de vaga antiga, duplicada, empresa confidencial e requisito eliminatório

### Organização

- Salvar vaga
- Descartar vaga
- Marcar como inscrita, com data automática
- Status: salva, inscrita, teste, entrevista, proposta, encerrada, sem retorno
- Detectar duplicidade pelo mesmo link e por título/empresa/local muito parecidos

### Indicadores básicos

- Total de inscrições
- Inscrições nos últimos 7 e 30 dias
- Em andamento
- Testes e entrevistas pendentes
- Encerradas e sem retorno
- Sem retorno há 7, 14 e 30 dias
- Match e Transparência médios das vagas inscritas
- Percentual com empresa identificada e salário informado

### Privacidade mínima

- Explicar para que o currículo é usado
- Permitir apagar currículo e candidaturas
- Não vender dados pessoais
- Não mostrar ranking público de candidatos

## P1: logo depois do MVP

- Enviar print da vaga com leitura de imagem
- Alertas de prazo de teste, entrevista e candidatura parada
- Duplicidade entre sites diferentes
- Histórico de republicação
- Sugestões honestas de ajuste do currículo
- Exportar candidaturas
- Lembretes por e-mail
- Tempo estimado de testes quando houver dado público ou relatos suficientes de usuários

## Depois

- Buscar e agregar vagas automaticamente
- Importar perfil do LinkedIn
- Estimar salário de mercado
- Base colaborativa de testes, perguntas e tempo
- Versão para empresas ou recrutadores
- Plano pago

## Não entra

- Prometer chance de contratação
- Candidatar-se automaticamente pela pessoa
- Inventar data, salário, empresa ou tempo de teste
- Raspar LinkedIn contra os termos da plataforma
- Premiar inscrição em massa

## Critérios para considerar o MVP pronto

- Analisar corretamente a maioria dos links de um conjunto de teste com Gupy, InfoJobs, RioVagas, Pandapé e Indeed
- Quando não conseguir ler o link, oferecer colar o texto sem perder o fluxo
- Mostrar de onde veio cada informação importante
- Diferenciar dado confirmado, estimado e desconhecido
- Permitir corrigir perfil, vaga e status
- Registrar data de inscrição e retorno para os indicadores funcionarem

## Validação inicial

Testar com 10 pessoas do público inicial.

Perguntas principais:

- A pessoa entende a diferença entre Match e Transparência?
- O card muda a decisão de se inscrever ou pular?
- Ela confia nos alertas de empresa confidencial e vaga antiga?
- Ela volta para marcar retorno, teste ou entrevista?
- Qual informação ela procura primeiro no card?

Sinais de que vale continuar:

- Pessoas trazem links reais sem serem empurradas
- Usam o funil por mais de uma semana
- Dizem que evitaram vagas ruins ou testes longos
- Pedem análise de novas vagas espontaneamente

## Mapa de fontes para agregar depois

### Prioridade para logística e administração no RJ

1. **Sólides Jobs**: possui MCP oficial e gratuito para consultar vagas públicas com IA. Validar se o uso dentro de um produto comercial é permitido.
2. **Gupy e Pandapé/InfoJobs**: páginas de empresas e recrutadoras, com etapas e requisitos mais estruturados.
3. **Vagas.com e Catho**: portais generalistas grandes. Buscar parceria ou API oficial; APIs de terceiros não equivalem a autorização da fonte.
4. **RioVagas e Trabalha Brasil**: volume local e operacional, mas empresa final frequentemente não identificada e qualidade variável.
5. **Indeed, Jooble, Adzuna e Careerjet**: agregadores com muita duplicidade. Úteis para descoberta, fracos como fonte única da verdade.
6. **LinkedIn**: analisar link enviado pela pessoa; não raspar em escala.

### Outras fontes possíveis

- Portais: Empregos.com.br, BNE, Curriculum.com.br e Netvagas
- Locais e nichos: TrampoRJ, Sine/Carteira de Trabalho Digital, CIEE e Nube para estágio e aprendizagem
- ATS e páginas de carreira: Recrutei, Abler, JobConvo, InHire, 99jobs, Reachr, Greenhouse, Lever, Workable e SmartRecruiters

### Regra de agregação

Analisar um link enviado pela pessoa é diferente de copiar e republicar vagas em escala. Antes de agregar, validar termos, permissão, atribuição, atualização, remoção de vagas encerradas e deduplicação entre fontes.

## Teste de links: Vagas.com e Sólides, 2026-12-06

| Fonte e vaga | Match | Transparência | Leitura |
|---|---:|---:|---|
| Vagas.com, Grupo Bimbo, Ajudante de Entrega | 62 | 50 | Empresa, local, benefícios e data aparecem; salário, horário, contrato e etapas não apareceram na leitura |
| Vagas.com, UVA, Assistente Administrativo | 88 | 47 | Bom perfil, mas salário, horário, contrato, bairro e etapas não apareceram |
| Sólides, Suporte Distribuidora, Auxiliar de Estoque | 82 a 90 | 46 | Recente e atividades claras, mas sem requisitos formais, salário, horário, contrato ou etapas na leitura |
| Sólides, Grupo DDM, Assistente Administrativo | 92 | 54 | Requisitos e benefícios claros; salário, horário, contrato e etapas não apareceram |

Conclusão: as duas fontes entregam empresa, local e data estruturada. O gargalo continua sendo salário, turno, contrato e processo seletivo. O card deve dizer “não encontrado na página lida” e baixar a confiança da extração, sem afirmar que a empresa não informou em nenhum canal.
