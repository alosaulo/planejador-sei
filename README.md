# planejador-sei

Skill no formato aberto **Agent Skills** que constrói com o professor, etapa por etapa, uma **Sequência de Ensino Investigativa (SEI)** de Ciências para a Educação Básica, seguindo Carvalho (2013, cap. 1). No fim, gera os materiais de sala e o documento (.docx/.pdf) que o professor pedir.

Não é um gerador de plano de aula de uma vez: a SEI é negociada em etapas, e a skill registra o que foi **suposição da IA**, o que ficou **pendente** e o que o professor **manteve, modificou ou descartou**.

## O que ela faz

1. **Problema** — 2 ou 3 problemas candidatos (experimental, demonstração investigativa ou não experimental), com conceito-alvo, ideias prévias prováveis e uma pergunta inicial que não entrega a resposta.
2. **Material ou fonte de dados** — planejado junto com o problema, com cuidados de segurança.
3. **Etapas do problema** — proposição, resolução (professor observa sem interferir), sistematização coletiva e registro individual.
4. **Texto de sistematização** — do processo e do produto, para ler e discutir *depois* da sistematização.
5. **Contextualização ou aprofundamento.**
6. **Avaliação formativa.**
7. **SEI final** — distribuída nas aulas, com justificativa teórico-pedagógica, alertas, gabarito "somente para o professor" e registro de decisões.
8. **Materiais de sala** — cartão do problema, cartão de bolso, fichas, fluxograma, tabela de registro, autoavaliação.
9. **Documento** — caderno do professor ou materiais do aluno, em `.docx` ou `.pdf`.

Comandos aceitos na conversa: `avançar`, `refazer`, `voltar à etapa N`, `SEI completa`, `materiais` (ou `menu`), `documento`, `modo demonstração`.

## Instalação

O pacote pronto está em [`dist/planejador-sei-v0.6.2.zip`](dist/planejador-sei-v0.6.2.zip) — ele contém `planejador-sei/SKILL.md`, `planejador-sei/references/` e `planejador-sei/LICENSE`.

- **Gemini** — Personalizar → Habilidades → Criar → fazer upload do `.zip` (ou da pasta).
- **ChatGPT** — Plugins → Skills → Create → Upload from your computer (a ajuda oficial cita só planos Business/Enterprise/Healthcare/Edu).
- **Claude.ai** — ativar execução de código em Configurações → Capacidades; depois Customize → Skills → + → Create skill → Upload a skill.

Quem usa Hermes Agent, Claude Code ou outro cliente que leia `SKILL.md` direto do disco pode copiar a pasta `skill/planejador-sei/`.

## Estrutura do repositório

```
skill/planejador-sei/
├── SKILL.md                      # a skill
└── references/
    ├── carvalho-cap1.md          # síntese operacional do capítulo 1
    └── materiais.md              # modelos e regras dos materiais de sala e do documento
dist/planejador-sei-v0.6.2.zip    # pacote instalável (versão vigente)
CHANGELOG.md                      # o que mudou em cada versão
```

O arquivo `references/carvalho-cap1.md` fica dentro do pacote porque a skill precisa dele para fundamentar cada etapa. Ele é uma **síntese em paráfrase, com citações curtas** — não reproduz o capítulo. Para trabalho sério com o método, use o livro:

> CARVALHO, A. M. P. O ensino de Ciências e a proposição de sequências de ensino investigativas. In: CARVALHO, A. M. P. (Org.). *Ensino de Ciências por Investigação: condições para implementação em sala de aula*. São Paulo: Cengage Learning, 2013. Cap. 1.

## Limites, por desenho

- Atribui ao capítulo apenas o que está na síntese; o resto é marcado como sugestão da IA.
- Não cita BNCC nem documentos curriculares sem que o professor os forneça.
- Não inventa autor, citação, página ou dado; o que é incerto sai marcado com "conferir".
- Não gera imagem por iniciativa própria — só o fluxograma das aulas, e quando o professor pedir.
- Só diz que gerou arquivo ou imagem se o anexo aparecer de fato na resposta.
- Não propõe que alunos manipulem fogo, eletricidade da rede, substâncias perigosas ou objetos cortantes; nesses casos indica demonstração investigativa.

## Autoria

Feita para a Atividade 5 (Rotação por Estações — Ensino por Investigação) da disciplina Metodologias de Ensino de Ciências, do Mestrado Profissional em Educação em Ciências e Matemática (Educimat/Ifes).

Produzida com apoio de Hermes Agent (Claude Opus), Codex (GPT) e Claude Code, em ciclos de revisão cruzada entre modelos. As decisões de manter, modificar ou descartar cada proposta são do autor.

## Licença

[CC BY-NC 4.0](LICENSE) — © 2026 Saulo Caliman Gomes. Use, adapte e redistribua **para fins não comerciais**, com atribuição ao autor e link para a licença. Uso comercial — incluindo venda, inclusão em marketplaces ou produtos pagos — só com autorização prévia do autor.

A licença cobre o texto da skill. A obra de Carvalho (2013) continua protegida pelos direitos da autora e da editora; o arquivo `references/carvalho-cap1.md` é síntese em paráfrase com citações curtas.
