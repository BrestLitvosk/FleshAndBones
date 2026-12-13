<p align="center">
  <img src="logo.png" alt="Flesh &amp; Bone" width="600">
</p>

# Flesh & Bone — plugin para Paper 1.21.11

Plugin de survival/PvP. Quem mata outro jogador pode coletar **carne humana** e **ossos**. Dá para assar a carne, e também fazer **caldo de ossos** e **sopa** num caldeirão.

Precisa de **Paper 1.21.11** (não funciona em Spigot) e **Java 21**.

---

## 1. Como funciona (visão geral)

1. Um jogador mata outro jogador em PvP.
2. A vítima solta **1 Carne Crua** e **1 Osso Humano** (o número de ossos é configurável).
3. A carne pode ser comida crua (ruim), assada na fornalha, defumador ou fogueira (bom), ou usada na sopa.
4. O osso vai num caldeirão com água e fogo embaixo e vira **Caldo de Ossos**.
5. Carne jogada no caldo vira **Sopa de Carne**. Se a carne for humana, vira **Sopa de Carne Humana**.

---

## 2. Itens do plugin

| Item | Como obter | Fome restaurada | Extra |
|---|---|---|---|
| Carne Crua de (Jogador) | Matando alguém em PvP | 2 pernis | 75% de chance de Náusea |
| Carne Assada de (Jogador) | Assando a carne crua | 4 pernis | Nenhum efeito ruim |
| Osso Humano | Matando alguém em PvP | (não é comida) | Serve para fazer o caldo |
| Caldo de Ossos | Osso no caldeirão | 2 pernis | Regeneração por 5 segundos |
| Sopa de Carne | Carne comum no caldo | 5 pernis | Regeneração por 8 segundos |
| Sopa de Carne Humana | Carne humana no caldo | 5 pernis | Regeneração por 8 segundos |

Detalhes:

- A carne crua tem o nome da vítima. A carne assada guarda o nome também.
- Carnes de vítimas diferentes **não empilham** entre si.
- Carne podre de zumbi **não** serve para nada do plugin.

---

## 3. Como cozinhar

### Assar a carne
Coloque a Carne Crua de (Jogador) numa **fornalha, defumador ou fogueira**. Sai a Carne Assada de (Jogador).

O plugin usa o bife cru como base. Por isso, bife comum de vaca continua virando bife comum normalmente.

Se o slot de saída da fornalha tiver outro item que não seja da mesma vítima, a fornalha não assa (para não misturar). É só esvaziar o slot de saída.

### Caldeirão (caldo e sopa)

1. Encha um caldeirão com água.
2. Coloque uma **fonte de calor logo embaixo**: fogueira acesa, fogueira de almas acesa, fogo, lava ou bloco de magma.
3. **Clique com o Osso Humano** no caldeirão. A água vira Caldo de Ossos. (O caldeirão inteiro vira caldo, com um osso só.)
4. **Clique com uma carne** no caldeirão de caldo. Vira sopa. Valem bife, porco, carneiro, frango e coelho, crus ou cozidos. Peixe não vale.
5. **Clique com uma tigela** para pegar uma porção. Cada porção gasta 1 nível de água (um caldeirão cheio dá 3 porções).

Regras importantes:

- O fogo só é exigido na hora de **fazer** o caldo e a sopa. Para servir não precisa.
- Se alguém mexer na água com **balde ou garrafa**, ou **quebrar** o caldeirão, o conteúdo se perde.
- O que está dentro do caldeirão fica salvo no chunk, então sobrevive a reinício do servidor.
- Uma vez virou sopa, não dá para trocar por outra.

---

## 4. Regras anti-farm (o que impede abuso)

A carne e o osso só caem se **todas** as regras passarem:

1. **Tem que ser PvP direto.** O último dano da vítima precisa ter vindo de um jogador: ataque corpo a corpo ou projétil (flecha, tridente...). Morte por queda, lava, fogo, monstro ou `/kill` não gera nada, mesmo que a vítima tenha apanhado de alguém um instante antes.
2. **IP diferente.** Assassino e vítima não podem ter o mesmo IP (evita conta secundária). Dá para desligar no config.
3. **Tempo mínimo vivo.** A vítima precisa ter ficado viva pelo menos 10 minutos desde o último respawn (evita spawn kill).
4. **Cooldown por par.** O mesmo assassino só coleta da mesma vítima a cada 30 minutos.

