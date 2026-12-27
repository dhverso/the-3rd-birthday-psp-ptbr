![The 3rd Birthday — Tradução PT-BR](imagens/banner.png)

# 🧬 The 3rd Birthday (PSP) — Tradução PT-BR

![Idioma](https://img.shields.io/badge/idioma-Portugu%C3%AAs%20(BR)-009c3b)
![Plataforma](https://img.shields.io/badge/plataforma-PSP-ce181e)
![Versão do jogo](https://img.shields.io/badge/vers%C3%A3o%20do%20jogo-Europa%20%7C%20USA-555)
![Release](https://img.shields.io/github/v/release/dhverso/the-3rd-birthday-psp-ptbr?include_prereleases&label=patch)
![Uso](https://img.shields.io/badge/uso-n%C3%A3o--comercial-c0392b)

Tradução de fã do **The 3rd Birthday** (PSP, versões europeia e americana).
**Tradução completa para o português do Brasil**, com história, diálogos, rádio, menus, armas, habilidades, arquivos,
tutoriais e imagens com texto em português.

*Feita por fãs, para fãs. Gratuita, sem fins lucrativos e sem nenhuma ligação com a Square Enix (veja o aviso legal no
fim desta página).*

> ✅ O jogo inteiro está traduzido. Se achar algum problema, abra uma [issue](../../issues).

## 🖼️ Imagens

| | |
|---|---|
| ![Tela inicial](imagens/fotos/01.jpg) | ![Conversa na sede](imagens/fotos/02.jpg) |
| Tela inicial | Conversa na sede |
| ![Missão](imagens/fotos/03.jpg) | ![Menu](imagens/fotos/04.jpg) |
| Missão | Menu |
| ![Título de episódio](imagens/fotos/07.jpg) | ![Hiperenergia](imagens/fotos/06.jpg) |
| Título de episódio | Hiperenergia |

## 📥 Download

**[⬇️ Baixar a tradução](../../releases/latest)** (página da versão mais recente). Dentro do zip vêm dois patches (`.xdelta`),
um para a versão europeia e outro para a americana, e um guia `LEIA-ME.txt`. Como aplicar: veja **💾 Instalação** abaixo.

## 🎮 O que foi traduzido

- **História:** legendas das cenas, conversas na sede e falas do rádio durante as missões.
- **Menus, tutoriais, objetivos e avisos.**
- **Armas, peças, trajes, habilidades de Hiperenergia e códigos**, com as descrições.
- **Arquivos da CTI:** relatórios, e-mails, fichas de personagens e de Retorcidos.
- **Imagens com texto:** menu do título, aviso de gravação e as palavras da tela de combate.
- **Vídeos:** os títulos dos episódios, dentro dos próprios vídeos.
- **Acentos:** as três fontes do jogo ganharam as letras acentuadas do português.

### Alguns exemplos

- **Combate:** *Overdive Kill → Abate Overdive · Liberation → Liberação · Crossfire → Fogo cruzado*
- **Inimigos:** *Twisted → Retorcido · Reaper → Ceifador · Slacker → Molenga · Roller → Rolador*
- **O texto segue a versão em inglês**, e o japonês serviu de apoio para o sentido das falas.

## 🚫 O que não foi traduzido (de propósito)

| O quê | Por quê |
|---|---|
| Nomes próprios (Aya, Hyde, Maeda…) e "Overdive" | São nomes. |
| Códigos e nomes próprios das armas (AC-89, Blaze Edge, Berserker…) | São modelos e nomes. O tipo e a descrição de cada arma estão em português. |
| Vozes | Continuam em inglês, com as legendas em português. |
| Logotipo, direitos autorais e créditos | Arte e marcas registradas. |
| Títulos das músicas | São os nomes das faixas. |
| "GAME OVER" e "HOLD" | Expressão conhecida; a outra não cabe em português no lugar dela. |
| Datas, lugares e nomes de pessoas gravados nos vídeos | Também estão em inglês na versão japonesa. O cargo de cada personagem aparece em português na legenda. |
| Ícones de gravação do PSP | Arte do jogo. |

## 💿 O que você precisa

- A sua **própria cópia** do jogo, versão **europeia** (ULES-01513) ou **americana** (ULUS-10567) de PSP, em formato `.iso`. **Este projeto não distribui o jogo.**
- O emulador **[PPSSPP](https://www.ppsspp.org)**. A tradução foi feita e testada nele e **não foi testada num PSP de
  verdade**.
- **No PC, sem emulador (opcional):** a versão **americana** traduzida também abre no
  [the-3rd-birthday-recomp](https://github.com/BasedYuki/the-3rd-birthday-recomp), um port de fã para Windows, testado aqui
  no começo do jogo, na versão 0.9.32. Ele ainda está em desenvolvimento e pode ter defeitos próprios.

Confira qual é a sua ISO (sem modificação) e use o patch dela. A japonesa não serve.

| | Europeia | Americana |
|---|---|---|
| Patch | termina em `_Europa.xdelta` | termina em `_USA.xdelta` |
| CRC32 | `80BA851C` | `0C98CD59` |
| MD5 | `d7c2309da1fb349b8dfce11f1b6c90a7` | `47a7cb8e9e73d8aabef8139db7ee522b` |
| SHA-1 | `6112aa5d52c018c894a0d29be70018e2af1d63eb` | `36918618e23ca87c2fa5a4d921f0517735355f26` |
| Tamanho | 1.467.547.648 bytes | 1.467.547.648 bytes |

## 💾 Instalação

Aplique na sua ISO o `.xdelta` da versão dela. O resultado é uma ISO nova, um pouco maior; guarde a original.

- **🖥️ No PC:** use o [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher): em *Original file* escolha a sua
  ISO, em *XDelta patch* escolha o `.xdelta` da sua versão e clique em *Apply patch*. Ele grava por cima do arquivo escolhido, então
  **trabalhe numa cópia** da ISO.
- **⌨️ Pela linha de comando:** `xdelta3 -d -s "original.iso" ARQUIVO.xdelta "The 3rd Birthday PT-BR.iso"` (troque `ARQUIVO.xdelta` pelo nome do
  arquivo que veio no zip)
- **🎮 Onde jogar:** abra a ISO nova no PPSSPP. No PPSSPP do celular, aplique o patch no computador e copie a ISO nova para o
  celular (a tradução não foi testada no celular).
- **🖥️ No port para Windows:** aplique o patch `_USA.xdelta` na ISO americana, escolha a ISO nova no programa do port, clique em
  *Prepare game* e depois em *Play*. Os menus do próprio port ficam em inglês.
- **Para atualizar** a partir de uma versão anterior, aplique o patch novo na **ISO original**, não na já traduzida.

## 🔒 Segurança

- Baixe a tradução **só pela página de [Releases](../../releases) deste repositório**.
- Faça backup do seu save antes de jogar.
- O programa do jogo (`EBOOT.BIN`) fica igual ao original. Só mudam os arquivos de dados com os textos, as fontes, as
  imagens e os vídeos dos títulos.
- **RetroAchievements:** o código que identifica o jogo continua igual ao do original
  (europeia: `9224560b2495bc128136d5493349dc5c`; americana: `445a3fbafe8b1fd470dcaacaa7cdebff`).

## ❓ Não funcionou?

| Sintoma | Causa provável |
|---|---|
| O programa diz que o arquivo não confere | O patch é o da outra versão, ou a ISO foi modificada ou já está traduzida. Confira o CRC32 ou o MD5 acima. Se deu erro, apague o arquivo incompleto que sobrou. |
| O seu jogo está em `.cso` ou `.chd` | O patch não aplica direto nesses formatos. Converta para `.iso`, confira o CRC32 e só então aplique. |
| Textos em inglês ou letras trocadas | Você carregou um *save state* do emulador. Feche o jogo, abra de novo e continue pelo save feito no próprio jogo. |
| Travamento ou tela preta | Abra uma issue dizendo onde aconteceu e em qual aparelho ou emulador. |

## 🐞 Achou um erro?

Abra uma [issue](../../issues/new/choose) usando o formulário "Erro na tradução". Informe a versão do patch, o lugar do
jogo e, se puder, mande um print. Toda correção de português também é bem-vinda.

## 🙏 Créditos

- **Tradução, revisão e ferramentas:** [DHverso](https://github.com/dhverso).
- **Acompanhe o DHverso:** [site](https://dhverso.com.br), [YouTube](https://www.youtube.com/@dhversobr) e [X](https://x.com/dhverso).
- **Fonte livre** usada no banner e no menu do título: Cutive; nos títulos dos episódios: EB Garamond (licença OFL).

**Como foi feita:** a tradução usou ferramentas de IA, com revisão, seguindo o texto em inglês com o japonês de apoio,
com o contexto da história e o jeito de falar de cada personagem. Se achar uma frase estranha, abra uma
[issue](../../issues), porque toda sugestão ajuda.

## ⚖️ Aviso legal e uso

- Esta é uma **tradução feita por fãs, para fãs**, **gratuita** e **sem fins lucrativos**.
- **Não temos nenhuma ligação** com a Square Enix, a Sony ou qualquer outra empresa envolvida no jogo. O projeto não é
  oficial, nem aprovado ou apoiado por elas.
- *The 3rd Birthday* e todos os nomes, marcas e personagens pertencem aos seus donos (© SQUARE ENIX).
- O pacote contém **só o patch (`.xdelta`)** com as diferenças da tradução e **não funciona sem uma cópia do jogo
  original**. O jogo não é distribuído aqui: não peça nem compartilhe ISOs neste repositório.
- Pode usar e compartilhar o patch à vontade, **de graça**. Ele **não pode ser vendido** nem monetizado. Se alguém cobrou
  por ele, você foi enganado. Veja [LICENSE.txt](LICENSE.txt).
- Se você é detentor de algum direito e quer que algo seja retirado, abra uma issue ou entre em contato pelo GitHub.

Apoie a franquia comprando os jogos oficiais.
