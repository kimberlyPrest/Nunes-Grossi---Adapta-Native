# Roteiro da leva T7 — Ensaio real e aceite da Fase 1

**Projeto:** Central do Fluxo Comercial N&G · **Fase 1 — Primeira jornada viva**
**Emitido em:** 10/11/2026 · **Revisado em:** 26/11/2026 (T4.00 e T4.03 concluídas — J6 na versão 2)
**Sistema em produção:** v0.0.65 do Skip · bundle `index-YqC7kbNV.js`
**Endereço:** https://central-do-fluxo-comercial-ng-bf9f0.goskip.app
**Base:** SPEC-1-007 (`04_fase-atual/specs/SPEC-1-007-ensaio-real-e-aceite.md`) e `04_fase-atual/fase.md`
**Dono da condução:** Louise · **Ensaio J6:** Isabelle + pós-venda Saúde · **Ensaio J3:** Sheyla · **Aceite:** Viviane

> Esta leva é feita por **pessoas**, não pelo Maestro. Nada aqui é implementação nova: o que surgir de ajuste vira anotação para a Fase 2.

> **O que mudou nesta revisão (26/11):** a revisão dos fluxos **foi aplicada e concluída** (T4.00 e T4.03). A **J6 está na versão 2**, com **36 itens e 26 obrigatórios** (era 33/24): a etapa 6 passou a pedir **telefone e e-mail dos beneficiários** — são **5 obrigatórios** ali, não 3 — e a etapa 9 ganhou o **acompanhamento dos acessos de APP/Portais** como item **opcional**. A J3 não mudou (7 etapas, 25 itens, 20 obrigatórios). Entrou também a **NG-2026-000010**, criada no teste de 26/11, que já nasceu na versão 2 — agora são **10 oportunidades** a arquivar. **Atenção:** oportunidade aberta **antes** de 26/11 continua com o checklist antigo (33 itens, 3 obrigatórios na etapa 6). Nos ensaios, abra uma **oportunidade nova**.

---

## 1. Onde o sistema está hoje (conferido no banco de produção em 26/11)

| Item | Estado real |
|---|---|
| Tasks | **30 de 35 concluídas (86%)** — não resta task técnica; falta só esta leva T7 |
| Contas cadastradas | 6, **todas de teste**: Louise Faraguti (Admin), viviane (Admin), eva.pereira (Gestor), "colaborador saude", "colaborador seguros", "Pós Venda" — **nenhuma pessoa real ainda** |
| Clientes | 3: NUNES & GROSSI (**10 oportunidades**), EMPRESA TESTE COM LETRAS (0), ILLUME MARKETING (arquivado) |
| Oportunidades | **10**, todas no CNPJ da própria corretora — são de teste |
| Situação delas | **5 Concluída · 2 Perdida · 3 Em andamento** |
| Fluxos ativos | Genérico (5 etapas, v1) · Seguro Empresarial — Porto Seguro (7, v1) · Saúde PME 3 a 29 vidas (**12 etapas, v2, 36 itens/26 obrigatórios**) |
| Painel hoje (out/2026) | 5 ganhas · R$ 10.572,50 · 2 perdidas · R$ 5.000,00 · **3 em andamento · R$ 3.002,00** |
| Painel hoje (nov/2026) | 0 ganhas · 0 perdidas · **3 em andamento · R$ 3.002,00** |

---

## 2. Travas antes de começar

Resolva nesta ordem. Se alguma não estiver resolvida, o ensaio mede a coisa errada.

| # | Trava | Por que trava | Quem resolve |
|---|---|---|---|
| 1 | **Isabelle, Sheyla e a pessoa do pós-venda Saúde não têm conta** | Sem usuário real não existe "ensaio com pessoas reais" (CA-1-29) | Viviane define perfil/função/equipe; Louise cadastra (T7.01) |
| 2 | **D-18 (Supabase Pro, ~US$ 25/mês) não decidida** | É item de aceite (CA-1-30) — e o banco **pausou sozinho em 25/11** no plano free, deixando o sistema com a tela vazia até alguém restaurar | Viviane |

