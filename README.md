# CRM do Vendedor — ferramenta gratuita Tá ConferidoPro

Ferramenta gratuita e separada para vendedor de consórcio (antes era o mini-CRM dentro do ContemplaPro, rota `#/comissoes`). Entra na seção "Ferramentas gratuitas" do site da Tá ConferidoPro, ao lado do ImobPro do corretor e do Fluxo de Caixa PF/PJ.

## Telas

- **Painel** — leads ativos, retornos de hoje/atrasados, comissão prevista e recebida no mês, conversão lead → venda, metas do mês (crédito, cotas, comissão), comissões resolvido × pendente, agenda de retornos e alertas.
- **Leads** — funil Novo → Qualificação → Simulação → Negociação → Fechado/Perdido, filtro por etapa, busca, próxima ação, data de retorno, mensagem de WhatsApp pronta por etapa (um a um), avançar etapa e "Virou venda" (abre a venda pré-preenchida).
- **Vendas e comissões** — venda com administradora, crédito, grupo/cota, status (ativa/atrasada/contemplada/cancelada); parcelas de comissão geradas por modelo de percentuais (Carro 2×1,5%, Imóvel parcelinha 5×0,6%, Imóvel Select 3×1% ou personalizado); conferir parcela recebida (marca divergência se o valor difere do previsto), pós-venda com assembleia, último contato e registro de contato; WhatsApp de assembleia e de atraso prontos.
- **Tarefas e alertas** — geradas sozinhas: retorno vencido/hoje, parcela de comissão vencida a conferir, assembleia nos próximos 7 dias, cliente sem contato há 30+ dias, cliente em atraso.
- **Ajustes** — metas, textos das mensagens prontas ({nome}, {valor}, {data}), backup exportar/importar (JSON), exportar Excel (CSV que abre no Excel), senha opcional do aparelho com código de recuperação, restaurar exemplo e começar do zero.

## Regras

- Grátis, sem cadastro, sem login e sem nuvem: **dados só neste aparelho** (localStorage). Aviso visível no Painel e em Ajustes: antes de trocar de celular/computador, exportar o backup.
- Senha é opcional. Ao criar/trocar, gera um **código de recuperação mostrado uma única vez**; sem senha e sem código, não há como abrir (os dados continuam no aparelho, mas travados). Senha e código são guardados só como hash SHA-256 com sal.
- WhatsApp sempre mensagem pronta, conferida e enviada **um a um** pelo vendedor. Nada de disparo em lote.
- Vem com dados de exemplo (5 leads, 3 vendas) para demonstração; "começar do zero" apaga tudo.
- PWA instalável (ícone na tela inicial) e funciona offline após a primeira abertura. Celular retrato (menu embaixo) e PC (menu lateral).

## Limitações honestas

- Sem nuvem/sincronização: trocar de aparelho sem backup = perde os dados. É o argumento para o produto pago.
- Backup importado substitui os dados atuais (não mescla).
- Parcelas de comissão previstas 5 dias após cada mês da venda; editar a venda regenera as parcelas mantendo as recebidas pelo número.
- Excel é CSV com separador `;` (abre direto no Excel em português), não .xlsx.
- Não integra com o ContemplaPro pago: quem migrar começa a base lá (importação pode ser feita na implantação).

## Publicação (GitHub Desktop → Vercel)

Nome conferido em 2026-12-18: **`crm-vendedor.vercel.app` já é de outra pessoa — não divulgar esse endereço.** Sugestão livre na checagem: repositório/projeto **`crm-vendedor-taconferidopro`** (endereço esperado `crm-vendedor-taconferidopro.vercel.app`; confirmar na tela da Vercel, pois disponibilidade muda).

1. Criar repositório público `crm-vendedor-taconferidopro` no GitHub (sem README/gitignore/licença).
2. Clonar no GitHub Desktop.
3. Copiar o **conteúdo** de `crm-vendedor.zip` para dentro da pasta do clone.
4. Commit na `main` + Push origin.
5. Na Vercel: Add New → Project → importar o repositório → Deploy (sem build, é site estático).
6. Conferir o link ao vivo e só então ligar o botão na seção "Ferramentas gratuitas" do site.

Commit sugerido: `CRM do Vendedor ferramenta gratuita`

## Auditoria 2026-12-19 — primeiro acesso
- No primeiro acesso (sem dados salvos e sem senha), abre a tela de boas-vindas explicando: dados só neste aparelho, clientes de exemplo, criar senha (opcional), código de recuperação mostrado uma única vez e o aviso de que sem senha e sem código não há como abrir.
- Botões: **Criar minha senha agora** ou **Entrar sem senha por enquanto** (dá para criar depois em Ajustes → Senha do aparelho). Quem já usa não vê a tela de novo.
- Tela de senha explica que é a senha criada neste aparelho e que o esquecimento se resolve com o código de recuperação.
- Cache `crm-vendedor-v2-primeiro-acesso`.

