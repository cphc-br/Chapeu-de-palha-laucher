# CHANGELOG — CHAPÉU DE PALHA HACKERS CLUB

Todas as mudanças notáveis do projeto, desde sua estrutura inicial até a versão atual.

Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/).

---

## [0.7.0] — ACESSIBILIDADE UNIVERSAL, TEMAS E REFINAMENTO

**Data:** 2026-11-30

Expansão dos recursos nativos de acessibilidade, integração de eventos sazonais sincronizados e reforço geral da estabilidade e segurança do cliente desktop.

### Adicionado

- **Central de Acessibilidade completa (Alt + A):** suporte a leitores de tela (NVDA, JAWS, Narrator e Orca) e sintetizador de voz nativo em português, com leitura por foco, leitura ao apontar, eco de digitação e leitura integral da página (Alt + L).
- **Modos visuais inclusivos:** alto contraste AAA (Alt + C), ampliação tipográfica em múltiplos níveis, fonte de alta legibilidade, filtros para daltonismo, destaque reforçado de foco e redução de animações (Alt + M).
- **Navegação rápida por teclado:** atalhos de Alt + 1 a Alt + 9 para alternar instantaneamente entre as estações do launcher, sem necessidade de utilizar o mouse.
- **Temas comemorativos sincronizados:** integração visual dinâmica com os eventos sazonais oficiais do clube, incluindo efeitos dedicados e botão de controle no cabeçalho para pausar ou retomar as animações.
- **Autenticação com suporte assistivo:** opção de copiar ou ouvir a soletração das chaves de configuração da autenticação em duas etapas (2FA), sem depender exclusivamente de QR Code.

### Alterado

- **Isolamento e proteção da aplicação:** reforço das políticas de segurança da janela desktop, validação mais rigorosa de recursos externos e proteção adicional na renderização de conteúdos dinâmicos.

### Corrigido

- Ajustes de navegação e gerenciamento de foco pelo teclado em modais, abas secundárias e filtros de dificuldade.
- Melhorias na leitura de elementos dinâmicos, alertas de status e contadores em tempo real.

---

## [0.6.0] — ATUALIZADOR, LINUX E IDENTIDADE DO OPERADOR

**Data:** 2026-11-17

Expansão do suporte multiplataforma, implementação de um verificador integrado de atualizações e introdução de recursos avançados de personalização de perfil.

### Adicionado

- **Suporte oficial para Linux (.deb):** pacote nativo para distribuições baseadas em Debian e Ubuntu, com integração ao menu de aplicativos do sistema, complementando a versão portátil para Windows (.exe).
- **Verificador automático de atualizações:** indicador visual no cabeçalho e na aba PROGRAM UPDATES sempre que uma nova versão do launcher estiver disponível nas Releases oficiais.
- **Personalização completa de perfil:** suporte a fotos e capas, incluindo GIFs animados conforme disponibilidade, biografia pública e seletor de títulos conquistados.
- **Títulos animados de operador:** renderização de insígnias especiais com efeitos visuais exclusivos no perfil e no ranking.
- **Arquivo de CTFs resolvidos:** histórico detalhado com busca por desafio, categoria, dificuldade, data de conclusão e identificação de First Blood.
- **Central de Segurança da Conta:** gerenciamento de senha, nome de operador, e-mail, autenticação em duas etapas (2FA) e encerramento de conta diretamente pelo launcher.

### Otimizado

- Padronização dos horários de resolução de desafios para o fuso oficial de Brasília.
- Carregamento sob demanda de avatares e capas na tabela de classificação.

---

## [0.5.0] — ENGINE CTF, MISSÕES E MULTIPLAYER LOCAL

**Data:** 2026-10-01

Integração entre o launcher, os containers locais, o progresso dos operadores e as partidas em grupo.

### Adicionado

- **Gerenciamento integrado de desafios:** download e atualização de CTFs diretamente pela interface, com controles para iniciar, interromper, abrir no navegador e remover containers Docker locais.
- **Sistema de Missões conectado:** listagem oficial com filtros por nível de dificuldade (Fácil, Médio, Difícil e Chapéu de Palha), acompanhamento de missões ativas e submissão direta de flags.
- **Modo Multiplayer em rede:** criação e entrada em salas por código para disputar desafios em grupo via rede local (LAN) ou VPN, com placar da partida em tempo real.
- **Continuidade offline:** suporte a sessões temporariamente desconectadas, com fila automática de sincronização assim que a conexão for restabelecida.
- **Ranking oficial e Mural de Anúncios:** consulta à classificação geral dos operadores, visualização de perfis públicos e leitura de comunicados oficiais do clube diretamente pelo launcher.

### Corrigido

- Sincronização automática do status de desafios e missões ao retomar o foco da janela.
- Preservação do histórico recente de mensagens nos cards de gerenciamento de containers.

---

## [0.4.0] — POLIMENTO E OTIMIZAÇÃO

**Data:** 2026-08-16

### Adicionado

- **CHANGELOG.md oficial:** criação do registro de alterações do projeto.
- **Atualizações dinâmicas via GitHub:** a página de atualizações consulta o CHANGELOG.md diretamente do repositório público, utilizando o conteúdo local como alternativa quando não há conexão com a internet.
- **Detalhes ocultos na interface:** incorporação de elementos discretos ao ambiente, mantendo a exploração e a descoberta como parte da experiência.

### Corrigido

