<p align="center">
  <img src="logo.png" alt="Flesh &amp; Bone" width="600">
</p>

<p align="center"><b>English</b> | <a href="README.pt-BR.md">Português (Brasil)</a></p>

# Flesh & Bone — a PvP survival plugin for Paper 1.21.11

> **This is a Minecraft server plugin (Paper), not a mod.** It is installed on the server only. Players do not need to install anything (the texture resource pack is optional).

Players killed in PvP drop **human flesh** and **bones**. The flesh can be cooked, and the bones and meat can be turned into **bone broth** and **stew** in a cauldron.

Requires **Paper 1.21.11** (does not work on Spigot) and **Java 21**.

> **Language note:** in-game item names, messages and config option names are currently in **Portuguese**. This README gives the English meaning next to each one.

---

## 1. How it works

1. A player kills another player in PvP.
2. The victim drops **1 Raw Flesh** and **1 Human Bone** (the number of bones is configurable).
3. The flesh can be eaten raw (bad), cooked in a furnace, smoker or campfire (good), or used in stew.
4. The bone goes into a cauldron with water and a heat source below it and becomes **Bone Broth**.
5. Meat dropped into the broth becomes **Meat Stew**. If the meat is human, it becomes **Human Meat Stew**.

---

## 2. Items

| Item (in-game name) | How to get it | Hunger restored | Extra |
|---|---|---|---|
| Raw Flesh — *Carne Crua de (Player)* | Kill someone in PvP | 2 drumsticks | 75% chance of Nausea |
| Cooked Flesh — *Carne Assada de (Player)* | Cook the raw flesh | 4 drumsticks | No bad effects |
| Human Bone — *Osso Humano* | Kill someone in PvP | (not food) | Used to make the broth |
| Bone Broth — *Caldo de Ossos* | Bone in a cauldron | 2 drumsticks | Regeneration for 5 seconds |
| Meat Stew — *Sopa de Carne* | Regular meat in the broth | 5 drumsticks | Regeneration for 8 seconds |
| Human Meat Stew — *Sopa de Carne Humana* | Human flesh in the broth | 5 drumsticks | Regeneration for 8 seconds |

Details:

- The raw flesh carries the victim's name. The cooked flesh keeps the name too.
- Flesh from different victims does **not** stack together.
- Zombie rotten flesh is **not** used by the plugin.

---

## 3. Cooking

### Cooking the flesh
Put the Raw Flesh in a **furnace, smoker or campfire**. You get Cooked Flesh of the same victim.

The plugin uses raw beef as its base item, so regular beef keeps cooking into regular steak as usual.

If the furnace output slot holds an item that is not from the same victim, the furnace will not cook (to avoid mixing items). Just empty the output slot.

### Cauldron (broth and stew)

1. Fill a cauldron with water.
2. Place a **heat source directly below**: a lit campfire, a lit soul campfire, fire, lava or a magma block.
3. **Right-click the cauldron with a Human Bone.** The water becomes Bone Broth. (The whole cauldron becomes broth with a single bone.)
4. **Right-click the broth with meat.** It becomes stew. Beef, pork, mutton, chicken and rabbit work, raw or cooked. Fish does not.
5. **Right-click with a bowl** to take one serving. Each serving uses 1 water level (a full cauldron gives 3 servings).

Important rules:

- Heat is only required when **making** the broth and the stew. Serving does not need it.
- If someone uses a **bucket or bottle** on the water, or **breaks** the cauldron, the contents are lost.
- The cauldron contents are saved in the chunk, so they survive server restarts.
- Once it has become stew, it cannot be changed into another stew.

---

## 4. Anti-farm rules

Flesh and bones only drop if **all** of these rules pass:

1. **Direct PvP only.** The victim's last damage must come from a player: a melee attack or a projectile (arrow, trident...). Deaths from falling, lava, fire, mobs or `/kill` give nothing, even if the victim was hit by someone just before.
2. **Different IP.** Killer and victim cannot share the same IP (prevents alt-account farming). Can be turned off in the config.
3. **Minimum time alive.** The victim must have been alive for at least 10 minutes since their last respawn (prevents spawn killing).
4. **Per-pair cooldown.** The same killer can only collect from the same victim once every 30 minutes.

When something blocks the drop, the killer gets a gray chat message explaining why (for the minimum-time and cooldown cases).

Note: cooldowns are kept in memory, so they **reset when the server restarts**. The minimum time alive counts from the last respawn **or the last time the player joined the server**, so logging out and back in does not skip the wait (and after a restart, anyone who just joined also waits).

---

## 5. Installation

### If you already have the .jar
1. Put the `.jar` in your server's `plugins/` folder.
2. Restart the server. The `config.yml` is created in `plugins/FleshAndBone/`.

### If you only have the source code
1. Install **Java 21** and **Gradle** (8.5 or newer).
2. Extract the project and, inside the `FleshAndBone/` folder, run `gradle build`.
3. The `.jar` is created in `build/libs/`. Then follow the steps above.

---

## 6. Configuration (`plugins/FleshAndBone/config.yml`)

| Option | Default | What it does |
|---|---|---|
| `cooldown-minutos` | 30 | Time until the same killer can collect from the same victim again |
| `tempo-minimo-vivo-minutos` | 10 | How long the victim must have been alive since respawning |
| `bloquear-mesmo-ip` | true | Blocks the drop if both players share an IP. **Turn off** if you have players on the same home/network |
| `chance-nausea` | 0.75 | Chance (0.0 to 1.0) of Nausea when eating raw flesh |
| `drop-ossos` | true | Turns the bone drop on/off |
| `ossos-por-abate` | 1 | Bones per kill (1 to 16) |
| `exigir-fogo-no-caldeirao` | true | Requires heat under the cauldron to make broth/stew |
| `usar-texturas` | false | Enables the resource pack models (see section 8) |
| `resource-pack-url` | empty | Direct link to the pack, so the plugin sends it automatically |
| `resource-pack-sha1` | empty | Pack verification code (40 characters) |
| `avisos-ao-jogador` | true | Tells the player when they collect flesh, when flesh finishes cooking and when they eat human flesh |
| `modo-debug` | false | Notifies the console and online admins when drops, cooking and eating work (useful for testing) |

