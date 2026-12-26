<p align="center">
  <a href="https://augustogith.github.io/devpulse-app/"><img src="media/readme-banner.png" width="820" alt="DevPulse — Seu PC em um clique." /></a>
</p>

# DevPulse

DevPulse é um aplicativo de desktop para Windows que acompanha o uso de recursos durante o desenvolvimento, com atenção especial à memória do WSL 2. Quando a RAM do WSL começa a acabar, o VS Code pode perder a conexão com o ambiente Linux. O DevPulse avisa quando os limites configurados são atingidos e ajuda a identificar o que está consumindo memória.

[Conheça a página de apresentação e baixe o DevPulse para Windows](https://augustogith.github.io/devpulse-app/).

<p align="center">
  <a href="https://github.com/AugustoGitH/devpulse-app#start-of-content"><img src="media/star-devpulse.svg" width="820" alt="Augusto Westphal convida você a dar uma estrela ao DevPulse no GitHub." /></a>
</p>

<img src="screenshots/painel.png" alt="Painel do DevPulse com 68% de RAM em uso e 2,5 GB de cache" width="279">

## O que você pode fazer

- **Acompanhar o uso de recursos.** Escolha quais indicadores aparecem no painel e no modo compacto, como RAM, CPU, GPU e espaço no disco.
- **Configurar avisos.** Defina limites de uso e escolha quando receber alertas por som ou em uma janela.
- **Liberar RAM e espaço.** Revise os processos em execução e escolha quais caches ou arquivos de build podem ser removidos.
- **Acompanhar tarefas.** Veja testes, builds e scripts em andamento e receba um aviso quando terminarem.
- **Abrir projetos do WSL no VS Code.** Acesse os projetos pela lista do painel.

Em computadores sem WSL, o painel exibe as métricas do Windows e oferece as ferramentas disponíveis para esse ambiente.

## Em ação

| Limpeza de cache | Monitor de tarefas | Pressão de memória |
| --- | --- | --- |
| <img src="screenshots/limpeza-de-cache.png" alt="Caches do Cargo, npm e pip disponíveis para limpeza" width="300"> | <img src="screenshots/tarefas.png" alt="Teste end-to-end em execução, com progresso e uso de memória" width="300"> | <img src="screenshots/painel-em-risco.png" alt="Painel com 92% de RAM em uso e a ação Apagar fogo" width="206"> |

O modo compacto mantém os indicadores à vista com menos espaço na tela.

<img src="screenshots/mini.png" alt="Modo compacto exibindo 68% de RAM em uso" width="162">

## Sobre o projeto

O DevPulse usa Tauri, Rust, React e TypeScript. A interface é inspirada no Windows 95.

As imagens foram capturadas na prévia da versão 0.5.0 com dados de demonstração.

## Licença

O DevPulse é software proprietário. A versão beta oficial pode ser utilizada gratuitamente, conforme a [licença de uso](LICENSE) e os [Termos de Uso](https://augustogith.github.io/devpulse-app/termos-de-uso/). Os componentes de terceiros permanecem sujeitos às suas próprias licenças.
