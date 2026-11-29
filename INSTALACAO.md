# Instalação do Lume

O Lume é um aplicativo para computador. Confira os arquivos e sistemas disponíveis em [GitHub Releases](https://github.com/Tulio-bardini/lume-estudos/releases).

## Linux

O pacote `.rpm` inicial é destinado ao **Fedora 44 x86_64**. [Baixe o instalador](https://github.com/Tulio-bardini/lume-estudos/releases/download/v0.1.0/Lume-0.1.0-1.x86_64.rpm) e execute o comando na pasta onde ele foi salvo. Troque o nome pelo do arquivo baixado, caso seja diferente.

```sh
sudo dnf install ./Lume-0.1.0-1.x86_64.rpm
```

Depois da instalação, abra **Lume** no menu de aplicativos. Se quiser extrair texto de imagens, instale os dados de OCR em português e inglês.

```sh
sudo dnf install tesseract tesseract-langpack-por tesseract-langpack-eng
```

Em Debian ou Ubuntu, use o arquivo `.deb` quando ele estiver publicado para a sua distribuição. Instale-o com `sudo apt install ./nome-do-arquivo.deb`. Confira a compatibilidade da versão na página do download.

## Windows

Quando houver um pacote Windows publicado, escolha o instalador `.msi` ou `-setup.exe` correspondente à arquitetura do seu computador. Execute o arquivo, siga as etapas da instalação e abra **Lume** no menu Iniciar. O Lume usa o Microsoft Edge WebView2 Runtime. Caso o sistema solicite o componente, instale-o pelo [site oficial da Microsoft](https://developer.microsoft.com/microsoft-edge/webview2/).

## macOS

Quando houver um pacote macOS publicado, selecione o `.dmg` correspondente ao computador. Use `aarch64` para Apple Silicon ou `x64` para Intel. Abra o `.dmg`, arraste **Lume** para **Aplicativos** e inicie o app por essa pasta. Para distribuição pública, o pacote macOS deve estar assinado e notarizado. [Distribuição macOS no Tauri](https://v2.tauri.app/distribute/macos-application-bundle/)

## Compilar a partir do código-fonte

Se você tem uma cópia do código-fonte, instale Node.js, Rust e as dependências do seu sistema listadas nos [pré-requisitos do Tauri](https://v2.tauri.app/start/prerequisites/). No Windows, isso inclui os Microsoft C++ Build Tools. No macOS, inclui as ferramentas do Xcode. No Linux, inclui o WebKitGTK 4.1 e as bibliotecas de desenvolvimento da distribuição.

Na raiz do código, execute:

```sh
npm ci
npm run tauri -- build
```

Os pacotes ficam em `src-tauri/target/release/bundle/`. Para abrir o app em desenvolvimento, use `npm run tauri dev`.

## Primeira revisão

1. Abra o Lume e importe um PDF ou uma imagem pela **Biblioteca**.
2. Crie um projeto e registre o que estudou em um tópico, ou crie um cartão diretamente pelo menu **Revisões**.
3. Use **Revisões** para ver os cartões agendados. Nessa tela também é possível exportar os cartões salvos em PDF.

## Google Calendar

A conexão com a agenda é opcional. Nesta versão, use um cliente OAuth do tipo **Aplicativo para computador** criado no seu projeto do Google Cloud, com a Calendar API ativa e o escopo `https://www.googleapis.com/auth/calendar.events.owned`. Se o projeto estiver em modo de teste, adicione sua conta como usuária de teste.

Em **Configurações → Google Calendar**, preencha o Client ID e o Client Secret do mesmo cliente, gere o link e conclua o consentimento no navegador. Volte ao Lume e atualize o estado da conexão. O botão **Desconectar** revoga o acesso no Google e, após confirmação, apaga a sessão local.

[Configurar credenciais no Google Cloud](https://developers.google.com/workspace/guides/create-credentials) · [Política de privacidade](https://tulio-bardini.github.io/lume-estudos/privacidade.html) · [Suporte](https://github.com/Tulio-bardini/lume-estudos/issues)
