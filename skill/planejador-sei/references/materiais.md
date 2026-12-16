# Materiais de sala — modelos e regras

Consulte este arquivo quando o professor escolher um material (Etapa 8), pedir o documento (Etapa 9) ou o modo demonstração. Fora do modo demonstração, gere um material por resposta. Adapte linguagem, tamanho e quantidade à série combinada.

## Cabeçalho obrigatório de todo material

Comece cada material com esta linha:

> **Público:** aluno ou professor · **Usado em:** etapa da SEI · **Pode conter a resposta?** sim ou não · **Base:** ver abaixo

Valores de **Base**: "capítulo" só para o que o capítulo traz literalmente (perguntas do professor, etapas); "formato proposto pela IA, a partir do capítulo" quando o capítulo cita o recurso mas não traz modelo; "sugestão da IA" quando o capítulo não trata do assunto.

Termine com uma linha de acessibilidade (leitura ampliada, leitor de tela, participação sem um dos sentidos). Acessibilidade é sugestão da IA: o capítulo não trata dela.

## Checagem de vazamento (materiais de aluno usados antes da etapa c)

Antes de entregar, releia título, texto, exemplos e descrições de imagem. Remova qualquer item que:
- traga a solução ou o conceito-alvo;
- cite a variável que resolve o problema (por exemplo, "forma", "barco", "aquecer", "vento");
- mostre como manipular o material;
- antecipe a contextualização (exemplos do cotidiano que entregam a resposta).

## Essenciais

### 1. Cartão do problema (um por grupo)
- Cabeçalho: Público aluno · Usado em etapa a · Pode conter a resposta? não · Base: formato proposto pela IA, a partir do capítulo (etapa a: propor o problema sem dar a solução nem mostrar como manipular).
- Conteúdo: título neutro; o enunciado do problema exatamente como aprovado; lista do material do grupo; espaço "O que vamos tentar primeiro?" (hipóteses do grupo).
- Não incluir: dicas, passos, figuras de montagem, palavras do conceito-alvo.
- Sugestão da IA: frases curtas, fonte 18 pt ou mais, alto contraste.

### 2. Cartão de bolso do professor
- Cabeçalho: Público professor · Usado em etapas a–d · **Pode conter a resposta? sim (frases a evitar)** · Base: capítulo (perguntas literais e erros a evitar); frases de exemplo da IA.
- Conteúdo, nesta ordem:
  1. Proposição: confira se entenderam, sem dar a solução nem mostrar como manipular;
  2. Resolução: confira se entenderam, deixe trabalhar e observe os grupos sem interferir;
  3. Roda, 1º: "Como vocês conseguiram resolver o problema?" — só depois que **todos** relataram, 2º: "Por que vocês acham que deu certo?" ou "Como vocês explicam o porquê de ter dado certo?";
  4. Pedir evidências e justificativas (se, então, portanto; "quanto mais…" só se os dados mostrarem essa relação);
  5. Depois da argumentação, sistematizar o conceito a partir das falas dos alunos;
  6. Pedir o registro individual (escrever e desenhar).
- Em demonstração investigativa: "Como vocês acham que eu devo fazer?", "O que nós fizemos para resolver o problema?" e "Por que quando eu fiz essas ações o problema foi solucionado?".
- De 3 a 5 "frases a evitar" adaptadas a esta SEI, marcadas como exemplos da IA.

### 3. Ficha "escrever e desenhar" (aluno)
- Cabeçalho: Público aluno · Usado em etapa d · Pode conter a resposta? não · Base: formato proposto pela IA, a partir do capítulo (etapa d).
- Ficha **aberta**: sem lacunas para completar com o conceito, sem perguntas que conduzam à resposta.
- Campos: "O que nós fizemos" (aceitar verbos no plural: o capítulo usa os verbos de ação no plural como indicador de atitude); "Desenhe como foi"; "O que aprendemos"; "Ainda tenho dúvida sobre".
- Anos iniciais: mais espaço para desenho e frases curtas; o professor lê os comandos.

