# GeyserDisplayEntity（改造版 1.0.15-sd1）

上流 [GeyserExtensionists/GeyserDisplayEntity](https://github.com/GeyserExtensionists/GeyserDisplayEntity)（3d22bff）に、
**Java の ItemDisplay の向きを統合版へ送るオプション `java-rotation`** を足した版。
上流の説明は下の「Upstream README」にそのまま残している。

## 状態

- Geyser 2.12.1-b1276（Spigot / Velocity）で動作確認済み（2026-11-05、Paper 1.21.8 の試験台で統合版と Java 版を並べて目視）
- 上流 1.0.14 は Geyser 2.12.1 で `Item.javaKey()` が無く、ItemDisplay を処理するたびに `NoSuchMethodError` で落ちる。この版は上流の修正（1.0.15 相当）を含む
- `java-rotation` を書かない Mappings の挙動は上流と同じ

## 何を足したか

上流は、Java の ItemDisplay の
- transformation の回転（`left_rotation` / `right_rotation` の四元数）
- 実体の pitch（`tp … facing` などで付く上下の向き）

を統合版の骨（`geyser:r_x/r_y/r_z`）へ送らない。Mappings の `rotation` に書いた固定値だけが送られ、四元数から出した向きは
本体の yaw に畳まれる。そのため、寝かせた槍が統合版では立つ・着弾点を向く傾きが出ない・Y 軸の回転が出ない、が起きる。

`java-rotation: true` を書いた Mappings に当たった Display だけ、送る値を次にする。

```
r_x = rotation.x（Mappings） + 四元数のX + java-pitch-sign × 実体の pitch
r_y = -(rotation.y + 四元数のY)
r_z = -(rotation.z + 四元数のZ)
本体の yaw = 実体の yaw だけ（四元数の yaw は畳まない。骨と二重になって打ち消すため）
```

四元数は Z·Y·X の順のオイラー角にしてから足す。骨は X→Y→Z の親子なので、**1 軸だけの回転（X だけ・Y だけ）は Java と一致する。
複数の軸を組み合わせた回転はずれうる。** 補間（interpolation）は上流と同じく効かない。

## 使い方

### 1. 入れる

`build/libs/GeyserDisplayEntity-1.0.15-sd1.jar` を Geyser の `extensions/` に置く（上流の jar と 2 本置かない）。
統合版向けのパック `GeyserDisplayEntityPack.mcpack` は上流のものをそのまま `packs/` に置く。反映は Geyser の再起動。

### 2. Mappings（`extensions/geyserdisplayentity/Mappings/*.yml`）

```yaml
mappings:
  hwq_lance:
    type: "minecraft:prismarine_shard"        # Java の素材
    item-identifier: "halloween:hwq_lance"   # Geyser の対応表で訳された統合版の独自アイテム ID（geyser_custom: は付けない）
    displayentityoptions:
      y-offset: -0.5
      vanilla-scale: false
      vanilla-scale-multiplier: 1
      hand: false                # 独自アイテムを胴の枠に着せる（attachable で描く前提）
      java-rotation: true        # ← この版で追加。Java の回転と pitch を送る
      java-pitch-sign: 1         # ← この版で追加。pitch の向きが逆に見えたら -1（既定 1）
      rotation: [0, 0, 0]        # 統合版だけの補正（度）。java-rotation と足し算される
      translation: [0, 0, 0]
```

Mappings と config の変更は `/geyserdisplayentity reload` で反映できる（jar・対応表・パックの差し替えは再起動が要る）。
`settings.debug.log-displays: true` にすると、統合版の人が見た Display ごとに
`ItemDisplay java=… bedrock=… custom=… mapped=… -> SHOWN/HIDDEN` がログに出る。

### 3. 独自アイテムを立体で描く attachable（統合版パック側）

Geyser の対応表（format_version 2 の item_model 定義）で Java の `item_model` を統合版の独自アイテムに訳し、
その ID の attachable を統合版パックに入れる。`hand: false`（胴の枠）で着せた場合、統合版は次のように振る舞う（実機で確認）。

| 項目 | 統合版の振る舞い | attachable でやること |
|---|---|---|
| 倍率 `geyser:s_*` | **継ぐ**（足元＝高さ 0 を中心に掛かる） | 自分では掛けない（掛けると 2 乗になる）。模型の中心が 8px なら、根の骨を `8 / s - 8` px 持ち上げて中心を戻す |
| 回転 `geyser:r_*` | **継がない** | 自分の骨に X→Y→Z の親子で掛ける |
| `binding` | 不要 | 結ばない（`geyser_z` に結ぶと倍率が二重になる） |
| `c.item_slot` | 当てにならない | 枠で分岐しない |

```json
"animation.example.rot": {
  "loop": true,
  "bones": {
    "root": { "position": [0, "8 / math.max(c.owning_entity->q.property('geyser:s_y'), 0.001) - 8", 0] },
    "rot_x": { "rotation": ["c.owning_entity->q.property('geyser:r_x')", 0, 0] },
    "rot_y": { "rotation": [0, "c.owning_entity->q.property('geyser:r_y')", 0] },
    "rot_z": { "rotation": [0, 0, "c.owning_entity->q.property('geyser:r_z')"] }
  }
}
```

骨は `root`（pivot [0,8,0]）→ `rot_x` → `rot_y` → `rot_z`（cube はここ）の親子にし、attachable の `scripts.animate` で常に流す。

- 暗くても明るく見せたい物は material を `entity_emissive_alpha` にし、テクスチャのアルファを発光の強さにする（0＝最大の明るさ。RGBA が全部 0 の画素だけ抜ける。半透明は使えない）
- Java の Glowing（壁越しの縁取り）は統合版に無い。壁越しに見せたい目印は TextDisplay を使う（Geyser が名札に変換し、名札は壁越しに見える）

## ビルド

```bash
./gradlew shadowJar     # JDK 21（toolchain）。成果物は build/libs/GeyserDisplayEntity-1.0.15-sd1.jar
```

## 変更したファイル

- `src/main/java/.../entity/SlotDisplayEntity.java` … `java-rotation` / `java-pitch-sign` のフィールドと、回転の送り直し
- `src/main/java/.../entity/ItemDisplayEntity.java` … Mappings からオプションを読む・pitch が変わったら送り直す・`bedrockRotation()` で四元数の yaw を畳まない
- `build.gradle.kts` … version を `1.0.15-sd1` に

---

## Upstream README

## GeyserDisplayEntity

## About
This Geyser Extension provides Item Display support, allows players to see Nexo, CraftEngine and ItemAdder item displays

## FAQ
### How to use this extension?
You can use a converter to help you generate all of the required mappings and resoucres you need from [kafal](https://kafal.pogmc.net)
### Where can I contact you?
You can contact us on our Discord: https://discord.gg/NNNaUdAbpP

## Credits
- Most of the code comes from [Kastle's branch](https://github.com/Kas-tle/Geyser/tree/feature/display-entities)

## License
GeyserDisplayEntity is licensed under the [AGPL - 3.0 license](https://github.com/MxSGames/mc-Widgets-plugin/blob/main/LICENSE)