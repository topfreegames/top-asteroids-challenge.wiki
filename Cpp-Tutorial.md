## Tutorial para Cpp

Este tutorial tem objetivo de guiar usuários novos no processo de instalação e teste do StupidBot (bot de teste) em cpp no Windows.

### Etapa 1 -> IDE

Se você não tiver uma IDE preferida, recomendamos a utilização do Code::Blocks (com mingw) embutido: http://sourceforge.net/projects/codeblocks/files/Binaries/13.12/Windows/codeblocks-13.12mingw-setup.exe

Depois de instalado, selecione o GNU Compiler como compilador.

## Etapa 2 -> Projeto

Crie um projeto vazio de C++ na pasta Bots/cpp/StupidBot.

Adicione todos fontes encontrados em "Bots/cpp/StupidBot/StupidBot" no projeto, substituindo o "main.cpp" . Recomendamos adicionar os arquivos como "link".

### Etapa 3 -> Teste

Dê "Build All" e rode o projeto. Se tudo der certo um console deve abrir e informar que o Bot foi carregado.

### Etapa 4 -> Instalação do Bot

Depois de fazer a build do bot, rode o jogo e clique para instalar um novo bot.

Configure o parâmetro "command" com o caminho até o executável gerado pela build. Se você criou o projeto dentro de "Bots/StupidBot", pode utilizar o caminho relativo (exemplo: "Bots/StupidBog/bin/StupidBot.exe") .

O parametro "arguments" deve ficar vazio.

Finalmente, adicione o bot a partida, dê play e veja-o funcionar.