**1. T4.00 — revisão de J6 e J3 — CONCLUÍDA em 25/11.** Isabelle revisou a J6 (9 das 12 etapas aprovadas; pediu telefone e e-mail na etapa 6 e o acompanhamento de acessos na etapa 9) e Sheyla aprovou a J3 inteira sem mudança. **Aplicada e concluída em 26/11 (T4.03)** — a J6 está na **versão 2**. A ordem antiga ("revisar antes de ensaiar") foi cumprida: o ensaio agora roda sobre o fluxo revisado.

**3. NG-2026-000008 parada na etapa 12 — RESOLVIDA em 16/11.** A etapa 12 foi concluída de verdade pela conta "Pós Venda": a oportunidade saiu de *Ganha — em finalização* para **Concluída**, com as 12 etapas fechadas e a linha do tempo registrando quem concluiu e quando. Isso já vale como evidência da **parte mecânica da J6** (etapas, ganho na 11, passagem para o pós-venda, fim na 12). O ensaio com pessoas reais (trava 1) continua necessário para a CA-1-29, mas o caminho já está provado ponta a ponta.

**Perfil/função a definir (não invente — é regra de negócio):** Isabelle na Saúde e Sheyla em Seguros entram como *Colaborador+Comercial* ou *Gestor+Comercial*? A diferença é grande: Gestor vê as oportunidades da equipe inteira e pode arquivar; Colaborador vê só as suas, as que participa e a fila. A pessoa do pós-venda Saúde é *Colaborador + Pós-venda* em *Saúde e Odonto* (é o que a fila da etapa 12 exige — a conta de teste "Pós Venda" já está exatamente assim).

---

## 3. T7.01 — Cadastrar os usuários reais e arquivar os testes
**Quem:** Louise · **Tempo:** ~40 min · **Onde:** tela **Usuários** e ficha de cada oportunidade

### 3.1 Cadastrar as pessoas
1. Entre como Louise Faraguti. Menu lateral → **Usuários**.
   **Esperado:** a lista com as 6 contas e o botão **Convidar usuário** no topo.
2. **Convidar usuário** → nome completo, e-mail corporativo, telefone, **perfil**, **função**, equipe(s) → enviar.
   **Esperado:** "Convite enviado com sucesso!" e a pessoa aparece na lista com etiqueta **Pendente**.
3. Repita para Isabelle, Sheyla e a pessoa do pós-venda.
4. Cada convidado abre o e-mail, clica no link e define a senha em **/definir-senha**.
   **Esperado:** entra no sistema e cai em **Minha fila**.
   **Se não chegar:** na lista, botão **Reenviar** ao lado do nome.

### 3.2 Arquivar as 10 oportunidades de teste
5. Menu **Oportunidades** → filtro de situação **Todas as situações**.
   **Esperado:** as **10** (NG-2026-000001 a 000010), todas do cliente NUNES & GROSSI CORRETORA DE SEGUROS LTDA.
   > A **NG-2026-000010** foi criada no teste da T4.03 em 26/11 e já nasceu na **versão 2** do fluxo (36 itens). Ela também é de teste e entra no arquivamento.
6. Abra cada uma → botão **Arquivar** (canto superior direito da ficha) → escreva o motivo ("oportunidade de teste da Fase 1") → confirmar.
   **Esperado:** a etiqueta de situação vira **Arquivada**; nada é apagado; a linha do tempo ganha "Oportunidade Arquivada".
   **Sobre a NG-2026-000008:** ela foi **concluída em 16/11** e serve de evidência da J6 — **não arquive** antes de tirar o print da ficha concluída e da linha do tempo. Depois do print, pode arquivar junto com as outras.
   > **Atenção com a NG-2026-000005:** ela está em andamento e foi aberta **antes** de 26/11, então tem o checklist antigo (**33 itens**) e a etapa 6 com **3 obrigatórios**. Isso é o esperado. Se você quiser uma prova da versão nova antes de arquivar, abra-a e confira que a etapa 6 tem **6 itens** (não 8) — é a diferença entre v1 e v2 funcionando como desenhado.

