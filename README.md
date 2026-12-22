<p align="center"><img src="./app/assets/images/OblyviumIcon.png" width="96" alt="Oblyvium"></p>

# Oblyvium Launcher · Fork de desenvolvimento

Esta é a minha cópia de desenvolvimento do launcher do **Oblyvium**, servidor de Minecraft RP medieval. Aqui trabalhei na migração das instalações do modpack para preservar os arquivos de cada jogador durante as atualizações.

[Baixar o launcher oficial](https://oblyvium.com.br/launcher) · [Repositório da organização](https://github.com/OblyviumRP/OblyviumLauncher) · [Comunidade](https://discord.gg/oblyvium)

## Por que uma atualização fazia os mundos desaparecerem?

O identificador de cada instalação incluía a versão do modpack. Quando a versão mudava, o jogo abria uma pasta vazia. Os mundos, os mods e os shaders continuavam na pasta da versão anterior. A verificação de arquivos também podia substituir as preferências locais pelos valores padrão.

| Mudança | Comportamento |
| --- | --- |
| [Migração para uma pasta estável · PR #42](https://github.com/OblyviumRP/OblyviumLauncher/pull/42) | O launcher identifica a instalação mais recente, migra os dados e baixa configurações padrão apenas quando faltam. |
| [Recuperação de uma pasta criada na transição · PR #43](https://github.com/OblyviumRP/OblyviumLauncher/pull/43) | Se o launcher antigo já criou a pasta de destino, a migração preserva uma cópia antes da troca e desfaz a operação em caso de falha. |

O segundo caso apareceu quando jogadores abriram o jogo entre a atualização da distribuição e a do aplicativo. A existência de uma pasta, sozinha, não comprovava que a migração havia terminado.

## Executar a partir do código

O aplicativo usa Electron e Node.js 22. A interface em React e TypeScript tem dependências próprias na pasta [ui](ui). Na raiz do repositório, use uma versão atual da série 22 do Node.js e npm.

```sh
npm ci
npm run ui:ci
npm run ui:build
npm start
```

| Comando | O que conferir |
| --- | --- |
| `npm test` | Testes do launcher com o executor do Node.js |
| `npm run lint` | Análise estática do código |
| `npm run ui:dev` | Interface no servidor de desenvolvimento do Vite |
| `npm run ui:verify` | Build e verificação da interface no Electron |

Para entender a divisão do projeto, comece pelo [processo principal](index.js), pela [interface](ui/src) e pelos [testes](test).

## Empacotamento e documentação

O script `npm run dist` prepara os instaladores da plataforma local. Os alvos `dist:win`, `dist:mac` e `dist:linux` dependem das ferramentas de cada sistema. Para jogar, use a distribuição oficial indicada acima.

Este projeto deriva do [Helios Launcher](https://github.com/dscalzi/HeliosLauncher), de Daniel Scalzi, distribuído sob a [licença MIT](LICENSE.txt). O projeto original mantém uma [wiki](https://github.com/dscalzi/HeliosLauncher/wiki) e o [guia de autenticação Microsoft](https://github.com/dscalzi/HeliosLauncher/blob/master/docs/MicrosoftAuth.md).
