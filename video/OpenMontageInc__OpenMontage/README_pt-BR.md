[English](README.md) | **Português (Brasil)** | [Español](README_es.md) | [简体中文](README_zh-CN.md)

> Tradução do [README em inglês](README.md), que é a fonte da verdade. Quando os dois divergirem, vale o inglês.

# OpenMontage

**O primeiro sistema de produção de vídeo agêntico e de código aberto.** [openmontage.video](https://openmontage.video) · [GitHub](https://github.com/calesthio/OpenMontage) · Licença: [GNU AGPLv3](LICENSE)

O OpenMontage transforma um assistente de código com IA em um estúdio completo de produção de vídeo. Descreva o que você quer em linguagem comum; o agente cuida da pesquisa, do roteiro, da geração de assets, da edição e da composição final. Funciona com Claude Code, Cursor, Copilot, Windsurf e Codex — qualquer assistente capaz de ler arquivos e executar código. Os arquivos de configuração por plataforma (`CLAUDE.md`, `CURSOR.md` + `.cursor/rules/`, `COPILOT.md` + `.github/copilot-instructions.md`, `CODEX.md`, `.windsurfrules`) apontam para o [`AGENT_GUIDE.md`](AGENT_GUIDE.md) compartilhado (guia de operação e contrato do agente) e para o [`PROJECT_CONTEXT.md`](PROJECT_CONTEXT.md) (referência de arquitetura).

A capacidade que o distingue: além de vídeos baseados em imagens, o OpenMontage faz um **vídeo de verdade** em fluxos gratuitos/open source. O agente monta um corpus a partir de footage de banco gratuito e de arquivos abertos, recupera clipes de movimento reais, edita tudo em uma timeline e renderiza uma peça acabada — não é o truque de sempre de "anima meia dúzia de fotos e chama de vídeo".

Escala declarada pelo projeto: mais de 10 pipelines de produção, mais de 100 ferramentas, mais de 60 integrações de provedores e mais de 700 arquivos de skill e de conhecimento de produção. Trate esses números como a afirmação do projeto; o registry de ferramentas e `pipeline_defs/` são o inventário vivo.

## Comece a partir de um vídeo que você já ama

Cole um **vídeo do YouTube, Short, Reel, TikTok ou clipe local**. O agente analisa transcrição, ritmo, cenas, keyframes e estilo, e devolve 2 a 3 conceitos diferenciados, um caminho honesto de ferramentas, estimativas de custo e uma amostra antes da produção completa:

```text
"Here's a YouTube Short I love. Make me something like this, but about quantum computing."
```

O plano diz o que ele preserva da referência (ritmo, estilo de gancho, estrutura, tom), o que ele muda (tema, tratamento visual, ângulo, narração), quanto vai custar na duração desejada antes de qualquer geração de assets, e com o que vai realmente se parecer com as ferramentas disponíveis hoje.

## Início rápido

Pré-requisitos: Python 3.10+, FFmpeg, Node.js em uma linha corrigida (22.23.4+, 24.22.1+ ou 26.12.1+; `.node-version` seleciona 22.23.4) e um assistente de código com IA.

```bash
git clone https://github.com/calesthio/OpenMontage.git
cd OpenMontage
make setup
```

Depois abra o projeto no assistente e diga o que você quer, por exemplo "Make a 60-second animated explainer about how neural networks learn", ou, para o caminho com footage real: "Make a 75-second documentary montage about city life in the rain. Use real footage only, no narration, elegiac tone, with music."

O agente pesquisa com busca na web ao vivo, gera imagens, escreve e narra o roteiro com direção de voz, encontra música livre de royalties, embute legendas palavra a palavra e renderiza — sujeito aos portões de aprovação e à autorrevisão descritos em Governança de produção.

A instalação manual sem `make`, a solução alternativa para o npm no Windows, a lista completa de chaves de API opcionais e a geração local gratuita com GPU estão no arquivo de detalhes de instalação abaixo. Todas as chaves de API são opcionais — mais chaves apenas liberam mais ferramentas.

Para um agente operando este repositório, o contrato do README é: leia o `AGENT_GUIDE.md` e depois o `PROJECT_CONTEXT.md`; não improvise o fluxo — o trabalho de verdade passa por `pipeline_defs/`, pelas skills de direção de estágio em `skills/pipelines/` e pela descoberta de ferramentas via registry; verifique o envelope real de capacidades antes de prometer qualquer coisa; trate todo pedido de vídeo como um problema de seleção de pipeline (escolha a pipeline, leia o manifesto, leia a skill do estágio, só então use as ferramentas).

## O que você consegue com zero chaves de API

| Capacidade | Ferramenta gratuita | O que ela faz |
|---|---|---|
| Narração | Piper TTS | Texto para fala offline |
| Acervo aberto | Archive.org + NASA + Wikimedia Commons | Footage de arquivo, mídia educacional, textura documental |
| Banco extra | Pexels + Unsplash + Pixabay | Footage/imagens de banco; as chaves de desenvolvedor são gratuitas |
| Composição (React) | Remotion | Cenas de imagem animadas com spring, cards de texto e de estatística, gráficos, legendas palavra a palavra no estilo TikTok, TalkingHead |
| Composição (HTML/GSAP) | HyperFrames | Tipografia cinética, promos de produto, reels de lançamento, blocos de registry, site em vídeo, animação de personagem com rig em SVG |
| Pós-produção | FFmpeg | Codificação, embutimento de legendas, mixagem de áudio, correção de cor |
| Legendas | Integrado | Legendas com sincronia palavra a palavra |

O runtime de renderização é escolhido na proposta e travado como `render_runtime`; trocas silenciosas são uma violação de governança. O Remotion é o padrão para explicadores orientados a dados e para a pilha de cenas em React já existente; o HyperFrames é o padrão para briefings carregados de motion graphics que se expressam naturalmente em HTML + GSAP, incluindo a saída de rig SVG/GSAP da pipeline `character-animation`. `skills/core/hyperframes.md` traz a matriz de decisão completa.

Três caminhos quase gratuitos:

- **Vídeo baseado em imagens:** o Piper narra, as imagens fornecem o visual e o Remotion as anima em uma edição caprichada.
- **Animação de personagem local:** rigs em SVG, bibliotecas de poses e timelines do GSAP renderizados pelo HyperFrames em `projects/<project-name>/renders/final.mp4`.
- **Vídeo com footage real:** a pipeline de montagem documental monta um corpus pesquisável por CLIP a partir do Archive.org, da NASA, do Wikimedia Commons e de fontes opcionais de chave gratuita como Pexels e Unsplash, e então monta footage de movimento real em um vídeo acabado. Para pegar esse caminho, peça uma montagem documental, um poema de tom ou uma colagem de footage de banco, e diga explicitamente **use real footage only**.

Os prompts iniciais por faixa de orçamento, os vídeos de vitrine com técnicas e custos e o `make demo` estão no arquivo de detalhes de exemplos abaixo; [`PROMPT_GALLERY.md`](PROMPT_GALLERY.md) traz mais prompts testados com custos esperados.

## Backlot: o storyboard vivo

O Backlot é um quadro local que se preenche sozinho enquanto uma pipeline roda — os estágios se acendem, o roteiro aparece como página de screenplay, os cards de cena cintilam enquanto os assets são gerados, e cada decisão de provedor e cada centavo gasto ficam na parede. Ele abre automaticamente quando uma produção começa e deriva tudo dos arquivos de projeto que a pipeline já escreve; sem configuração, sem relatório.

A geração de assets faz uma pausa em uma folha de contato cena a cena (takes, prompts, custo por asset, notas de qualidade), para que os visuais sejam aprovados antes da renderização. Os portões criativos seguram até serem respondidos no chat; o quadro mostra o que está esperando e por quê. A biblioteca lista todas as produções na máquina, priorizando o que está ao vivo, e o **REPLAY RUN** reproduz uma produção terminada a partir dos seus timestamps, navegável de ponta a ponta. Comandos e funcionamento interno: arquivo de detalhes de instalação abaixo e [`backlot/README.md`](backlot/README.md).

## Pipelines

Cada pipeline é um fluxo completo, da ideia ao vídeo pronto. `pipeline_defs/` é a lista oficial; as principais são:

| Pipeline | O que produz | Melhor para |
|---|---|---|
| Animated Explainer | Explicador com pesquisa, narração, visuais e música | Educação, tutoriais, destrinchar temas |
| Animation | Motion graphics, tipografia cinética, sequências animadas | Redes sociais, demos de produto, conceitos abstratos |
| Avatar Spokesperson | Vídeos de apresentador conduzidos por avatar | Comunicação corporativa, treinamento, anúncios |
| Character Animation | Atuação de personagem com rig SVG/GSAP | Cenas de personagem de desenho, produção local/gratuita |
| Cinematic | Trailer, teaser e edições guiadas por clima | Filmes de marca, teasers, promoção |
| Clip Factory | Lote de clipes curtos ranqueados a partir de uma fonte longa | Reaproveitar conteúdo longo para redes sociais |
| Documentary Montage | Montagem temática de um corpus indexado por CLIP de footage de banco gratuito e arquivos abertos (Pexels, Archive.org, NASA, Wikimedia, Unsplash) | Videoensaios, peças de clima, vídeo com footage real sem APIs de geração pagas |
| Hybrid | Footage de origem mais visuais de apoio gerados por IA | Enriquecer footage existente com gráficos |
| Localization & Dub | Legendar, dublar e traduzir vídeos existentes | Distribuição multilíngue |
| Podcast Repurpose | Melhores momentos de podcast em vídeo | Marketing de podcast, audiogramas |
| Screen Demo | Gravações de tela e walkthroughs caprichados | Demos de produto, tutoriais, documentação |
| Talking Head | Vídeos de locutor conduzidos por footage | Apresentações, vlogs, entrevistas |

Toda pipeline segue o mesmo fluxo:

```text
research -> proposal -> script -> scene_plan -> assets -> edit -> compose
```

Cada estágio tem uma skill de direção — um arquivo de instruções em Markdown para executar aquele estágio. O agente lê a skill, usa as ferramentas, faz autorrevisão, registra o estado em checkpoint e pede aprovação humana nos pontos de decisão criativa.

A pesquisa na web é um estágio de primeira classe: antes de qualquer roteiro ser escrito, o agente busca no YouTube, no Reddit, no Hacker News, em sites de notícias e em fontes acadêmicas — de 15 a 25 ou mais buscas, segundo o projeto — e cita dados, dúvidas do público, ângulos em alta e referências visuais em um briefing de pesquisa estruturado.

## Como funciona

Arquitetura agent-first: não existe orquestrador em código; o assistente de código com IA é o orquestrador. Ele lê o manifesto da pipeline (YAML: estágios, ferramentas, critérios de revisão, portões de sucesso), lê a skill de direção do estágio (Markdown: como executar), chama as ferramentas em Python, faz autorrevisão contra schema, playbook e checagens de qualidade, registra o estado como JSON retomável com log de decisões e retrato de custo, apresenta para aprovação, passa por um portão de validação pré-composição (promessa de entrega, risco de slideshow, governança de renderizador), renderiza com Remotion, HyperFrames ou FFmpeg conforme a gramática visual, e então roda a autorrevisão pós-renderização (ffprobe, extração de quadros, análise de áudio, verificação da promessa). O vídeo final só é apresentado se a autorrevisão passar.

O Python fornece as ferramentas e a persistência. Decisões criativas, lógica de orquestração, critérios de revisão e padrões de qualidade vivem em manifestos YAML e skills em Markdown legíveis, que podem ser inspecionados e personalizados; cada decisão é registrada com alternativas, notas de confiança e raciocínio.

Estrutura do repositório: `tools/` (ferramentas de produção registradas: `video/` com mais de 20 provedores de geração mais compose/stitch/trim, `audio/` com mais de 10 provedores de fala mais música/mixagem/aprimoramento, `graphics/` com mais de 15 provedores de imagem mais diagramas/snippets de código/matemática, `enhancement/`, `analysis/`, `avatar/`, `subtitle/`), `pipeline_defs/` (manifestos YAML), `skills/` (`pipelines/`, `creative/`, `core/`, `meta/`), `schemas/` (mais de 20 JSON Schemas), `styles/` (playbooks de estilo visual), `remotion-composer/` (engine React/Remotion), `lib/` (configuração, checkpoints, carregador de pipelines), `tests/` (testes de contrato, QA de integração, harness de avaliação). `docs/ARCHITECTURE.md` é a referência técnica completa.

Arquitetura de conhecimento em três camadas: Camada 1, `tools/` + `pipeline_defs/` — o que existe; Camada 2, `skills/` — como o OpenMontage quer que seja usado; Camada 3, `.agents/skills/` — conhecimento técnico profundo de tecnologias externas. Cada ferramenta declara de quais skills da Camada 3 ela depende.

## Provedores, estilos, saída

Toda capacidade tem alternativas gratuitas/locais ao lado de APIs premium em nuvem, sem aprisionamento a fornecedor: o seletor pontuado ranqueia os provedores e escolhe a melhor combinação. As categorias abrangem geração de vídeo (Kling, Seedance, Veo, Runway, Grok, MiniMax, WAN/Hunyuan/CogVideo/LTX locais, banco), geração de imagem (FLUX, Imagen, GPT Image, Seedream, Recraft, difusão local, banco), texto para fala (ElevenLabs, Google, OpenAI, Piper e outros), música/efeitos (Suno, ElevenLabs), além de ferramentas sempre gratuitas de pós-produção, aprimoramento, análise e avatar/sincronia labial. As tabelas completas de provedores e os perfis de saída por plataforma (YouTube 16:9/4K, Shorts/Reels/TikTok 1080x1920, feed do Instagram 1080x1080, LinkedIn, cinematográfico 2560x1080) estão no arquivo de detalhes de provedores abaixo; [`docs/PROVIDERS.md`](docs/PROVIDERS.md) é a referência oficial de instalação, preços e níveis gratuitos.

Os playbooks de estilo em `styles/` definem a linguagem visual — tipografia, paletas de cores, estilos de movimento, perfis de áudio, regras de qualidade — aplicada de forma consistente em todos os assets gerados. O próprio `styles/` é a lista oficial de playbooks.

O suporte a LLM local via Ollama e LM Studio é declarado como em breve, não uma capacidade atual; até lá, a orquestração precisa de um dos assistentes de código acima.

## Governança de produção

- **Os portões de aprovação humana são impostos, não sugeridos.** Proposta, roteiro, plano de cenas, assets gerados e publicação param esperando o aval; o escritor de checkpoint rejeita um estágio com portão marcado como concluído sem aprovação registrada, e todo checkpoint substituído é arquivado para que a trilha de auditoria sobreviva às revisões. A revisão acontece visualmente no quadro do Backlot.
- **Validação pré-composição** bloqueia uma renderização que viole a promessa de entrega (por exemplo, um vídeo "guiado por movimento" com 80% de imagens paradas), tenha risco crítico de slideshow ou não tenha a família de renderizador — pegando planos quebrados antes de desperdiçar tempo de GPU.
- **Autorrevisão pós-renderização** roda a validação com ffprobe, extrai quadros em 4 posições para checar quadros pretos e sobreposições quebradas, analisa o áudio em busca de silêncio e clipping, verifica a promessa de entrega e checa as legendas. Se a revisão falhar, o vídeo não é apresentado.
- **Pontuação de risco de slideshow** cobre 6 dimensões: repetição, visuais decorativos, movimento fraco, intenção de plano, dependência excessiva de tipografia, alegações cinematográficas sem respaldo.
- **Inspeção da mídia de origem:** o footage fornecido pela pessoa é sondado (resolução, codec, canais de áudio, duração) e convertido em implicações de planejamento antes de qualquer decisão criativa; o conteúdo nunca é alucinado a partir de nomes de arquivo.
- **Seleção pontuada de provedores:** 7 dimensões ponderadas — adequação à tarefa 30%, qualidade da saída 20%, recursos de controle 15%, confiabilidade 15%, eficiência de custo 10%, latência 5%, continuidade 5%. O vencedor, sua nota e todas as alternativas ficam registrados. Contexto solto do briefing (por exemplo, "curta animado no estilo Pixar com consistência de personagem") é normalizado em sinais de intenção e estilo que o pontuador entende, e a saída do seletor expõe as `agent_skills` do provedor escolhido para que a skill certa da Camada 3 seja lida antes dos prompts.
- **Trilha de auditoria de decisões:** seleção de provedor, escolha de estilo/playbook, música, voz, família de renderizador e qualquer fallback ou rebaixamento são registrados com alternativas, confiança e raciocínio, persistindo por todos os estágios.
- **Controles de orçamento:** estimar antes de executar, reservar antes da chamada, reconciliar o gasto real depois; modos `observe` (só acompanha), `warn` (registra estouros), `cap` (limite rígido); aprovação por ação acima de um limiar (padrão US$ 0,50); teto total padrão de US$ 10, configurável.

## Contribuir, testar, comunidade

Como adicionar uma ferramenta ou pipeline, os comandos de teste e os canais da comunidade e de contato estão no arquivo de detalhes de exemplos abaixo.

## Detail Files

Abra cada arquivo com `muse.read` na situação indicada.

- `~/workspace/custom-skills/video/openmontage-readme-setup-and-keys.md` — pré-requisitos completos, instalação manual para macOS/Linux e Windows, todas as chaves de API opcionais do `.env` e o que cada uma libera, instalação de GPU local, comandos de checagem de capacidades e do Backlot. Abra ao instalar, consertar um ambiente ou decidir quais chaves adicionar.
- `~/workspace/custom-skills/video/openmontage-readme-providers-and-output.md` — tabelas completas de provedores por categoria, ferramentas de pós-produção/aprimoramento/análise/avatar, detalhes das engines de composição e perfis de saída por plataforma. Abra ao escolher um provedor ou perfil de renderização; `docs/PROVIDERS.md` neste repositório prevalece sobre preços e disponibilidade.
- `~/workspace/custom-skills/video/openmontage-readme-examples-and-contributing.md` — os oito vídeos de vitrine com técnicas, custos e links; prompts iniciais por faixa de orçamento; como adicionar uma ferramenta ou pipeline; testes e canais da comunidade. Abra para um exemplo trabalhado, um prompt inicial ou os passos de contribuição.
- `~/workspace/custom-skills/video/openmontage-preflight-and-tools.md` — preflight e menu de provedores para o `AGENT_GUIDE.md`. Abra antes do preflight ou ao apresentar capacidades e opções de instalação.
- `~/workspace/custom-skills/video/openmontage-composition-runtimes.md` — seleção de runtime de renderização e cenas do Remotion para o `AGENT_GUIDE.md`. Abra na proposta, ao escolher um runtime ou desenhar cenas do Remotion.
- `~/workspace/custom-skills/video/openmontage-styles-and-layer3.md` — playbooks de estilo, incluindo Ink Theater, e consulta de skills da Camada 3, para o `AGENT_GUIDE.md`. Abra ao escolher um playbook ou para briefings de desenho à mão.