### 3.3 Provar que saíram da operação (regressão do T7.01)
7. Entre com **colaborador saude** → **Minha fila**.
   **Esperado:** as duas seções vazias, com a mensagem amigável (nada de tela em branco).
8. Entre com **colaborador seguros** → **Minha fila** → mesma coisa.
9. Abra o **Painel** (mês 11/2026).
   **Esperado:** "Em andamento" com **0** — antes de arquivar eram **3** (R$ 3.002,00).
   > O valor de R$ 3.002,00 vem das três em andamento: 1.500 + 1.500 + 2,00 (a NG-2026-000010 foi criada no teste com valor de 2,00).
10. Volte à **lista de oportunidades** com filtro **Arquivada**.
    **Esperado:** as **10** aparecem lá — arquivar não apaga.

**Evidência para a tabela:** print do Painel em 0 (passo 9) + print da lista filtrada em Arquivada (passo 10).

**Guarde antes de arquivar (evidência da CA-1-29 pela NG-2026-000008):** print da ficha concluída (selo **Concluída**, as 12 etapas marcadas) e da linha do tempo com "Etapa concluída: Boas-vindas e implantação — Concluída por Pós Venda" e "Fluxo finalizado — Oportunidade Concluída".

**Consulta de conferência (opcional, no SQL Editor do Supabase — cole UMA vez):**

```sql
select 'oportunidades', count(*)::text from oportunidades
union all
select 'em andamento', count(*)::text from oportunidades where situacao = 'Em andamento'
union all
select 'concluidas', count(*)::text from oportunidades where situacao = 'Concluída'
union all
select 'perdidas', count(*)::text from oportunidades where situacao = 'Perdida'
union all
select 'arquivadas', count(*)::text
  from oportunidades where situacao = 'Arquivada'
union all
select 'usuarios ativos', count(*)::text
  from profiles where situacao = 'ativo';
```

---

## 4. T7.02 — Ensaio J6 (Saúde PME 3 a 29 vidas), com passagem para o pós-venda
**Quem:** Isabelle (comercial) + pessoa do pós-venda Saúde · **Tempo:** ~1h · **Prova:** CA-1-29 (J6)

> Use uma oportunidade **de verdade** (ou um caso real recente, com dado mascarado). Plano B da SPEC: o caso da Hauric, do vídeo.

1. Isabelle entra → botão **Nova oportunidade** (topo; no celular é o botão flutuante).
   Preencha: cliente (existente ou **Novo cliente**), produto **Saúde PME 3 a 29 vidas**, operadora **SulAmérica**, responsável comercial = Isabelle, **origem**, valor estimado, data prevista (dd/mm/aaaa).
   **Esperado:** a ficha abre com **12 etapas** na trilha e a etapa 1 **Lead** como atual.
   **Se aparecer aviso amarelo de "fluxo genérico":** pare — o produto/operadora não casaram com o modelo. É defeito, anote o protocolo.
2. Etapas 1 a 5 (Lead, Qualificação, Cotação multioperadora, Comparativo enviado, Negociação): preencha os itens e clique **Concluir etapa** em cada uma.
   **Esperado:** a trilha avança uma por vez; a etapa concluída mostra quem concluiu; a próxima vira atual.
   **Truque de prova (teste 6):** na etapa 2, tente concluir antes de preencher os obrigatórios → o sistema lista o que falta, com os nomes dos itens.
3. Etapa 6 **Documentação para implantação** — a etapa crítica (e a que mudou em 26/11):
   - Clique **Concluir etapa** sem preencher nada.
     **Esperado:** recusa nomeando os **5 obrigatórios**: *Cartão CNPJ, Contrato social, Documentos dos beneficiários*, **Telefone dos beneficiários** e **E-mail dos beneficiários**.
     > Se a ficha for de uma oportunidade aberta **antes** de 26/11, ela tem só **3** obrigatórios aqui (o checklist antigo). Para o ensaio valer da versão nova, **abra uma oportunidade nova** — se ela recusar listando só 3, é defeito: anote o protocolo.
   - Nos 3 de documento, botão **Anexar arquivo** → escolha o arquivo.
   - Nos dois novos, digite um telefone e um e-mail de teste nos campos de texto.
   - **Concluir etapa** de novo.
     **Esperado:** agora avança.
   > **O que a Isabelle pediu e está aqui:** telefone e e-mail dos beneficiários ficaram como **dois itens separados**, e os dois **travam** a etapa — era o "ficou pendente somente telefone e e-mail" da revisão dela.