Quando algo bloqueia, o assassino recebe uma mensagem cinza no chat explicando (nos casos de tempo mínimo e cooldown).

Observação: os cooldowns ficam na memória, então **zeram quando o servidor reinicia**. O tempo mínimo vivo conta a partir do último respawn **ou da última entrada no servidor**, então sair e entrar de novo não pula a espera (e, após um reinício, quem acabou de entrar também espera).

---

## 5. Instalação

### Se você já tem o .jar
1. Coloque o `.jar` na pasta `plugins/` do servidor.
2. Reinicie o servidor. O `config.yml` é criado em `plugins/FleshAndBone/`.

### Se só tem o projeto (código-fonte)
1. Instale o **Java 21**.
2. Extraia o projeto e, na pasta `FleshAndBone/`, rode `gradle build`.
3. O `.jar` sai em `build/libs/`. Siga os passos acima.

---

## 6. Configuração (`plugins/FleshAndBone/config.yml`)

| Opção | Padrão | O que faz |
|---|---|---|
| `cooldown-minutos` | 30 | Tempo até o mesmo assassino coletar da mesma vítima de novo |
| `tempo-minimo-vivo-minutos` | 10 | Quanto a vítima precisa ter ficado viva desde o respawn |
| `bloquear-mesmo-ip` | true | Bloqueia drop se os dois têm o mesmo IP. **Desligue** se tiver gente na mesma casa/rede |
| `chance-nausea` | 0.75 | Chance (0.0 a 1.0) de Náusea ao comer carne crua |
| `drop-ossos` | true | Liga/desliga o drop de ossos |
| `ossos-por-abate` | 1 | Ossos por abate (1 a 16) |
| `exigir-fogo-no-caldeirao` | true | Exige calor embaixo do caldeirão para fazer caldo/sopa |
| `usar-texturas` | false | Liga os modelos do resource pack (ver seção 8) |
| `resource-pack-url` | vazio | Link direto do pack, para o plugin enviar sozinho |
| `resource-pack-sha1` | vazio | Código de verificação do pack (40 caracteres) |
| `avisos-ao-jogador` | true | Avisa o próprio jogador quando coleta carne, quando a carne assa e quando come carne humana |
| `modo-debug` | false | Avisa console e admins online quando drop, cozimento e consumo funcionam (útil para testar) |

Depois de editar o arquivo, não precisa reiniciar: use `/fleshandbone reload` (atalho: `/fab reload`).

---

## 7. Comandos e permissões

| Comando | O que faz | Permissão |
|---|---|---|
| `/fleshandbone reload` (atalho: `/fab reload`) | Recarrega o `config.yml` | `fleshandbone.admin` (padrão: só op) |

---

## 8. Texturas (resource pack, opcional)

### O que é isso
Sem o pack, os itens funcionam normalmente com a aparência do Minecraft (bife, osso, ensopados). O arquivo `FleshAndBonePack.zip` é um **resource pack**: um pacote de texturas que o jogador baixa e que dá uma imagem própria para cada item do plugin (carne crua, carne assada, osso, caldo, sopa e sopa humana). Veja a prévia em `previa_texturas.png`.

**É totalmente opcional.** Se você não quiser lidar com isso, deixe `usar-texturas: false` (o padrão) e pule esta seção.

### Como o servidor entrega o pack
O servidor precisa **entregar o arquivo para cada jogador**. O plugin faz isso sozinho ao jogador entrar, mas precisa saber duas coisas: **onde o arquivo está** (o link) e **um código de verificação** (o SHA-1).

### Passo a passo

**Passo 1 — Colocar o zip na internet (link direto)**
Suba o `FleshAndBonePack.zip` num lugar que **baixe o arquivo direto ao clicar no link**. Link comum do Google Drive **não serve**, porque abre uma página em vez de baixar o arquivo.

