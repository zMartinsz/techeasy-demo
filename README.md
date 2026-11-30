# TechEasy Clínica — demonstração para a persona

Página interativa do TCC do **Curso Técnico em Administração** que simula a reunião comercial em que a TechEasy apresenta sua solução para a persona **Carlos Mendes**, dono de uma clínica com 3 médicos e 2 recepcionistas.

> Projeto acadêmico. A TechEasy, a Clínica Mendes, os pacientes e todos os valores são fictícios ou premissas do plano de negócios.

## O que a página mostra

| Etapa | Conteúdo | O que demonstrar à banca |
|---|---|---|
| 1. Abertura | Proposta personalizada para o Carlos | A venda começa pela dor do cliente, não pelo produto |
| 2. O que ouvimos | Diagnóstico com números: 160 faltas/mês, R$ 24 mil em consultas não realizadas, 27 h/mês ao telefone | Etapa "Diagnóstico" do processo de entrega |
| 3. Demonstração | Sistema simulado: agenda, confirmação automática, lista de espera, pacientes, financeiro e painel | Clique em **Enviar confirmações** e depois em **Oferecer a vaga**; troque o perfil para mostrar o controle de acesso (LGPD) |
| 4. Retorno | Calculadora de retorno com cenários pessimista, base e otimista | Mude as premissas ao vivo se a banca perguntar "e se…?" |
| 5. Proposta | Preços, cronograma de 30 dias e compromissos de LGPD | Modelo de negócio na prática |
| 6. Próximo passo | Piloto gratuito de 60 dias com meta de faltas abaixo de 17% | Estratégia para uma marca nova conquistar o primeiro cliente |

Navegue com os botões ou com as setas **←** e **→** do teclado. Cada etapa tem link próprio (ex.: `index.html#s-demo`).

## Como publicar no GitHub Pages

1. Crie um repositório público, por exemplo `techeasy-demo`.
2. Envie os arquivos `index.html` e `README.md` para a raiz do repositório (botão **Add file → Upload files**).
3. Vá em **Settings → Pages**, em *Source* escolha **Deploy from a branch**, branch `main`, pasta `/ (root)` e salve.
4. Em 1 ou 2 minutos o site fica disponível em `https://SEU-USUARIO.github.io/techeasy-demo/`.
5. Coloque esse endereço no slide **Próximos passos** da apresentação.

A página é um único arquivo, sem bibliotecas externas: funciona também offline, abrindo o `index.html` direto no navegador (bom plano B se a internet da sala falhar).

## Roteiro sugerido (4 minutos)

1. **Abertura (20 s)** — "Imaginem que estamos na sala do Carlos."
2. **O que ouvimos (40 s)** — destacar os R$ 24 mil/mês em consultas não realizadas.
3. **Demonstração (1 min 30 s)** — enviar confirmações → um paciente pede para remarcar → oferecer a vaga à lista de espera → abrir uma ficha como Recepção (bloqueada) e como Médica (liberada) → mostrar o registro de acessos → fechar o caixa → painel.
4. **Retorno (40 s)** — mostrar o cenário pessimista: mesmo assim a implantação se paga em cerca de 3 meses.
5. **Proposta e piloto (30 s)** — R$ 3.500 de implantação + R$ 390/mês; piloto de 60 dias.

## Premissas da calculadora

- 800 agendamentos/mês, ticket médio de R$ 150 e 20% de faltas.
- Margem da clínica de 40% sobre a consulta (descontado o repasse ao médico).
- 2 minutos de ligação por confirmação; hora da recepção a R$ 20.
- Mensalidade de R$ 390 e implantação de R$ 3.500.
- Ganho = consultas recuperadas × ticket × margem + horas economizadas × custo da hora.

## Fontes

- Sebrae — Pequenos negócios somam 24 milhões de empresas ativas (2026).
- Cetic.br — TIC Empresas 2025, indicador G2 (uso de ERP por porte).
- Botdesigner/FBH, via BNews (2024) — no-show médio de cerca de 20% em hospitais privados.
- Medicina S/A — pesquisa Conclínica: 42,2% das clínicas privadas têm dificuldade para confirmar consultas.
- PMC4659257 — Lembrete por SMS para reduzir o absenteísmo em consultas.
- Lei nº 13.709/2018 (LGPD), arts. 11 e 52.
