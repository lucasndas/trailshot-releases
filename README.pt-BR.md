<p align="center">
  <img src="docs/img/icone.png" width="88" alt="">
</p>

<h1 align="center">Trailshot</h1>

<p align="center">
  <a href="README.md">English</a> &nbsp;|&nbsp; <b>Português</b>
</p>

<p align="center">
  <b>Peça e o seu agente de IA documenta.</b><br>
  Terminou um fluxo, uma tela nova ou uma entrega? Peça ao seu agente de IA. Ele usa os programas no Windows, marca o que importa e entrega prints, GIFs, vídeos e um README.
</p>

<p align="center">
  <a href="https://get.microsoft.com/installer/download/9NTB55V2XNVS?referrer=appbadge&source=github"><picture><source media="(prefers-color-scheme: dark)" srcset="https://get.microsoft.com/images/pt-br%20light.svg"><img src="https://get.microsoft.com/images/pt-br%20dark.svg" width="200" alt="Baixar na Microsoft Store"></picture></a>
</p>

<p align="center">
  <a href="#conectar-o-seu-agente">Conectar o seu agente</a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://trailshot.app/pt/">trailshot.app</a>
</p>

<p align="center">
  <a href="https://github.com/lucasndas/trailshot-releases/releases/latest"><img alt="Versão mais recente" src="https://img.shields.io/github/v/release/lucasndas/trailshot-releases?label=mais%20recente&color=1968c8"></a>
</p>

Funciona com **Claude Code, Cursor, VS Code, Claude Desktop, Codex** e outros agentes com MCP. Para você: Print Screen instantâneo, cores certas no HDR, vídeo e GIF.

**Grátis** para Windows 10 e 11 (64 bits). Sem conta e sem telemetria. Código fechado: este repositório guarda os instaladores e as notas das versões.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/01-abrir-geral-escuro-recorte.png">
    <img src="docs/img/01-abrir-geral-recorte.png" width="820" alt="Recorte de um print entregue pelo agente: nas Configurações do Trailshot, uma caixa vermelha em Geral, uma seta e a legenda “1. Abra Geral”; o caminho da pasta, que tinha o nome do usuário, borrado">
  </picture>
  <br>
  <sub>Recorte de um print entregue pelo agente numa sessão real (Claude Code, 3 de dezembro de 2026), <code>01-abrir-geral.png</code>.</sub>
</p>

## O que o seu agente entrega

Você só pede. O agente abre o programa, chega em cada passo e captura. Ele marca o botão ou o campo que importa, grava um GIF ou um vídeo do que se mexe e escreve o README. Antes de seguir, ele olha cada imagem: se algo cobriu o botão ou uma marca caiu no lugar errado, ele percebe e corrige.

**Sessão real com o Claude Code, em 3 de dezembro de 2026.** Você: *"Documente como deixar o Trailshot em inglês, com prints marcados e um GIF dos cliques."*

1. `01-abrir-geral.png`: caixa e seta em Geral; o caminho da pasta, que tinha o nome do usuário, borrado. A nota dele caiu em cima do borrado: o agente viu e mudou de lugar. Conferido.
2. `02-escolher-english.png` e `02-geral-e-english.gif`: caixa em English, e os dois cliques gravados com o cursor do agente. Conferido.
3. `03-em-ingles.png`: a tela já em inglês, com English marcado. Conferido.