4. Etapas 7 a 10 (Digitação no portal, Assinatura e críticas, Primeiro boleto, Cancelamento do plano anterior).
   > **Na etapa 9 (Primeiro boleto)** há um item novo da revisão da Isabelle: **"Acompanhamento dos acessos de APP/Portais conferido"**. Ele é **opcional** — marque se fizer sentido, e confirme que a etapa conclui **sem** ele. Se o sistema exigir esse item para avançar, é defeito: ele foi criado como opcional de propósito.
5. Etapa 11 **Fechamento**:
   - Marque **Registro feito no Quiver** e preencha **Mensalidade fechada**.
   - **Concluir etapa**.
     **Esperado:** abre sozinho o modal de **confirmação de ganho** — e ele **exige** seguradora, valor e nº da proposta/apólice. Preencha e confirme.
     **Esperado:** situação vira **Ganha — em finalização**, a ficha mostra a **data do ganho**, e a etapa 12 vai para a fila.
6. Na mesma hora, a pessoa do **pós-venda Saúde**:
   - Olha o **sino** no topo.
     **Esperado:** aviso "Nova oportunidade na fila (NG-…)".
   - Abre a oportunidade → **Minha fila**, seção **Fila da minha equipe** → **Assumir etapa** → preenche os 2 itens → **Concluir etapa**.
     **Esperado:** situação **Concluída**; a linha do tempo mostra cada passo com nome e horário.
7. Abra a **linha do tempo** e role do começo ao fim.
   **Esperado:** criação, cada etapa concluída, o ganho confirmado e a passagem para o pós-venda — todos com autor e data/hora.

**Evidência:** protocolo da oportunidade + prints da etapa 6 recusando (**com os 5 obrigatórios nomeados**, incluindo telefone e e-mail), do modal de ganho, do sino do pós-venda e da linha do tempo.

---

## 5. T7.03 — Ensaio J3 (Seguro Empresarial — Porto Seguro)
**Quem:** Sheyla · **Tempo:** ~45 min · **Prova:** CA-1-29 (J3)

> A J3 tem **7 etapas**. A etapa 5 (**Registro no Quiver — pendente**) é a etapa de ganho do fluxo: ao concluí-la, a oportunidade vira **Ganha — em finalização** e **continua** para a 6.
>
> Esta é a J3 **como a Sheyla a aprovou em 25/11** — ela revisou as 7 etapas e não pediu nenhuma mudança, então o ensaio roda sobre o fluxo que ela validou. Se algo aqui não bater com o que ela conhece do dia a dia, é anotação para a Fase 2, não defeito.

1. Sheyla entra → **Nova oportunidade** → cliente real, produto **Seguro Empresarial**, seguradora **Porto Seguro**, responsável = Sheyla, origem, valor, data prevista.
   **Esperado:** ficha com **7 etapas**, etapa 1 **Coleta de dados do risco** atual.
2. Etapa 1 (9 itens, 7 obrigatórios) e etapa 2 **Cotação**.
3. Etapa 3 **Cotação enviada** e etapa 4 **Elaborar proposta**.
4. Etapa 5 **Registro no Quiver — pendente** → itens + **Concluir etapa**.
   **Esperado:** abre o modal de ganho (é a etapa de ganho); confirme → **Ganha — em finalização**, data do ganho na ficha.
5. Etapa 6 **Aguardando apólice** → concluir.
6. Etapa 7 **Apólice emitida** (4 itens, 3 obrigatórios) → concluir.
   **Esperado:** situação **Concluída**.
7. Confira no **Quadro** que o cartão dela esteve na coluna certa ao longo do caminho (isso alimenta o teste 12).

