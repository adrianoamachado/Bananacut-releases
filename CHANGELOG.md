# Histórico de versões

Todas as mudanças relevantes do Bananacut ficam aqui, da mais nova para a mais antiga.
O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e as versões seguem o [versionamento semântico](https://semver.org/lang/pt-BR/).

Enquanto o app estiver em alpha, recursos, atalhos e formatos podem mudar de uma versão para outra sem aviso.

## [0.1.0-alpha.11] - 2027-01-01

### Adicionado

- Passo a passo: "Editar print…" abre a imagem do passo no mesmo editor das capturas, com setas, formas, marca-texto, texto, carimbo numerado, desfoque, recorte e colagem. Também abre com duplo clique no print ou `Ctrl+E`. "Aplicar ao passo" leva o resultado para o guia, e dá para editar de novo as anotações enquanto ele estiver aberto.

## [0.1.0-alpha.10] - 2026-12-31

### Alterado

- Capturar área (`PrtSc`) agora também captura janelas: a janela sob o mouse fica contornada e um clique a captura inteira, mesmo com outra por cima. Arrastar continua marcando uma área.
- Para capturar o monitor inteiro em Capturar área, clique fora das janelas (área de trabalho ou barra de tarefas) ou aperte `M`.
- As janelas do próprio Bananacut, como um editor aberto, também podem ser escolhidas.

### Removido

- "Capturar janela", na bandeja e na biblioteca, e o atalho `Alt+PrtSc`, que volta a ser do Windows: Capturar área faz as duas coisas.

## [0.1.0-alpha.9] - 2026-12-23

### Adicionado

- Colar um print dentro do outro: no editor, `Ctrl+V` (ou o botão "Colar") põe a imagem copiada em cima da que está aberta. Arraste para mover e puxe um canto para mudar o tamanho; `Ctrl+Z` desfaz e `Delete` exclui.
- `Ctrl+A` no editor seleciona a imagem inteira, sem marcar área, e `Ctrl+C` a copia com as anotações.

### Corrigido

- O editor não confirmava a cópia quando havia alterações não salvas.
- Botões do editor ficavam cortados com a janela estreita; a largura mínima aumentou.

## [0.1.0-alpha.8] - 2026-12-21

### Adicionado

- Gravar vídeo (`Ctrl+Alt+PrtSc`, "Vídeo" na biblioteca ou "Gravar vídeo" na bandeja), em MP4:
  - Escolha o que gravar com a tela congelada: um clique grava o monitor, arrastar marca uma área e `T` grava a tela inteira, com todos os monitores. "Gravar vídeo da tela inteira", na bandeja, começa direto.
  - Uma barra mostra o tempo gravado, pausa, conclui e descarta; o mesmo atalho também conclui. A barra e a moldura da área não aparecem no vídeo. O ponteiro do mouse aparece.
  - O vídeo vai para `Vídeos\Bananacut` e já fica copiado, pronto para colar num chat ou e-mail. Clicar no aviso abre a pasta; "Abrir pasta de vídeos" na bandeja também.
  - Grava o som do computador e o microfone, cada um com liga e desliga na barra; a escolha fica para a próxima vez. Sem microfone, ou com o microfone bloqueado nas configurações de privacidade do Windows, a barra avisa e o vídeo segue.
  - Usa o codificador de vídeo e de áudio do Windows (da placa de vídeo, quando houver), sem programas extras. 30 quadros por segundo, que podem ser trocados em `videoFrameRate` no `settings.json`.
  - O atalho pode ser trocado em Configurações > Atalhos.

## [0.1.0-alpha.7] - 2026-12-20

### Adicionado

- Gravar passo a passo (`Ctrl+Shift+G`, "Passo a passo" na biblioteca ou "Gravar passo a passo" na bandeja): cada clique vira um print numerado, com o ponto do clique marcado e um texto pronto ("Clique em **Salvar**", "Clique com o botão direito em **Arquivo.txt**").
  - Enter, Esc, Tab e atalhos como `Ctrl+S` viram um passo "Pressione Ctrl+S". O que é digitado nunca é gravado.
  - A barra da gravação mostra quantos passos já foram, pausa, conclui e descarta, e escolhe o que capturar: o monitor do clique, a tela inteira ou uma janela só. Ela não aparece nos prints.
  - Antes de salvar, cada print é tarjado em memória: campos de senha, e o que o OCR do Windows reconhecer como chave SSH, token, e-mail, CPF, CNPJ, cartão ou senha. O print original nunca vai para o disco.
  - Em gerenciadores de senha e terminais (lista em `guideExcludedApps`) nenhum print é tirado, e a barra avisa. Se a janela de um desses apps aparecer no print de outro, só a parte visível dela sai tarjada.
  - Editor do guia: título, texto de cada passo, excluir, duplicar, juntar, subir, descer e arrastar passos (a numeração acompanha), recortar, tarjar uma área num passo ou em todos, trocar o print e a cor da marca do clique.
  - O guia fica salvo em `Documentos\Bananacut\Guias` como `.bcguide` e pode ser aberto de novo pela bandeja ("Abrir guia passo a passo…").
  - Exporta para PDF, Word (.docx) e Markdown (pasta com imagens), ou copia o guia inteiro, com textos e prints, para colar no Word ou num e-mail.

## [0.1.0-alpha.6] - 2026-12-18

### Adicionado

- Captura com rolagem (`Shift+PrtSc`, "Com rolagem" na biblioteca ou "Capturar com rolagem" na bandeja), para páginas, conversas e documentos maiores que a tela:
  - A área que rola sob o mouse fica marcada; um clique escolhe, e arrastar marca uma área à mão.
  - O Bananacut rola sozinho até o fim e junta tudo numa imagem só. Cabeçalhos e rodapés fixos aparecem uma vez só.
  - Mexer no mouse passa a rolagem para você, com a roda. `Enter` conclui e `Esc` cancela.
  - Se outra janela aparecer por cima da área, a rolagem automática para, em vez de rolar a janela errada.
  - A imagem vai até 30.000 px de altura. O atalho pode ser trocado em Configurações > Atalhos.

## [0.1.0-alpha.5] - 2026-12-18

### Adicionado

- Captura de janela (`Alt+PrtSc`, "Janela" na biblioteca ou "Capturar janela" na bandeja): a janela sob o mouse fica realçada e um clique a captura inteira, mesmo com outra janela por cima, sem a sombra e com os cantos arredondados transparentes. Arrastar ainda marca uma área. O atalho pode ser trocado em Configurações > Atalhos.
- Editor: ferramenta Recortar (C). Arraste as alças ou desenhe outra área, `Enter` ou "Recortar" aplica e `Esc` cancela. O recorte entra no desfazer, e as anotações não se perdem: desfazer volta a imagem inteira com tudo no lugar.
- Editor: setas, retângulos, elipses, marca-texto e desfoque selecionados mostram alças para redimensionar; nas setas, as alças mudam as pontas. `Shift` mantém quadrado (ou o ângulo da seta).
- Editor: zoom de 10% a 800% com `Ctrl`+roda do mouse (no ponto do mouse), `Ctrl++` e `Ctrl+-`, `Ctrl+0` para caber na janela e `Ctrl+1` para 100%, ou pelos botões no rodapé. Botão do meio arrasta a imagem ampliada.
- Biblioteca: `Ctrl+V` (ou "Colar" no menu de contexto) cola na pasta selecionada a imagem da área de transferência ou arquivos de imagem copiados no Explorer. "Colar nesta pasta" no menu de uma pasta cola direto nela.
- As novidades de cada versão aparecem na descrição do release e no `CHANGELOG.md` do repositório de releases.

## [0.1.0-alpha.4] - 2026-12-18

### Adicionado

- Configurações em abas: Geral (pasta, tema e inicialização) e Atalhos.
- Aba Atalhos: troca os atalhos de Capturar área e Capturar tela inteira gravando a combinação no próprio campo, desliga um atalho ou volta ao padrão. Cada atalho mostra se está funcionando, se está ocupado por outro programa ou se o substituto está valendo.
- Quando a tecla PrtSc está ocupada (no Windows 11, geralmente pela Ferramenta de Captura), a aba Atalhos explica o motivo, abre a página de teclado das Configurações do Windows e tenta registrar de novo ao voltar para a janela.

### Corrigido

- Se o atalho de captura estava ocupado, o Bananacut passava para `Ctrl+Shift+PrtSc` sem avisar quando abria junto com o Windows, e quem apertava PrtSc achava que o app não funcionava. Agora ele avisa ao abrir, e clicar no aviso abre a aba Atalhos.

## [0.1.0-alpha.3] - 2026-12-18

### Corrigido

- O pacote de instalação e de atualização passa a ser marcado como 64 bits (x64), igual ao app. A alpha.2 saiu marcada como 32 bits; quem a instalou recebe esta versão pela atualização automática.

## [0.1.0-alpha.2] - 2026-12-18

Primeira versão distribuída pelo instalador, com atualização automática.

### Adicionado

- Modo escuro. Por padrão o app segue o modo claro/escuro do Windows e acompanha a troca na hora; o menu da bandeja ganhou "Tema" (Igual ao Windows, Claro, Escuro), e a escolha fica salva em `%APPDATA%\Bananacut\settings.json`.
- Barras de título escuras no tema escuro e menu da bandeja com o visual do Bananacut.
- Biblioteca de capturas, aberta ao clicar no ícone da bandeja (ou em "Abrir biblioteca" no menu):
  - Pastas à esquerda: Geral (a pasta `Imagens\Bananacut`) e as subpastas dela. Dá para criar (`Ctrl+Shift+N`), renomear (`F2`) e excluir (`Del`, vai para a Lixeira).
  - A pasta selecionada é a pasta ativa: as novas capturas são salvas nela, e a escolha fica salva.
  - Miniaturas agrupadas por dia (Hoje, Ontem, data), das mais novas para as mais antigas.
  - Arrastar miniaturas para uma pasta move as capturas; arrastar para fora do app (Explorer, e-mail, chat) leva os arquivos. "Mover para" no menu de contexto faz o mesmo pelo teclado.
  - Duplo clique ou `Enter` abre no editor; `Ctrl+C` copia a imagem (ou os arquivos, se forem várias); `F2` renomeia; `Del` manda para a Lixeira.
  - Capturar área e tela inteira direto da biblioteca, que sai da frente durante a captura.
  - A lista acompanha o que muda na pasta pelo Explorer.
- Barras de rolagem finas nas cores do tema e visual de botão desabilitado.
- Carimbo numerado (antes "passo numerado", tecla `N`):
  - Clique põe o próximo número; arrastar desenha uma caixa com o número no canto, num gesto só (desfeito junto com `Ctrl+Z`).
  - Ao excluir um carimbo, os de número maior descem um, e a sequência fica sem buraco.
  - O botão da ferramenta mostra o próximo número. A contagem recomeça em cada imagem.
  - Cor laranja na paleta e sombra curta sob o carimbo.
- Configurações (no menu da bandeja e no botão de engrenagem da biblioteca):
  - Pasta das capturas, já com a padrão (`Imagens\Bananacut`); "Escolher pasta…", "Abrir no Explorer" e "Usar a pasta padrão". As capturas que já existem ficam onde estão.
  - Tema (Igual ao Windows, Claro, Escuro).
  - Tudo vale na hora e fica em `settings.json`.
- Captura com atraso, para dar tempo de abrir um menu ou arrumar a tela:
  - Botão "Com atraso" na biblioteca e "Capturar com atraso" no menu da bandeja: área ou tela inteira em 3, 5 ou 10 segundos.
  - Contagem regressiva no canto do monitor do mouse, com "Cancelar". Ela não tira o foco de nada (menus abertos continuam abertos) e some antes da captura.
  - `--delay N` (1 a 60 s) junto com `--region` ou `--fullscreen`.
- Instalador e atualização automática (Velopack):
  - `Bananacut-win-Setup.exe` instala na pasta do usuário, sem administrador, com atalho no menu Iniciar e entrada em "Aplicativos instalados".
  - O app procura versões novas 45 s depois de abrir e a cada 4 horas, no repositório público de releases, e baixa só a diferença. Avisa na bandeja quando a versão está pronta; "Reiniciar e atualizar" no menu aplica na hora, ou ela entra sozinha na próxima vez que o app abrir.
  - "Procurar atualizações" no menu da bandeja.
  - `scripts/release.ps1` gera o instalador e, com `-Publish`, publica o release.
- Iniciar com o Windows: ligado ao instalar, com um interruptor em Configurações > Inicialização. Respeita o que for desativado no Gerenciador de Tarefas, e a desinstalação remove a entrada. Ao abrir junto com o Windows, o app fica quieto na bandeja.

### Alterado

- O clique esquerdo no ícone da bandeja abre a biblioteca, em vez de capturar uma área. A captura continua no `PrtSc` e no menu.
- "Abrir pasta de capturas" abre a pasta ativa.
- O app tem um `Main` próprio (`Program.cs`), para o Velopack rodar antes do WPF.

## [0.1.0-alpha.1] - 2026-12-17

Primeira versão alpha.

### Adicionado

- Ícone na bandeja com menu: capturar área, capturar tela inteira, abrir pasta de capturas, Sobre e Sair.
- Atalhos globais: `PrtSc` captura uma área (ou `Ctrl+Shift+PrtSc`, se outro programa já usar a tecla) e `Ctrl+PrtSc` captura todos os monitores.
- Seleção de área com a tela congelada em todos os monitores. O monitor sob o mouse já vem selecionado: um clique captura esse monitor e arrastar seleciona uma área.
- Cada captura é salva em `Imagens\Bananacut` como PNG e copiada para a área de transferência.
- Editor de anotações com seta, retângulo, elipse, marca-texto, texto, passos numerados e desfoque, 6 cores, 3 espessuras, desfazer e refazer, copiar, salvar e salvar como.
- Identidade do Bananacut: ícone, paleta banana e janela Sobre com o mascote, a versão e o selo do estágio.