After editing the file you do not need to restart: use `/fleshandbone reload` (shortcut: `/fab reload`).

---

## 7. Commands and permissions

| Command | What it does | Permission |
|---|---|---|
| `/fleshandbone reload` (shortcut: `/fab reload`) | Reloads `config.yml` | `fleshandbone.admin` (default: ops only) |

---

## 8. Textures (resource pack, optional)

### What is this
Without the pack, the items work normally with the regular Minecraft look (beef, bone, stews). The `FleshAndBonePack.zip` file is a **resource pack**: a texture package that players download and that gives each plugin item its own image (raw flesh, cooked flesh, bone, broth, stew and human stew). See the preview in `previa_texturas.png`.

**It is completely optional.** If you do not want to deal with it, leave `usar-texturas: false` (the default) and skip this section.

### How the server delivers the pack
The server has to **send the file to each player**. The plugin does this automatically when a player joins, but it needs two things: **where the file is** (the link) and **a verification code** (the SHA-1).

### Step by step

**Step 1 — Put the zip online (direct link)**
Upload `FleshAndBonePack.zip` somewhere that **downloads the file directly when the link is clicked**. A regular Google Drive link **does not work**, because it opens a page instead of downloading the file.

> **Not sure how to get that link?** The box below is an extra explanation for anyone who has never done this. If you already host files and know how to make a direct link, skip to Step 2.
>
> **Option A — Dropbox (easiest)**
> 1. Upload `FleshAndBonePack.zip` to Dropbox.
> 2. Click Share and copy the link. It looks like `https://www.dropbox.com/s/abc123/FleshAndBonePack.zip?dl=0`.
> 3. Change the `dl=0` at the end to `dl=1`. That is the direct link.
>
> **Option B — GitHub (more stable)**
> 1. Create a **public** GitHub repository.
> 2. Go to *Releases*, create a new release and attach `FleshAndBonePack.zip`.
> 3. After publishing, right-click the file name in the release and copy the link address.
>
> **How to check the link:** paste it in your browser. If the zip **starts downloading right away**, it is correct. If it opens a page with a download button, it is not the direct link yet.
>
> Any site or host of your own also works, as long as the link ends in the `.zip` file and downloads directly.

**Step 2 — Get the SHA-1**
The SHA-1 is a "fingerprint" of the file: a 40-character code. Minecraft uses it to check that it downloaded the right file and to avoid downloading it again for players who already have it.

- If you upload **exactly the zip that came with this project**, use this code and you do not need to calculate anything:
  `ec71502b308e38397e9659fd73d312df43969759`
- If you **change anything** in the zip (changing a texture, for example), the code changes and you need to calculate it again:
  - **Windows:** in the terminal, `certutil -hashfile FleshAndBonePack.zip SHA1`
  - **Mac:** in the terminal, `shasum FleshAndBonePack.zip`
  - **Linux:** in the terminal, `sha1sum FleshAndBonePack.zip`

**Step 3 — Fill in config.yml**

```yaml
usar-texturas: true
resource-pack-url: "https://github.com/BrestLitvosk/FleshAndBones/raw/main/FleshAndBonePack.zip"
resource-pack-sha1: "ec71502b308e38397e9659fd73d312df43969759"
```

**Step 4 — Reload**
Use `/fleshandbone reload` (shortcut: `/fab reload`). Players who join afterwards receive the pack. Players who were already online need to **leave and rejoin**.

### Why the "purple and black texture" warning exists
With `usar-texturas: true`, the items ask for the pack's model. If the player **does not have the pack** (declined the download or the link is wrong), the game does not know how to draw the item and shows the **purple and black checkerboard**. So:

- only turn on `usar-texturas` if the pack is really reaching your players;
- if someone sees purple and black, check that the link downloads directly and that the SHA-1 is correct.

### Alternative: deliver it through server.properties
Instead of filling in the URL and SHA-1 in the plugin, you can set the pack in the server's `server.properties` (`resource-pack` and `resource-pack-sha1`). In that case, leave `resource-pack-url` and `resource-pack-sha1` empty in the plugin config, but **keep `usar-texturas: true`**, so the items use the models.

---

## 9. Troubleshooting

**The flesh/bone did not drop.**
Check the rules in section 4: was it a real direct PvP kill? Do both players share an IP? Had the victim just respawned? Is the pair on the 30-minute cooldown?

**The furnace does not cook the flesh.**
Check that the output slot is empty or only holds cooked flesh from the same victim.

**The cauldron does not accept the bone/meat.**
It needs water, heat below (if the option is on) and the right item. A regular skeleton bone does not work, only the Human Bone. Meat only works if there is already broth. The action bar message tells you what is missing.

**Items with a purple and black texture.**
`usar-texturas` is on, but the player did not receive the pack. Turn the option off or distribute the pack.

**The server restarted and I lost the cooldowns.**
That is expected, they are only kept in memory.

---

## 10. Technical notes

- Uses Paper's item component API (`DataComponentTypes`), so items have native eating animation, saturation and effects.
- Items are identified by internal data (PDC), not just by name. Renaming in an anvil does not create a fake item.
- The bone is a vanilla bone with a marker: it still turns into bone meal and can still tame wolves.