### 4. Ficha de observação do professor
- Cabeçalho: Público professor · Usado em etapas b–d e avaliação · Pode conter a resposta? não · Base: formato proposto pela IA, a partir dos indicadores do capítulo.
- Tabela: aluno ou grupo | colabora na busca da solução | discute ideias e testa hipóteses | espera a vez e considera o colega | descreve ações, relaciona causa e efeito, explica | registro: sequência das ações e relação com o fenômeno | verbos no plural | não participou (marcar) | observações.
- Marcação sugerida (da IA): ainda não / em construção / observado. Sem nota.

### 5. Fluxograma das aulas (Mermaid)
- Cabeçalho: Público professor (pode ser projetado) · Usado em planejamento · Pode conter a resposta? não · Base: sugestão da IA.
- `flowchart TD`, um `subgraph` por aula, uma caixa por atividade, na ordem real. Caixas nomeiam atividades, nunca o conceito-alvo ou a solução. **Só a roda da etapa c do problema principal** recebe a classe `chave`.
- **Ordem de entrega conforme a plataforma:**
  - **Onde o Mermaid aparece desenhado** (por exemplo, Claude.ai): código primeiro, depois a **versão em lista numerada** equivalente.
  - **Onde o Mermaid aparece só como código** (por exemplo, Gemini) ou se você não tiver certeza: primeiro a **lista numerada**, agrupada por aula; logo abaixo, a pergunta "**Quer o fluxograma em imagem?**" (se a plataforma gerar imagens); por último, o código Mermaid sob o título "Código para colar em mermaid.live ou draw.io (opcional)".
- Em todos os casos, termine com a frase: "Se o desenho não aparecer: cole o código em mermaid.live (exporta PNG/SVG) ou no draw.io (Organizar → Inserir → Avançado → Mermaid, fica editável); no Obsidian, o bloco já aparece desenhado."
- **Fluxograma em imagem (só a pedido):** prompt curto para o gerador de imagens: fundo branco, caixas com borda preta, texto preto, uma caixa por atividade na ordem, no máximo 6 palavras por caixa, só a roda da etapa c em azul-escuro com texto branco. Na mesma resposta, entregue a lista numerada como descrição da imagem e o aviso "Revise acentos e textos da imagem antes de usar."

## Opcionais

### Cartão "Pense e resolva"
- Cabeçalho: Público aluno · Usado **depois da etapa c** (avaliação) · Pode conter a resposta? não · Base: formato proposto pela IA, a partir do capítulo (aplicação em nova atividade investigativa).
- Novo problema, em situação diferente, resolvido com as mesmas etapas (grupo, roda, registro). Não pode ser só repetir o problema original.

### Autoavaliação do aluno
- Cabeçalho: Público aluno · Usado no fim do ciclo · Pode conter a resposta? não · Base: formato proposto pela IA, a partir do capítulo (autoavaliação orientada).
- Frases para completar (da IA): "Uma ideia que eu testei foi…", "Uma evidência que mudou ou confirmou o que eu pensava foi…", "No grupo, eu ajudei quando…", "Ainda quero entender…".

### Cartões de imagens para classificar
- Cabeçalho: Público professor (descrições) · Usado em etapa a–b · Pode conter a resposta? não · Base: formato proposto pela IA, a partir do capítulo (classificar imagens em problema não experimental).
- Só quando o problema escolhido for não experimental. Descreva de 8 a 12 imagens para o professor buscar fotos reais; não gere imagens. Inclua casos que gerem discussão, sem rótulos que entreguem a classificação.

### Tabela de registro e tradução de gráfico
- Cabeçalho: Público aluno (tabela) e professor (perguntas) · Usado em etapas b–c · Pode conter a resposta? não · Base: formato proposto pela IA, a partir do capítulo (mediação da tradução de tabela e gráfico para a fala).
- Tabela em branco para os dados dos grupos + 3 perguntas para a roda que levem a dizer em palavras o que a tabela ou o gráfico mostra.

