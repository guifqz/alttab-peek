# AltTabPeek

Alt+Tab para Windows com prévia ao vivo da janela selecionada, no estilo do KDE: enquanto você segura o Alt,
a janela escolhida aparece no tamanho e no lugar dela. Soltou o Alt, troca.

Aqui ficam só as versões publicadas. O código-fonte é privado.

## Instalar

1. Baixe o [alttabpeek.exe](https://github.com/guifqz/alttab-peek/releases/latest/download/alttabpeek.exe).
2. Abra e responda **Sim** à pergunta de instalar. O Windows pede permissão de administrador.

Ele vai para `C:\Program Files\AltTabPeek`, abre sozinho quando você entra no Windows e não ocupa lugar na
barra de tarefas. Abre como administrador porque, sem isso, o Windows não deixa um programa comum pegar o Alt+Tab quando
a janela em foco é de administrador (Gerenciador de Tarefas, instaladores), e aí aparecia o Alt+Tab do Windows.

Respondendo **Não**, ele roda só até você fechar, sem instalar nada.

## Usar

- Alt+Tab abre a faixa com as janelas. Tab e Shift+Tab andam, as setas também, e um clique escolhe.
- Passar o mouse numa miniatura já mostra a prévia dela, sem clicar.
- Soltar o Alt troca para a janela selecionada. Esc cancela.
- O X no canto da miniatura fecha a janela sem sair do Alt+Tab. Clicar com o scroll na miniatura faz o mesmo.
- Fechou uma janela sem querer, por onde for? Abra o Alt+Tab e, com o Alt segurado, aperte Ctrl+Shift+T: o programa abre
  de novo. Repetir reabre o anterior. O que não
  estava salvo não volta.
- Um toque rápido em Alt+Tab troca direto, sem mostrar a faixa, como no Windows.
- Para ver o menu, aperte Win+R, digite `alttabpeek` e dê Enter: versão, "Iniciar com o Windows", "Procurar atualização" e "Sair".

## Atualização

Ele procura versão nova ao abrir e depois a cada minuto. Quando acha, baixa, confere a
assinatura digital e só então troca o arquivo e reabre. Se a assinatura não bater, a versão é descartada.

## Desinstalar

Configurações > Aplicativos > Aplicativos instalados > AltTabPeek > Desinstalar. O Alt+Tab volta a ser o do
Windows.

## Limites

- Jogo em tela cheia exclusiva não mostra prévia. Em janela sem borda, mostra.
- Precisa de Windows 10 ou 11, 64 bits.
