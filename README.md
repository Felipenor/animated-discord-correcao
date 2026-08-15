# AnimatedStatus Maintido

Pacote em PT-BR para verificar, corrigir e reinstalar o plugin AnimatedStatus do BetterDiscord com uma interface simples e scripts de terminal.

## Sobre o projeto

Este projeto nao e uma copia de ninguem. Ele foi atualizado por mim, Felipenor, apenas para ajudar quem quer usar o plugin, mas nao sabe programar ou nao conseguiu atualizar. Estou disponibilizando essa correcao de graca. Se voce quiser me apoiar financeiramente, toda ajuda e bem-vinda em <https://livepix.gg/felipenor>.

## O que este pacote faz

- Verifica o plugin original no upstream.
- Normaliza o arquivo para manter o formato compatível com o BetterDiscord.
- Regrava o plugin na pasta correta.
- Gera um guia em texto com passos de uso e solução de problemas.
- Oferece uma interface gráfica para quem prefere clicar em botões.

## O que ele nao faz

- Nao burla `Invalid AuthToken`.
- Nao corrige problemas da conta do Discord.
- Nao substitui uma mudanca grande de internals do cliente.

Se o Discord atualiza de novo, rode o atualizador outra vez.

## Arquivos principais

- `AnimatedStatus-gui.py` - interface grafica.
- `AnimatedStatus-gui.pyw` - abre a interface no Windows sem console.
- `Abrir-AnimatedStatus.bat` - atalho para abrir a interface no Windows.
- `AnimatedStatus-updater.py` - atualizador em Python.
- `AnimatedStatus-maintainer.js` - alternativa em Node.js.
- `Animated_Status.plugin.js` - plugin mantido.
- `AnimatedStatus-Guia.txt` - guia gerado pelo atualizador.

## Como usar

### Opção 1: interface grafica

1. Instale Python 3.10+.
2. Dê dois cliques em `Abrir-AnimatedStatus.bat` ou `AnimatedStatus-gui.pyw` no Windows, ou rode `python AnimatedStatus-gui.py`.
3. Clique em `Atualizar agora`.
4. Reinicie o Discord.

### Opção 2: terminal

```bash
python AnimatedStatus-updater.py --install
```

### Opção 3: apenas gerar copia manual

```bash
python AnimatedStatus-updater.py --manual
```

## Botões de apoio

Na interface existe uma area de apoio com estes links:

- Pix: <https://livepix.gg/felipenor>
- Criador: <https://linkbio.co/felipenor>

Os botoes abrem uma nova guia no navegador padrao.

## Solucao de problemas

- `Plugin not a valid format`: reinstale o arquivo atualizado e reinicie o BetterDiscord.
- `Invalid AuthToken`: feche e abra o Discord antes de tentar de novo.
- O plugin nao aparece: confirme que o arquivo termina em `.plugin.js` e esta dentro da pasta de plugins do BetterDiscord.
- O updater nao abre janela: use `AnimatedStatus-gui.pyw` ou `AnimatedStatus-gui.py`.

## Aviso

Este projeto depende de APIs internas do Discord e pode exigir nova manutencao depois de atualizacoes do cliente.