> **Não sabe como conseguir esse link?** O quadro abaixo é só uma explicação extra, para quem nunca fez isso. Se você já hospeda arquivos e sabe gerar link direto, pode pular para o Passo 2.
>
> **Opção A — Dropbox (mais fácil)**
> 1. Suba o `FleshAndBonePack.zip` no Dropbox.
> 2. Clique em Compartilhar e copie o link. Ele fica parecido com `https://www.dropbox.com/s/abc123/FleshAndBonePack.zip?dl=0`.
> 3. Troque o `dl=0` do final por `dl=1`. Esse é o link direto.
>
> **Opção B — GitHub (mais estável)**
> 1. Crie um repositório **público** no GitHub.
> 2. Vá em *Releases*, crie uma release nova e anexe o `FleshAndBonePack.zip`.
> 3. Depois de publicar, clique com o botão direito no nome do arquivo na release e copie o endereço do link.
>
> **Como conferir se o link está certo:** cole o link no navegador. Se o **download do zip começar na hora**, está certo. Se abrir uma página com botão de baixar, ainda não é o link direto.
>
> Também serve qualquer site ou host seu, desde que o link termine no arquivo `.zip` e baixe direto.

**Passo 2 — Pegar o SHA-1**
O SHA-1 é uma "impressão digital" do arquivo: um código de 40 caracteres. O Minecraft usa para conferir que baixou o arquivo certo e para não baixar de novo quem já tem.

- Se você subir **exatamente o zip que veio neste projeto**, use este código e não precisa calcular nada:
  `ec71502b308e38397e9659fd73d312df43969759`
- Se **alterar qualquer coisa** no zip (mudar uma textura, por exemplo), o código muda e você precisa calcular de novo:
  - **Windows:** no terminal, `certutil -hashfile FleshAndBonePack.zip SHA1`
  - **Mac:** no terminal, `shasum FleshAndBonePack.zip`
  - **Linux:** no terminal, `sha1sum FleshAndBonePack.zip`

**Passo 3 — Preencher o config.yml**

```yaml
usar-texturas: true
resource-pack-url: "https://github.com/BrestLitvosk/FleshAndBones/raw/main/FleshAndBonePack.zip"
resource-pack-sha1: "ec71502b308e38397e9659fd73d312df43969759"
```

**Passo 4 — Recarregar**
Use `/fleshandbone reload` (atalho: `/fab reload`). Quem entrar depois passa a receber o pack. Quem já estava online precisa **sair e entrar de novo**.

### Por que existe o aviso da "textura roxa e preta"
Com `usar-texturas: true`, os itens passam a pedir o modelo do pack. Se o jogador **não tiver o pack** (recusou o download ou o link está errado), o jogo não sabe desenhar o item e mostra aquele quadriculado **roxo e preto**. Por isso:

- só ligue `usar-texturas` se o pack realmente está chegando nos jogadores;
- se aparecer roxo e preto para alguém, confira se o link baixa direto e se o SHA-1 está correto.

### Alternativa: entregar pelo server.properties
Em vez de preencher a URL e o SHA-1 no plugin, você pode configurar o pack no `server.properties` do servidor (`resource-pack` e `resource-pack-sha1`). Nesse caso, deixe `resource-pack-url` e `resource-pack-sha1` vazios no config do plugin, mas **mantenha `usar-texturas: true`**, para os itens usarem os modelos.

---

## 9. Problemas comuns

**A carne/osso não caiu.**
Confira as regras da seção 4: foi PvP de verdade? Têm o mesmo IP? A vítima tinha acabado de renascer? Está no cooldown de 30 minutos?

**A fornalha não assa a carne.**
Veja se o slot de saída está vazio ou só com carne assada da mesma vítima.

**O caldeirão não aceita o osso/carne.**
Precisa ter água, fogo embaixo (se a opção estiver ligada) e o item certo. Osso comum de esqueleto não vale, só o Osso Humano. Carne só funciona se já houver caldo. A mensagem na barra de ação diz o que falta.

**Itens com textura roxa e preta.**
`usar-texturas` está ligado, mas o jogador não recebeu o pack. Desligue a opção ou distribua o pack.

**O servidor reiniciou e perdi os cooldowns.**
É esperado, eles ficam só na memória.

---

## 10. Observações técnicas

- Usa a API de componentes de item do Paper (`DataComponentTypes`), então os itens têm animação de comer, saciedade e efeitos nativos.
- Os itens são identificados por dados internos (PDC), não só pelo nome. Renomear na bigorna não gera item falso.
- O osso é um osso vanilla com marca: ainda vira farinha de osso e serve para domar lobos.