**Evidência:** protocolo + print da etapa 5 virando "Ganha — em finalização" e do fim em "Concluída".

---

## 6. T7.04 — Os 13 testes de aceite, com evidência
**Quem:** Louise · **Onde:** sistema em produção · **Prova:** CA-1-28

> Faça depois dos dois ensaios: o teste 13 depende dos números que vocês acabaram de produzir. **Antes de começar, tire um print do Painel** (é a coluna "antes").

| # | O que fazer | O que deve acontecer |
|---|---|---|
| 1 | Entrar como **colaborador** e procurar **Usuários** e **Configurações** no menu; depois digitar `/usuarios` no endereço | Não aparecem no menu; por endereço direto, tela **"sem acesso"** |
| 2 | **Novo cliente** com CNPJ inválido (ex.: `11.111.111/1111-11`) | Recusa, com mensagem em português |
| 3 | **Novo cliente** com o CNPJ que já existe (`06.062.276/0001-80`) | Avisa que já existe e oferece **"Abrir a ficha do cliente existente"** |
| 4 | **Nova oportunidade** → produto **Saúde PME 3 a 29 vidas** + operadora **SulAmérica** | Nascem as **12 etapas** da J6, com a etapa 1 atual e o responsável comercial; a ficha mostra **"Versão 2 do fluxo"** |
| 5 | **Nova oportunidade** → produto **Saúde PME 30 a 99 vidas** (não tem fluxo próprio) | Usa o **fluxo genérico** (5 etapas) e a ficha mostra o **aviso amarelo** explicando |
| 6 | Na etapa **Documentação para implantação** (J6), tentar **Concluir etapa** sem o cartão CNPJ | Recusa e nomeia os itens que faltam — **incluindo Telefone e E-mail dos beneficiários** (5 obrigatórios na versão 2) |
| 7 | Anexar um documento na J6 e entrar como **colaborador seguros** (`louise.corretorang@gmail.com`): abrir a ficha pelo endereço direto e tentar baixar o arquivo | **"sem acesso"** na ficha e o documento não abre |
| 8 | Concluir a **etapa 11** da J6 | Vai para a fila do pós-venda **e** o sino de quem é da fila mostra o aviso |
| 9 | Numa oportunidade em andamento, **Voltar etapa** sem escrever o motivo; depois escreva | Sem motivo não deixa; com motivo, ele aparece na **linha do tempo** |
| 10 | **Marcar como perdida** sem escolher motivo | Botão não libera; se forçar, "Selecione obrigatoriamente um motivo de perda" |
| 11 | Como **colaborador**, abrir uma oportunidade e procurar excluir | Não existe botão de excluir (**nem o Arquivar**, que é só de Admin/Gestor) |
| 12 | Abrir o **Quadro** e comparar com a ficha | O cartão está na coluna da **etapa atual** |
| 13 | Abrir o **Painel** e comparar com os ensaios | Ganhas e perdidas do mês batem em **quantidade e valor**; clicar no número abre a lista exata |

**Evidência por linha:** print da tela + protocolo. Na 13, print do Painel antes e depois.

**Atenção no teste 2:** se usar o CNPJ alfanumérico oficial (`00.000.000/E08G-12`), o nono caractere é **zero**, não a letra **O** — com "EO8G" o sistema recusa, e isso é o comportamento correto.

---

## 7. T7.05 — D-18, demonstração e aceite
**Quem:** Viviane · **Prova:** CA-1-30

1. **D-18:** decidir a contratação do **Supabase Pro** (~US$ 25/mês) para uso em produção. Registrar a decisão com data.
2. **Demonstração** (roteiro de 5 pontos, em `04_fase-atual/fase.md`):
   - Login com a identidade da N&G, cada pessoa com o seu acesso.
   - Cadastro de cliente pelo CNPJ, com contatos e origem.
   - **Nova oportunidade**: cliente + produto + operadora → as 12 etapas da J6 aparecem com o checklist.
   - Documento anexado, item marcado, etapa concluída → a oportunidade **aparece sozinha** na fila do pós-venda.
   - **Quadro** por etapa e **Painel** com em andamento, ganhas e perdidas do mês.
