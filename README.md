# Escuta Ativa

Aplicativo web de letramento digital para pessoas com 60 anos ou mais. Por voz e em linguagem simples, ele ensina tarefas do dia a dia no celular e ajuda a identificar mensagens de golpe.

Projeto desenvolvido no módulo **RiseUp 2026.2**, da Residência em Software e IA do **Porto Digital**, no curso de Análise e Desenvolvimento de Sistemas da **Faculdade Senac Pernambuco**.

**Demonstração:** [escuta-ativa-eta.vercel.app](https://escuta-ativa-eta.vercel.app/)

## O problema

Pessoas com 60 anos ou mais enfrentam barreiras no uso do smartphone, como dificuldades motoras e cognitivas, insegurança e exposição a golpes. Isso limita a autonomia em tarefas como comunicação, pagamentos e acesso a serviços.

A equipe entrevistou cinco pessoas de 61 a 89 anos. Todas relataram ao menos uma tentativa de golpe por ligação ou WhatsApp, e uma delas perdeu R$ 6.000,00 ao clicar em um link falso. Três preferiam falar a digitar, e três relataram dificuldades de memória e concentração. Essas respostas definiram as três funções do aplicativo.

## Funcionalidades

**Perguntar falando.** A pessoa faz a pergunta em voz alta, confere o texto que o aplicativo entendeu e recebe a resposta em até cinco passos curtos, mostrados um por vez e lidos em voz. Cada passo pode trazer uma ilustração da tela do celular, com um dedo indicando onde tocar. Se não encontrar um botão no próprio aparelho, a pessoa pode pedir outra explicação para aquele passo.

**Isso é golpe?** A pessoa cola ou dita uma mensagem recebida, e o aplicativo a classifica como provável golpe, suspeita ou sem sinais de golpe, sempre com o motivo e uma orientação prática. Antes de qualquer envio, o aplicativo detecta senhas e códigos na mensagem, bloqueia o envio e alerta o usuário.

**Lições.** São tutoriais curtos, como fazer um Pix com segurança ou mandar uma foto pelo WhatsApp. Cada passo traz uma ilustração da tela do celular, com um dedo e um círculo pulsando sobre o ponto onde tocar. O conteúdo foi revisado pela equipe e continua funcionando sem internet.

**Ajustes.** A pessoa escolhe o tamanho da letra, liga ou desliga a leitura em voz, ajusta a velocidade da fala e escolhe a voz. Os ajustes ficam salvos só no aparelho, sem cadastro e sem senha. Para silenciar o aplicativo sem entrar em Ajustes, há um botão de som no topo da tela inicial e das telas internas.

## Uso de inteligência artificial

O **Gemini 3.5 Flash-Lite**, acessado pelo **Firebase AI Logic**, atende duas tarefas: a resposta passo a passo e a classificação de golpes. Ele sempre devolve JSON, e o aplicativo decide como exibir cada campo. Essa separação garante cinco coisas:

- **Formato validado:** respostas fora do formato, com mais de cinco passos ou com frases longas são descartadas.
- **Rótulos controlados pelo app:** o título, a cor e o ícone do resultado de golpe vêm do aplicativo, e não da IA. Por isso, uma mensagem nunca é apresentada como "segura".
- **Ilustrações sem imagens geradas:** a IA não desenha. Para cada passo, ela escolhe um de 16 modelos de tela (aplicativos, lista de opções, menu, chave liga/desliga, barra, botões, campo, gesto, conversa, chamada, câmera, teclado, botões do aparelho, painel de atalhos, botões de navegação e galeria de fotos) e preenche os textos. O app valida a descrição, inclusive se o elemento apontado pelo dedo é o mesmo citado no texto do passo, e desenha com as mesmas peças das lições; nomes longos são abreviados no desenho. Na dúvida, o passo aparece só com o texto.
- **Documentação da IA com uma fonte só:** os limites de cada modelo e os exemplos enviados ao Gemini vêm do mesmo código que valida as respostas, e um teste confere que todo exemplo passa na validação.
- **Serviço trocável:** o serviço de IA segue uma interface única (`ServicoIA`). O Gemini e uma versão simulada, usada em desenvolvimento e como reserva na demonstração, podem ser trocados sem alterar as telas.

**Segurança e privacidade.** O app é só front-end: a chave do Gemini fica guardada no Firebase, nunca no navegador. O **App Check com reCAPTCHA Enterprise** confere, de forma invisível, que cada pedido vem do próprio app, nos domínios autorizados. Antes de qualquer envio, números longos (CPF, cartão, conta) e valores de senha ou código são trocados por "••••", e o "Isso é golpe?" bloqueia mensagens com senhas e códigos. A mensagem analisada vai separada das instruções, para a IA não obedecer a ordens escritas dentro dela.

As lições não usam IA, o que reduz o risco de instruções incorretas nos conteúdos de aprendizagem.

## Acessibilidade

- Botões principais com no mínimo 88 px de altura (cerca de 14 mm), conforme estudos com pessoas acima de 65 anos. Os botões redondos Voltar e Som medem 56 px na tela, com área de toque ampliada ao redor.
- Letra base de 20 px, ajustável para 23 px ou 26 px.
- Fonte [Atkinson Hyperlegible Next](https://www.brailleinstitute.org/freefont/), desenvolvida pelo Braille Institute para pessoas com baixa visão.
- Contraste mínimo de 4,5:1. Os ícones vêm acompanhados de texto; os únicos botões só com ícone, Voltar e Som, têm o mesmo formato, ficam sempre no mesmo lugar e trazem o nome para leitores de tela.
- Cabeçalho simétrico: Voltar e Som com a mesma forma e o título no centro exato da tela.
- Navegação com no máximo dois níveis.
- Botão de silêncio na tela inicial e nas telas internas: corta a fala na hora e confirma a mudança em palavras ("Som desligado").
- Leitura em voz de todas as respostas e confirmação do texto falado antes do envio.
- Destaque palavra por palavra do trecho que está sendo lido, para que pessoas com pouca familiaridade com a leitura acompanhem o áudio com os olhos. O botão cujo nome é falado ganha um contorno.
- Textos sobre uma bandeja opaca ("folha de leitura") no menu, no Perguntar e no Isso é golpe?, para que as ondas animadas do fundo não atrapalhem a leitura, como relataram os usuários.
- Ilustrações de tela em cada passo das lições, indicando onde tocar.
- Botões com sombra que "afundam" ao toque, confirmando visualmente a ação.
- Linguagem simples, sem termos em inglês.
- Respeito à preferência do sistema por menos animação.
- Representatividade: o símbolo do aplicativo usa um tom de marrom que representa pessoas negras.

**Verificação.** O [axe-core](https://github.com/dequelabs/axe-core) não aponta violações das regras WCAG 2.2 (níveis A e AA) nas nove telas e estados principais, em celulares de 320 a 390 px de largura e com os tamanhos de letra Normal e Maior.

**Limitação conhecida.** Na tela de Ajustes, com a letra Maior em celulares de 360 px de largura, o par de botões "Devagar / Normal" ultrapassa a largura da tela em poucos pixels e permite arrastar a página para o lado.

## Tratamento de falhas

| Situação                                 | Comportamento                                     |
| ---------------------------------------- | ------------------------------------------------- |
| Resposta demorada                        | Aviso "Estou pensando..." após 5 s                |
| Sem resposta                             | Encerramento em 15 s, com opção de tentar de novo |
| Serviço indisponível                     | Nova tentativa automática após 2 s                |
| Limite de requisições (429)              | Aviso de pausa, sem nova tentativa                |
| Resposta fora do formato                 | Descarte e mensagem de erro                       |
| Sem internet                             | Aviso na tela; as lições continuam disponíveis    |
| Microfone bloqueado ou sem suporte a voz | Opção de escrever a pergunta                      |

Os estados de erro podem ser reproduzidos acrescentando `?simular=lento`, `timeout`, `indisponivel`, `formato` ou `limite` ao endereço das telas `#/perguntar` e `#/golpe`. Com `?simular=normal`, as telas respondem com o serviço simulado em vez do Gemini.

## Tecnologias

- **React 19 + TypeScript**, com build pelo **Vite**
- **React Router**, com rotas por hash
- **Web Speech API** para reconhecimento de fala e leitura em voz
- **Firebase AI Logic + Gemini 3.5 Flash-Lite** como serviço de IA, protegido por **App Check (reCAPTCHA Enterprise)**, com versão simulada para desenvolvimento e demonstração
- **Vitest** para testes automatizados, **ESLint** e **Prettier** para padronização do código
- **CSS** com design system próprio, sem bibliotecas de componentes
- **Vercel** para publicação

## Arquitetura

O código é organizado **por funcionalidade**: cada tela tem sua pasta com a página, a lógica, os componentes e os estilos. O que é usado por várias telas fica em `compartilhado/`, e o acesso a recursos externos (IA, voz do navegador) fica em `servicos/`.

```
src/
├── app/                 montagem do app: provedores, rotas e tratamento de erros inesperados
├── funcionalidades/
│   ├── inicio/          T2 Início: logo, pergunta, botões de ouvir e de silêncio e as três opções
│   ├── boas-vindas/     T1 primeiro acesso: letra e leitura em voz
│   ├── assistente/      T3 Perguntar: máquina de estados, hook e componentes de cada etapa
│   ├── golpe/           T6 Isso é golpe?: máquina de estados, níveis de alerta e resultado
│   ├── licoes/          T4 e T5: conteúdo (JSON), lista, lição e ilustrações de cada passo
│   └── ajustes/         T7: letra, leitura em voz, velocidade e escolha da voz
├── compartilhado/
│   ├── componentes/     Botão, BotaoSom, Tela, PassoAPasso, TextoLido, Ondas, EstadoErro, ícones...
│   ├── ilustracoes/     peças de desenho e os 16 modelos de tela usados nas respostas do assistente
│   ├── marca/           símbolo do Escuta Ativa
│   ├── preferencias/    ajustes do usuário, guardados só no aparelho
│   ├── hooks/           estado da conexão
│   └── utilitarios/     funções puras de texto
├── servicos/
│   ├── ia/              contrato, validação das respostas e das ilustrações, regras de chamada,
│   │                    gemini/ (conexão, instruções, exemplos e esquemas) e simulado/
│   ├── voz/             leitura em voz com destaque, escolha da voz e reconhecimento de fala
│   └── seguranca/       detecção e mascaramento de senhas, códigos e documentos antes do envio
├── estilos/             tokens (cores e medidas), base, layout e componentes básicos
└── tipos/               tipos da API de reconhecimento de fala do navegador
```

**Decisões principais**

- **Lógica separada da tela.** As telas com fluxo (Perguntar e Isso é golpe?) usam uma máquina de estados em função pura (`maquinaDoAssistente.ts`, `maquinaDoGolpe.ts`), testada isoladamente. Um hook (`useAssistente`, `useVerificacaoGolpe`) liga a máquina ao microfone, à IA e à voz, e a página só desenha a etapa atual.
- **Contrato único para a IA.** As telas dependem apenas da interface `ServicoIA`. O Gemini e o serviço simulado são escolhidos em um único ponto (`servicos/ia/index.ts`). A lógica do Gemini recebe a conexão como parâmetro e é testada sem rede.
- **Estilos ao lado de quem os usa.** Tokens e base são globais; cada tela e cada componente importa o próprio CSS.
- **Sem carregamento sob demanda das telas**, de propósito: depois do primeiro acesso, o app inteiro está no aparelho, e as lições abrem mesmo sem internet.
- **Testes ao lado do código** (`*.test.ts`): validação das respostas e das ilustrações da IA, documentação e pedidos enviados ao Gemini, respostas simuladas, máquinas de estados, detecção e mascaramento de dados sensíveis, escolha de voz e utilitários.

## Como executar

```bash
npm install
npm run dev      # servidor de desenvolvimento
npm run check    # tipos, regras de código (ESLint) e testes
npm run build    # versão de produção em dist/
```

O reconhecimento de fala exige `localhost` ou HTTPS. O Gemini só atende os domínios autorizados no App Check; em execução local, acrescente `?simular=normal` ao endereço para usar o serviço simulado.

## Equipe

- Carlos Vinícius Costa da Silva
- Fabian Gomes Souza
- João Apuã de Melo
- Luíza Vieira Cavalcanti

Recife, 2026.