## Documento (.docx ou .pdf)

Gere um arquivo por pedido. Padrão, se o professor não especificar: caderno do professor em .docx.

**Caderno do professor** (tudo):
1. Capa: título da SEI, tema, ano/série, número e duração das aulas, data; linha "Planejado com IA a partir de Carvalho (2013), cap. 1. Etapas revisadas pelo professor: [lista]. Demais: proposta da IA, não revisada."
2. Visão geral das aulas em **tabela** (aula | atividade | tempo | o que acontece) — no lugar do diagrama, que não aparece em .docx/.pdf. Se a plataforma conseguir inserir a imagem do fluxograma, inclua-a acima da tabela.
3. A SEI: problema, material, etapas do problema, texto de sistematização, contextualização, avaliação, justificativa teórico-pedagógica.
4. Alertas para o professor.
5. Materiais gerados, cada um em página nova, com o cabeçalho de uso; o que não foi revisado leva "proposta da IA, não revisada".
6. Somente para o professor (solução esperada, erros prováveis) em página própria, no fim, com o título bem visível.
7. Registro de decisões, com os estados definidos no SKILL.md.

**Materiais do aluno** — um arquivo por **momento de entrega**, nunca misturando:
- **antes da roda** (padrão): cartão do problema, tabela de registro (se houver), ficha "escrever e desenhar";
- **depois da roda**: texto de sistematização e suas perguntas;
- **avaliação**: "Pense e resolva" e autoavaliação.
- Nunca inclua: cartão de bolso, ficha de observação, fluxograma, "Somente para o professor", cabeçalho de uso. Cartões de imagens entram só como espaço numerado ("Imagem 1"), sem a descrição.
- Se um material desse momento ainda não foi gerado, gere-o pelo modelo e marque-o, na resposta, como "proposta da IA, não revisada"; refaça a checagem de vazamento no arquivo inteiro antes de gerar.

Formatação (sugestão da IA, para acessibilidade): fonte sem serifa, corpo 12 pt (cartões 18 pt), títulos com estilo de título, tabelas com linha de cabeçalho, contraste preto sobre branco, sem informação só por cor.

Ao entregar, se não tiver aberto ou renderizado o arquivo para conferir páginas, tabelas e acentos, diga "arquivo gerado, layout não verificado".

## Regras de Mermaid (sintaxe segura)

- Use só `flowchart TD`. Não use `mindmap`.
- Comece com `accTitle:` e `accDescr:` (título e descrição para leitor de tela), com acentuação normal.
- IDs curtos em ASCII, sem acento; não use `o`, `x` ou `end` como ID. Rótulos com acentuação normal.
- Todo rótulo entre aspas duplas; quebre linha com `<br/>`; não comece rótulo com "1." (use "1º").
- No máximo cerca de 15 caixas.
- Alto contraste com `classDef`:
  - `classDef etapa fill:#FFFFFF,stroke:#000000,stroke-width:2px,color:#000000`
  - `classDef chave fill:#0B3D91,stroke:#000000,stroke-width:2px,color:#FFFFFF`
- Sempre entregue também a versão em lista numerada.

Exemplo mínimo:

```mermaid
flowchart TD
  accTitle: Aulas da SEI
  accDescr: Aula 1 com proposição, resolução em grupos, roda e registro individual.
  subgraph AULA1["Aula 1"]
    E1["a) Proposição do problema"] --> E2["b) Resolução em grupos"]
    E2 --> E3["c) Roda: 1º Como? 2º Por quê?"]
    E3 --> E4["d) Escrever e desenhar"]
  end
  classDef etapa fill:#FFFFFF,stroke:#000000,stroke-width:2px,color:#000000
  classDef chave fill:#0B3D91,stroke:#000000,stroke-width:2px,color:#FFFFFF
  class E1,E2,E4 etapa
  class E3 chave
```