## Demonstração individual 2026-12-21 — sem senha
- Links do site: `?demonstracao=1&modelo=especialista` (ContemplaPro Especialista) e `?demonstracao=1&modelo=autonomo` (CRM do Vendedor Autônomo).
- A demonstração abre direto, sem login, sem tela de boas-vindas e sem pedir/oferecer senha, igual às outras demonstrações.
- Usa somente dados de exemplo em memória: não lê nem altera os dados reais nem a senha da ferramenta gratuita salvos no aparelho; fechar/atualizar volta ao exemplo.
- Em Ajustes da demonstração não há backup, senha nem apagar dados.
- A ferramenta gratuita aberta sem `demonstracao=1` continua igual, com senha opcional do aparelho.
- Cache `crm-vendedor-v5-demonstracao-sem-senha`.
- Analisar IA PRO de modelo somente na demonstração: botão flutuante, focos, pergunta opcional respondida com dados de exemplo, prioridades, Executar no modelo, texto pronto/WhatsApp manual e selo de demonstração. Não aparece na ferramenta gratuita.
- Cache `crm-vendedor-v6-demonstracao-ia-modelo`.

## Fase 1 automações 2026-12-23 — fila Hoje (v9, local, não publicada)
- **Fila única "Hoje precisa de você"** no Painel (5 primeiros, resto em "ver detalhes") e completa na aba Tarefas, priorizada: promessa vencida → cliente em atraso → retorno atrasado/hoje → comissão a conferir → assembleia → sem contato 30+ dias → backup atrasado. Substitui Agenda de retornos e Alertas do Painel (sem duplicar).
- Cada cartão: **Aprovar / Editar / Ignorar** (ignorar lembra amanhã, gravado no aparelho) + atalhos diretos WhatsApp (manual, um a um) e Ligar. O cartão diz o que o Aprovar faz antes do toque. Aprovar nunca envia mensagem sozinho e nunca marca comissão recebida sem a pessoa confirmar/corrigir o valor.
- **Próxima ação sugerida ao avançar etapa**, com data de retorno sugerida por etapa (editável).
- **Tentativa e promessa**: última tentativa e promessa (data + o que prometeu) no lead e promessa de pagamento na venda. Com promessa marcada, o item sai da fila até a data; vencida, volta no topo. Promessa não marca nada como pago.
- **Aviso de backup atrasado** na fila (ferramenta gratuita com dados reais; nunca exportou ou último há mais de 7 dias). Exportar marca a data do último backup. Demonstração não tem backup nem IA na ferramenta gratuita — Analisar IA PRO de modelo continua só na demonstração individual.
- Cache `crm-vendedor-v9-fila-hoje`; marcador oculto `crm-vendedor-v9-fila-hoje` no HTML. Nenhum arquivo para deletar.

## Correção auditoria 2026-12-24 — demonstrações por público (v10, local, não publicada)
- **Especialista em consórcio** (`?demonstracao=1&modelo=especialista`, nunca "vendedor de consórcio"): dados de exemplo com linguagem de carta — carta pretendida, simulação da carta, grupo/cota, assembleia, metas de cartas; mensagens prontas e IA de modelo falam de carta/assembleia.
- **Vendedor autônomo** (`?demonstracao=1&modelo=autonomo`): dados de exemplo próprios e genéricos — produto/serviço, proposta (etapa "Proposta", não "Simulação"), retorno, entrega/próximo contato, venda e comissão (modelos 10%, 5%+5%, recorrente 3×8%); nenhum termo de consórcio (sem carta, assembleia, cota, grupo, administradora ou crédito) nas telas, formulários, mensagens prontas, fila Hoje e IA de modelo.
- Banner de demonstração permanente em todas as abas; sem login/senha; dados só em memória (não lê nem altera dados reais nem a senha da ferramenta gratuita).
- Ferramenta gratuita sem `demonstracao=1` continua igual: consórcio, senha opcional do aparelho e **sem IA**.
- Cache `crm-vendedor-v10-demos-por-publico`; marcador oculto igual no HTML. Nenhum arquivo para deletar. Clone `crm-vendedor-taconferidopro`, link não muda.

## Correção auditoria 2026-12-26 (v12) — comissão a receber no mês
- "Comissão a receber no mês" (KPI e meta) conta só parcela prevista no mês ainda não recebida; a já recebida fica em "comissão recebida no mês". Autônomo no exemplo: R$ 1.983 previstas no mês − R$ 445 recebidos = **R$ 1.538 a receber no mês**; a receber no total continua R$ 1.983 (rotulado "no total" no Painel/IA para não confundir com o mês).
- Banner da demonstração: nada fica salvo e nada é enviado (a demonstração roda só em memória; a ferramenta gratuita salva só neste aparelho).
- Cache `crm-vendedor-v12-a-receber-mes`; marcador oculto igual no HTML. Nenhum arquivo para deletar.
