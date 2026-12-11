# EspaçoC — beta 1.3.1

Aplicativo para Windows que mostra o armazenamento da unidade do Windows e analisa locais conhecidos de arquivos temporários e caches.

## Download

[Baixar EspaçoC 1.3.1 beta (ZIP)](https://github.com/Pirce1991/EspacoC/raw/refs/heads/main/downloads/EspacoC-1.3.1-beta.1.zip)

SHA-256:

`12453CDAA22EF7EF3578D668052B34A2CD9237DA339BB71068A32B43C714E768`

[Baixar checksum](https://raw.githubusercontent.com/Pirce1991/EspacoC/main/downloads/EspacoC-1.3.1-beta.1.zip.sha256.txt)

## Novidades desta versão

A interface reorganiza a tabela, a prévia e os controles inferiores para se adaptar a janelas/telas mais baixas, mantendo os botões de ação visíveis.

## Como testar

1. Baixe e extraia o ZIP.
2. Abra `EspacoC.exe`. O app solicita permissão de administrador para acessar locais protegidos do Windows.
3. Clique em **Atualizar** e revise locais, unidades, tamanhos e prévia.
4. Antes de limpar, revise os locais marcados e a confirmação. A limpeza é opcional.
5. Temporários do usuário e do Windows começam marcados; Downloads pessoais não são incluídos.
6. Caches gráficos começam desmarcados. Se forem limpos, os shaders serão compilados novamente e a primeira abertura dos jogos pode demorar mais.
7. Limpeza automática e inicialização com o Windows ficam desativadas por padrão.

## Avisos

- Beta para avaliação. Arquivos removidos não vão para a Lixeira.
- O executável não possui assinatura digital; o Windows pode informar que o editor é desconhecido.
- O pacote contém o executável e instruções; o código-fonte não está incluído.
- Relate problemas em [Issues](https://github.com/Pirce1991/EspacoC/issues) e remova dados pessoais das capturas.

O ZIP contém `LEIA-ME.txt` e `MODELO-RELATO.txt`.