- **Revelações acidentais:** elementos ocultos não são mais revelados ao passar rapidamente o cursor. Determinadas interações exigem que o cursor permaneça sobre a área por alguns instantes.
- **Tremores e flickering durante interações:** comportamento de hover reestruturado para manter a geometria estável e evitar alterações visuais indesejadas.
- **Pasta `data/` ausente no build:** correção dos problemas de carregamento de atualizações e anúncios no executável empacotado, incluindo a pasta corretamente em `extraResources`.
- **Elementos visuais fora de proporção:** ajustes para preservar a aparência e a integração dos detalhes com o ambiente.
- **Compatibilidade visual dos elementos interativos:** correções de posicionamento e renderização.

### Otimizado

- Redução da atualização do canvas de fundo da rede de 60 FPS para aproximadamente 25 FPS, mantendo uma aparência semelhante e diminuindo o consumo de CPU.
- Animações CSS pausadas quando a janela perde o foco, reduzindo o consumo de recursos em segundo plano.
- Redução dos efeitos de blur, priorizando fundos mais opacos para manter o resultado visual.
- Redução da carga gráfica em computadores sem GPU dedicada.
- Ajustes em elementos secundários para diminuir o impacto no desempenho.
- **Executável portátil:** tamanho aproximado de 68 MB, sem necessidade de instalação ou dependências externas.
- **Elementos ocultos ainda mais discretos:** redução de contraste, brilho e presença visual para preservar a experiência de descoberta.

---

## [0.3.0] — DETALHES OCULTOS

**Data:** 2026-08-15

### Adicionado

- **Elementos interativos ocultos:** incorporação de novos detalhes ao ambiente, alguns baseados em referências de hardware.
- **Interações contextuais:** determinados elementos podem ser percebidos ou revelados por meio de interações específicas.
- **Mensagens misteriosas:** mensagens exibidas ao interagir com determinados pontos da interface.
- Novos detalhes visuais integrados às páginas existentes.

### Alterado

- Posicionamento dos elementos ocultos movido para áreas mais discretas.
- Opacidade reduzida progressivamente para tornar as descobertas menos óbvias.
- Interações ajustadas para evitar revelações acidentais.
- Elementos visuais integrados de maneira mais natural ao restante da interface.

### Corrigido

- **Página LABS com elementos fora do lugar:** correção de rotações empilhadas entre container, objeto e camada visual, consolidando a rotação no container.
- Elementos ocultos recortados incorretamente durante a exibição.
- Proporções e silhuetas revisadas para melhorar a integração dos elementos ao ambiente.
- Ajustes de overflow para garantir a exibição completa dos elementos quando necessário.
- Pequenos problemas de posicionamento em diferentes resoluções.

---

## [0.2.0] — SEGREDOS E LOCALIZAÇÃO

**Data:** 2026-08-14

### Adicionado

- **Cadeia secreta de descobertas:** sequência de interações com recompensa final, mantendo a exploração como parte da experiência.
- **Painel CLASSIFICADO:** canal restrito com terminal de comandos e sistema de verificação de identidade.
- **Replay da sequência de boot:** possibilidade de reproduzir a introdução na estação REDE.
- **Mensagens ocultas:** dicas, interações e elementos descobríveis espalhados pela interface.
- **Painel de atualizações do programa.**
- **Sistema de anúncios.**
- **Timer de sessão:** contador de tempo ativo com atualização em tempo real.

### Alterado

- **Localização completa para pt-BR:** tradução de mensagens, terminal CLASSIFICADO, sequência de descobertas e botões.
- Indicador de tempo ativo atualizado para utilizar um contador real, substituindo valores simulados.
- Animações de digitação do terminal aprimoradas.
- Substituição visual dos cards secundários.
- Integração aprimorada entre páginas e elementos interativos.

### Corrigido

- Scrollbars invisíveis nos painéis internos.
- Layout responsivo revisado para resoluções entre 1080 e 1366 pixels.
- Pequenos problemas de posicionamento e espaçamento.
- Ajustes de compatibilidade entre diferentes tamanhos de janela.

---

## [0.1.0] — LAUNCHER BASE

**Data:** 2026-08-10

### Adicionado

- **Boot cinematográfico:** introdução em estilo terminal com letreiro animado, fluxo hexadecimal e opção de pular a sequência.
- **Estação de trabalho (REDE):** mapa de nós animado, terminais de sistema e painel de métricas.
- **Laboratórios (LABS):** painel de laboratórios virtuais para WEB, REDE, LINUX, WINDOWS e HARDWARE.
- **Página CTF:** organização de desafios nas categorias WEB, REDE, CRIPTO, FORENSE, ENGENHARIA REVERSA e OSINT.
- **Cards de missões:** estrutura inicial para exibição dos desafios disponíveis.
- **Terminal de sessão:** logs com digitação animada e heartbeat periódico.
- **Visualização de rede animada:** renderização utilizando Canvas.
- **Navegação modular:** arquitetura organizada em CSS, JavaScript, páginas e serviços.
- **Localização para pt-BR.**
- Estrutura inicial preparada para futuras expansões do launcher.

### Corrigido

- Caracteres especiais escapados corretamente no terminal.
- Pequenos problemas de renderização durante a sequência inicial de boot.

---

## Próximos passos

- **Expansão do Hub de CTFs:** desenvolvimento de engines híbridas, com desafios embutidos e suporte opcional a Docker.
- **Novas experiências de laboratório:** ampliação da integração entre o launcher e os ambientes de testes práticos.
- **Novos desafios e conteúdos:** expansão do catálogo de CTFs, missões e atividades técnicas.
- **Evolução da plataforma:** melhorias contínuas de acessibilidade, desempenho, segurança e experiência do operador.

---

*O projeto segue em desenvolvimento contínuo. Novas funcionalidades, correções e melhorias serão documentadas nas próximas versões.*