3. **Aceite** registrado no grupo do projeto ou na Jornada de Execução (print ou mensagem arquivada).

---

## 8. Se não bater — o que cada sintoma significa

| Você vê | Significa | O que fazer |
|---|---|---|
| "sem acesso" onde deveria entrar | Conta com perfil/equipe errada | Confira o perfil na tela Usuários; não é defeito do fluxo |
| A ficha abre "Ganha — em finalização" e não sai disso | Falta concluir a etapa 12 (pós-venda) — é o desenho, não um bug | Concluir a etapa 12 (a NG-2026-000008 já passou por isso em 16/11) |
| O Painel mostra número de "em andamento" maior do que você esperava | "Em andamento" **inclui** "Ganha — em finalização" (definição da SPEC-1-006) | Confira somando as duas situações |
| A tela pisca ou volta ao login | Sessão expirada | Recarregue e entre de novo; se repetir, anote a hora |
| Um documento de outra equipe abre | **Defeito grave** (regra do Storage) | Pare o ensaio, guarde o print e o nome do arquivo, avise a Kimberly |
| O sistema recusa uma etapa que parece completa | Falta item obrigatório — a mensagem nomeia | Preencha o que ele listou |
| A etapa 6 recusa listando só **3** obrigatórios, sem telefone nem e-mail | A ficha é de uma oportunidade aberta **antes** de 26/11 (checklist v1) | Crie uma oportunidade **nova** para o ensaio — a v2 tem 5 obrigatórios ali |

**Regra:** sintoma com todas as travas verdes = defeito real. Guarde **protocolo + print + hora** e mande no grupo. Não tente contornar por dentro do banco.

---

## 9. Sequência recomendada (o que fazer, na ordem)

| Dia | O quê | Quem |
|---|---|---|
| 1 | Definir perfil/função de Isabelle, Sheyla e pós-venda · decidir D-18 · abrir as contas | Viviane + Louise |
| 2 | T7.01 — convidar as pessoas e arquivar as **10** oportunidades de teste (print da NG-2026-000008 antes) | Louise |
| 3 | T7.02 — ensaio J6 | Isabelle + pós-venda |
| 3 | T7.03 — ensaio J3 | Sheyla |
| 4 | T7.04 — os 13 testes com evidência | Louise |
| 5 | T7.05 — demonstração + aceite | Viviane |

Ao fechar o T7.05, a Fase 1 está encerrada: 35 de 35.

---

## 10. O que ainda vai sobrar em aberto (para não virar surpresa no aceite)

- **D-19, D-20, D-21** — oportunidades ao desativar usuário, inativar contato, arquivar cliente. Abertas desde 27/10.
- **Emendas de SPEC pendentes** — regra 10 da SPEC-1-005 (histórico, opção C da D-24) e regras 3/10.
- **CA-1-08 e CA-1-24/CA-1-26** — critérios sem evidência formal na tabela, apesar de o comportamento existir. Fecham junto com o T7.04 se você fotografar os itens correspondentes.
- **D-25 (decisão de 25/11)** — a Isabelle pediu que a etapa 12 da J6 fosse do comercial em vez do pós-venda. Decidido **manter como está** (é a única passagem para a fila do pós-venda e sustenta o teste 8). O pedido fica para a conversa com a Viviane no T7.05 / Fase 2 — **não reabra isso durante o aceite**.
- **Espelho GitHub do código** parado em 16/10 — o que está no ar é a **v0.0.65** publicada pelo Skip, não o espelho.
- **Não resta task de implementação** — T4.00 e T4.03 fecharam em 25 e 26/11 (30/35 = 86%). O que falta é só esta leva.
- **Autor da conclusão de etapa (achado de 16/11, Fase 2)** — a coluna que guarda "quem concluiu" (`concluida_por_id`) fica vazia; a tela mostra o nome pelo responsável da etapa. Funciona em todos os casos do ensaio, mas erraria o nome se uma etapa de fila já assumida fosse concluída por um colega (a D-23 permite). A linha do tempo registra o autor certo de qualquer forma.