Salvo em `Imagens\Trailshot\trailshot-em-ingles\` com um `README.md`.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/02-geral-e-english-escuro.gif">
    <img src="docs/img/02-geral-e-english.gif" width="820" alt="Gravação feita pelo agente: nas Configurações do Trailshot, o cursor dele vai até Geral com a narração “clicar em Geral”, depois até English, e a tela inteira passa para o inglês">
  </picture>
  <br>
  <sub>O GIF dessa sessão, gravado pelo próprio agente com o Trailshot: o cursor e a narração são dele.</sub>
</p>

**Peça do seu jeito:**

- **Uma entrega:** *"Mostre o que mudou nesta entrega, com um print marcado de cada tela nova."*
- **O manual de um fluxo:** *"Faça o passo a passo de como emitir uma nota, com um GIF do final."*
- **Um bug:** *"Grave um vídeo do erro acontecendo e marque onde ele aparece."*
- **Um pull request:** *"Tire o antes e o depois da tela de login e coloque no PR."*

Muitas ferramentas de print para agentes só enxergam páginas da web. O Trailshot captura o que estiver na tela do Windows: programas, jogos, vários monitores.

## Conectar o seu agente

1. [Instale o Trailshot](#instalacao) e deixe ele aberto: ele fica na bandeja, perto do relógio.
2. Em Configurações, **Agentes de IA**, ligue **Permitir agentes de IA** e copie a configuração do seu programa (**Claude Code**, **Codex**, **Cursor** ou **VS Code**): ela já vem com a sua chave de acesso e o caminho certo do Trailshot. Isso deixa o agente ver a tela; usar os programas continua desligado até você permitir em Ações do agente.
3. Cole onde o seu agente lê os servidores MCP (veja o seu programa abaixo) e abra uma conversa nova.

<!-- gerado:conectar-md (fonte: docs/fonte/conectar.toml; rode python tools/docs.py, não edite aqui) -->
**Claude Code:** Clique em **Claude Code** no Trailshot e cole no terminal. Para digitar à mão (PowerShell):

```powershell
claude mcp add --scope user trailshot --env TRAILSHOT_TOKEN=SUA_CHAVE -- "$env:LOCALAPPDATA\Programs\Trailshot\trailshot.exe" --mcp
```

Ou instale como plugin, que traz também uma skill para documentar um fluxo passo a passo. No Claude Code, rode estas linhas; ele pede a sua chave de acesso:

```
/plugin marketplace add lucasndas/trailshot-releases
/plugin install trailshot@trailshot
```

**Cursor e Claude Desktop:** Clique em **Cursor** no Trailshot e cole no arquivo de MCP do programa: no Cursor, `~/.cursor/mcp.json` (Configurações, MCP); no Claude Desktop, Configurações, Desenvolvedor, Editar configuração. Ele tem este formato:

```json
{
  "mcpServers": {
    "trailshot": {
      "command": "C:\\Users\\SEU_USUARIO\\AppData\\Local\\Programs\\Trailshot\\trailshot.exe",
      "args": ["--mcp"],
      "env": { "TRAILSHOT_TOKEN": "SUA_CHAVE" }
    }
  }
}
```

**VS Code:** Clique em **VS Code** no Trailshot e cole no `mcp.json` (ele usa `servers` no lugar de `mcpServers`):

```json
{
  "servers": {
    "trailshot": {
      "type": "stdio",
      "command": "C:\\Users\\SEU_USUARIO\\AppData\\Local\\Programs\\Trailshot\\trailshot.exe",
      "args": ["--mcp"],
      "env": { "TRAILSHOT_TOKEN": "SUA_CHAVE" }
    }
  }
}
```

**Codex:** Clique em **Codex** no Trailshot e cole no terminal (PowerShell):

```powershell
codex mcp add trailshot --env TRAILSHOT_TOKEN=SUA_CHAVE -- "$env:LOCALAPPDATA\Programs\Trailshot\trailshot.exe" --mcp
```

Ou instale como plugin, que traz também a mesma skill. Guarde a chave de acesso uma vez, adicione o plugin e reinicie o Codex (PowerShell):

```powershell
setx TRAILSHOT_TOKEN "SUA_CHAVE"
codex plugin marketplace add lucasndas/trailshot-releases
codex plugin add trailshot@trailshot
```

**Gemini CLI:** Instale a extensão no terminal. Ela pede a sua chave de acesso (Copiar, ao lado de Chave de acesso no Trailshot):

```powershell
gemini extensions install https://github.com/lucasndas/trailshot-releases
```

Instalou pela **Microsoft Store**? Os botões do Trailshot já usam o caminho certo. Se for digitar um comando à mão, use `%LOCALAPPDATA%\Microsoft\WindowsApps\trailshot.exe` no lugar de `%LOCALAPPDATA%\Programs\Trailshot\trailshot.exe`. Os plugins e a extensão do Gemini acham qualquer um dos dois.
<!-- /gerado:conectar-md -->

Escrevendo à mão, troque `SUA_CHAVE` pela sua chave de acesso (Copiar, ao lado de Chave de acesso) e, no JSON, `SEU_USUARIO` pela pasta do seu usuário do Windows. O mais fácil é colar o que o Trailshot copia, que já vem pronto. O Trailshot funciona como servidor MCP local via stdio: sem porta de rede. Guarde a chave nas configurações do seu usuário, não num arquivo de projeto que vai para o git; se ela vazar, clique em **Gerar nova** nas Configurações.

<details>
<summary><b>Não conecta?</b></summary>

- **O agente não tem as ferramentas do Trailshot?** Abra uma conversa nova: os agentes leem os servidores MCP quando a conversa começa. No Claude Code, `claude mcp list` mostra se ele está conectado.
- **O agente diz que não consegue falar com o Trailshot?** Confira se o Trailshot está aberto (o ícone perto do relógio) e se Permitir agentes de IA está ligado: desligado, nada fica escutando.
- **Um aviso no canto diz que a chave está errada?** Você gerou uma chave nova: copie a configuração do seu programa de novo.
- **Usa o `trailshot.exe` sem instalar?** Use a configuração copiada pelo próprio Trailshot: ela tem o caminho certo.
- **Funciona no PC, mas não no WSL, num contêiner ou em outro computador?** O Trailshot só atende programas do seu usuário do Windows no mesmo PC. Rode o agente pelo lado do Windows.
- **Nada disso resolveu?** [Abra um problema no GitHub](https://github.com/lucasndas/trailshot-releases/issues) ou escreva para hello@trailshot.app, contando o que aparece.

</details>

<details>
<summary><b>Todas as ferramentas que o agente recebe</b></summary>

| Ferramenta | O que faz |
|---|---|
| `capture` | Print de um monitor, de uma região ou de uma janela (mesmo coberta por outras), com as cores certas no HDR. Pode salvar com nome, numa pasta, para o fluxo documentado ficar em ordem, desenhar setas, retângulos, marca-texto e texto, borrar dados pessoais e copiar para a área de transferência se você deixar. |
| `annotate` | Anota um print salvo com as mesmas ferramentas que você usa (seta, retângulo, marca-texto, linha, texto e borrar). Anotar de novo troca as marcas anteriores, então o agente corrige uma que caiu no lugar errado. |
| `record` | MP4 ou GIF de um monitor, de uma região ou de uma janela, até o limite que você definir. Pode borrar dados pessoais no vídeo (pelo nome do elemento, acompanhando a página quando ela muda, ou por uma área), e o agente pode agir enquanto grava: o cursor e a narração dele aparecem no vídeo. Você vê a barra de gravação e pode parar. |
| `list_monitors`, `list_windows` | Os monitores e as janelas abertas, com nome e tamanho (inclusive a janela de Configurações do Trailshot, para o agente documentar o próprio Trailshot). |
| `find_elements` | Os botões, campos e links de uma janela, pelo nome, com a posição exata. As anotações podem apontar para um elemento pelo nome em vez de pixels. |
| `get_settings` | Os limites que você definiu, antes de começar. |
| `request_settings_change` | Pedir uma gravação mais longa ou imagens maiores, se você deixar. |
| `desktop_*` | Usar os programas: ler a janela, clicar, preencher campos, escolher opções, rolar, apertar teclas e abrir programas. **Só se você permitir** (veja abaixo). Umas 55 ferramentas do [agent-desktop](https://github.com/vercel-labs/agent-desktop), de código aberto (Vercel Labs, Apache-2.0), que vai junto com o Trailshot. Elas sempre aparecem na lista; com as Ações do agente desligadas, o Trailshot recusa. |

Toda imagem devolvida diz como os pixels dela correspondem às coordenadas da tela.

</details>

## Você decide até onde ele vai

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/config-agentes-claro.png">
    <img src="docs/img/config-agentes-escuro.png" width="720" alt="Configurações, página Agentes de IA: permitir agentes, conectar um agente (comando ou JSON), chave de acesso, permissões para prints e gravações, mudanças pedidas pelo agente e área de transferência, e os limites de gravação, de tamanho da imagem e a espera após chave errada">
  </picture>
</p>

- **Desligado até você ligar.** Ligado, o Trailshot só atende o seu próprio usuário do Windows, não abre porta de rede e todo pedido precisa da sua chave de acesso. Uma chave nova cancela a antiga na hora.
- **Sempre à vista:** enquanto um agente usa o Trailshot, um indicador no alto da tela diz qual e a última coisa que ele fez, azul quando ele só vê a tela e âmbar quando age. O botão Parar para as ações do agente, ou desliga o acesso de agentes se ele só estava olhando.
- **Prints e gravações:** perguntar antes ou só mostrar no indicador. Os pedidos aparecem no canto da tela sem tirar o foco do seu jogo, e nem o indicador nem os avisos aparecem nos seus prints ou gravações.
- **Os seus limites:** o tempo máximo de gravação (ou nenhuma gravação) e o tamanho das imagens enviadas ao agente.
- **Mudar configurações é com você:** o agente pode pedir; você escolhe se é recusado, perguntado ou permitido. O acesso e a chave nunca ficam por conta do agente.
- **Para onde vão os seus prints:** o Trailshot não manda nada para lugar nenhum. As imagens vão só para o agente que você conectou e, dele, para o provedor de IA dele; para telas sensíveis, use borrar, uma imagem menor ou *Perguntar*. A busca por atualizações só fala com o GitHub e pode ser desligada.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/aviso-pedido-claro.png">
    <img src="docs/img/aviso-pedido-escuro.png" width="440" alt="O Claude Code pede permissão para gravar vídeo da janela do Chrome por 30 s, com os botões Negar e Permitir e o tempo que falta para negar sozinho">
  </picture>
  <br>
  <sub><b>Perguntar antes:</b> nada é capturado até você clicar em Permitir.</sub>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/aviso-mudanca-claro.png">
    <img src="docs/img/aviso-mudanca-escuro.png" width="440" alt="O Claude Code pede para aumentar a duração máxima das gravações de 1 para 2 minutos e explica o motivo">
  </picture>
  <br>
  <sub><b>Mudar um limite:</b> o agente diz o que precisa e por quê.</sub>
</p>

### Quando o agente usa os seus programas

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/config-acoes-claro.png">
    <img src="docs/img/config-acoes-escuro.png" width="720" alt="Configurações, página Ações do agente: clicar, digitar e abrir programas (não permitir, perguntar ou permitir), mostrar o cursor do agente, mouse e teclado de verdade, o atalho para parar o agente e como é protegido">
  </picture>
</p>

- **Desligado por padrão.** Em Configurações → Ações do agente: não permitir (o padrão), perguntar antes de cada ação (com *Tudo por 5 min* para não perguntar por um tempo) ou permitir com um aviso.
- **Fora do seu caminho.** Ele age pela acessibilidade do Windows: os programas que ele abre ficam atrás das suas janelas e o seu mouse continua seu. Um segundo cursor, só dele, mostra onde ele age; se o programa estiver coberto, um aviso diz o que ele está fazendo.
- **Nunca digita senhas.** Campos de senha são sempre recusados, mesmo com tudo permitido.
- **Mouse e teclado de verdade** fica desligado a não ser que você ligue, para programas sem controles acessíveis; aí o agente move o seu mouse.
- **Para na hora:** Ctrl+Shift+F12, um clique no ícone perto do relógio (âmbar enquanto o agente age) ou o botão *Parar* do aviso.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/indicador-agindo-claro.png">
    <img src="docs/img/indicador-agindo-escuro.png" width="560" alt="O indicador no alto da tela: “Claude Code está agindo”, “Clicar em “Salvar” no Bloco de Notas · agora”, com o botão Parar e uma setinha para recolher">
  </picture>
  <br>
  <sub><b>Enquanto um agente usa o Trailshot:</b> quem é e a última coisa que fez. Parar fica a um clique; a setinha recolhe.</sub>
</p>

Mais em [Como o acesso de agentes é protegido](https://trailshot.app/pt/seguranca/#agentes).

## E para você: aperte Print Screen e cole

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/demo-escuro.gif">
    <img src="docs/img/demo.gif" width="800" alt="No VS Code, o Print Screen congela a tela, a pasta de uma sessão do agente é selecionada, uma seta é desenhada até o README dela e a imagem é copiada">
  </picture>
</p>

A tela congela, você arrasta sobre o que quer e, ao soltar, a imagem já está na área de transferência: o Ctrl+V funciona na hora. Uma tela inteira de 3440×1440 vai em 16 ms (medido).

Passe o mouse sobre uma janela, um painel ou até um botão dentro do navegador e clique: o Trailshot seleciona exatamente aquilo. A rodinha do mouse troca de nível (botão, painel, janela). Depois é só ajustar as bordas e anotar com lápis, linha, seta, retângulo, marca-texto, texto e borrar, em oito cores, com desfazer. Copiar continua sendo só o Enter.

### Esconda nomes, e-mails e telefones

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/borrar-escuro.gif">
    <img src="docs/img/borrar.gif" width="800" alt="Print Screen numa lista de clientes de exemplo, a ferramenta Borrar passa por cima das colunas de e-mail e telefone, que ficam ilegíveis, e a imagem é copiada">
  </picture>
</p>

Escolha **Borrar** (o ícone de gota) na barra e arraste por cima do que não pode aparecer: fica ilegível antes de o print sair da sua tela (a lista acima é de exemplo). O seu agente também borra, nos prints e nas gravações: num fluxo documentado, ele esconde os dados pessoais antes de entregar a trilha.

## Vídeo e GIF

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/gravando-escuro.png">
    <img src="docs/img/gravando.png" width="800" alt="Região marcada em vermelho com a barra de gravação: tempo, som do computador, microfone, pausar e parar">
  </picture>
</p>

- **Vídeo MP4** (H.264 ou HEVC) com o encoder de hardware da sua placa de vídeo, com o som do computador e o microfone que você escolher. Dá para ligar e desligar cada um, ou trocar de microfone, durante a gravação.
- **GIF** com as cores escolhidas quadro a quadro; cada quadro guarda só o que mudou, então os arquivos ficam pequenos.
- Grave uma região, uma janela (seguida se você mover) ou a tela inteira. A gravação atravessa monitores e pausa sozinha se a janela gravada for minimizada.

## As cores certas, até com o HDR ligado

| Print comum | Trailshot |
|---|---|
| <img src="docs/img/hdr-antigo.jpg" alt="A foto HDR capturada do jeito comum: o céu e o sol estouram e as cores mudam"> | <img src="docs/img/hdr-trailshot.jpg" alt="A mesma foto HDR capturada pelo Trailshot: o céu e o sol ficam como na tela"> |

Muitas ferramentas de captura leem a tela pelo caminho antigo do Windows: com o HDR ligado, o céu e o sol estouram e as cores mudam. O Trailshot captura a imagem completa e converte com o nível de branco do seu monitor. O print fica igual ao que você vê, em fotos, vídeos e jogos, e o seu agente recebe as mesmas cores.

<sub>A mesma foto HDR, no mesmo monitor, capturada pelos dois caminhos. Foto: Spruit Sunrise, de Greg Zaal (Poly Haven, domínio público).</sub>

## Configurações e atalhos

Toda mudança vale na hora, sem botão de salvar. Os atalhos são configuráveis e o Trailshot avisa quando um deles já é usado por outro programa. A janela segue o tema claro ou escuro do Windows, funciona inteira pelo teclado e com leitores de tela, e o programa todo fala português e inglês (Automático segue o idioma do Windows).

| Atalho padrão | O que faz |
|---|---|
| Print Screen | Print de uma região |
| Shift+Print Screen | Gravar vídeo |
| Ctrl+Shift+Print Screen | Gravar GIF |
| Ctrl+Shift+F9 / F10 | Pausar / parar a gravação |
| Ctrl+Shift+F7 / F8 | Som do computador / microfone |
| Ctrl+Shift+F12 | Parar as ações do agente |

<a id="instalacao"></a>

## Instalação

1. Instale pela **[Microsoft Store](https://get.microsoft.com/installer/download/9NTB55V2XNVS?referrer=appbadge&source=github)**: o link baixa um instalador pequeno da Microsoft que coloca o Trailshot no seu PC, sem aviso do Windows. Também está na [página da loja](https://apps.microsoft.com/detail/9NTB55V2XNVS).
2. O Trailshot fica na bandeja, perto do relógio. Clique com o botão direito para abrir as Configurações.

Depois: [conecte o seu agente](#conectar-o-seu-agente).

**Prefere sem a loja?** Baixe o **[trailshot-setup.exe](https://github.com/lucasndas/trailshot-releases/releases/latest/download/trailshot-setup.exe)** (4 MB, sempre a versão mais recente) e abra. Ele instala só para o seu usuário, sem pedir senha de administrador, e recebe as versões novas assim que saem.

Prefere não instalar? Baixe o **trailshot.exe** da [versão mais recente](https://github.com/lucasndas/trailshot-releases/releases/latest) e abra direto (as ações do agente precisam do instalador, que traz o componente agent-desktop).

**"O Windows protegeu o computador"** (só no instalador do GitHub ou no `trailshot.exe`): é o SmartScreen; eles ainda não têm assinatura digital, então o Windows mostra esse aviso na primeira vez. Clique em *Mais informações* e depois em *Executar assim mesmo*.

**Para conferir o download**, baixe o `SHA256SUMS.txt` da mesma [versão](https://github.com/lucasndas/trailshot-releases/releases/latest) e, no PowerShell, na pasta do download, rode `Get-FileHash .\trailshot-setup.exe`. O `Hash` que aparece tem que ser igual ao da linha de `trailshot-setup.exe` no `SHA256SUMS.txt` (maiúsculas ou minúsculas não importam).

**O Print Screen abre a Ferramenta de Captura?** Na página Geral das Configurações, o Trailshot mostra um aviso e corrige com um clique.

**Para desinstalar**, use Configurações do Windows → Aplicativos. O `trailshot.exe` sem instalar deixa só as configurações em `%APPDATA%\Trailshot`.

## Atualizações

Instalado pela Microsoft Store, a própria loja atualiza (a versão nova chega lá depois da certificação da Microsoft). Pelo instalador do GitHub, o Trailshot procura versões novas sozinho e avisa com uma notificação; um clique atualiza e abre de novo. Depois de atualizar, outra notificação mostra o que mudou, e a página Novidades nas Configurações guarda o histórico de todas as versões. Dá para desligar a busca em Configurações → Geral.

## Requisitos

Windows 10 ou 11, 64 bits. Nas edições "N" do Windows, a gravação de vídeo precisa do Media Feature Pack.

## Suporte, privacidade e termos

- Achou um problema ou tem uma ideia? [Abra um problema no GitHub](https://github.com/lucasndas/trailshot-releases/issues/new/choose).
- Gosta do Trailshot? [Patrocine no GitHub Sponsors](https://github.com/sponsors/lucasndas) ou deixe uma avaliação na [Microsoft Store](https://apps.microsoft.com/detail/9NTB55V2XNVS). Tudo o que ele faz hoje continua grátis; outros jeitos de ajudar estão em [trailshot.app/pt/apoiar](https://trailshot.app/pt/apoiar/).
- Algo em particular, ou um problema de segurança? Escreva para hello@trailshot.app (para segurança, com "Segurança" no assunto; [detalhes](https://trailshot.app/pt/seguranca/)).
- [Política de privacidade](https://trailshot.app/pt/privacidade/) e [termos de uso](https://trailshot.app/pt/termos/).

## Licenças

O Trailshot é gratuito, conforme os [termos de uso](https://trailshot.app/pt/termos/); o código-fonte não é público. Ele usa a fonte [IBM Plex Sans](https://github.com/IBM/plex) (SIL Open Font License) e, nas ações do agente, o [agent-desktop](https://github.com/vercel-labs/agent-desktop) (Apache-2.0). A lista completa está em [trailshot.app/pt/licencas](https://trailshot.app/pt/licencas/) e no THIRD-PARTY-NOTICES.txt da pasta de instalação.
