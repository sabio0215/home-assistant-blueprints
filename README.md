# Home Assistant ブループリント集（個人制作・非公式）

これは Home Assistant 公式のものではなく、個人が制作・公開しているブループリント集です。

実運用で磨いた Home Assistant のブループリント集です。
「しきい値を超えたらON」だけではない、実生活で破綻しない設計
（ヒステリシス、持続条件、運転上限、クールダウンなど）を入れています。

## ブループリント一覧

### CO2連動換気コントロール
CO2濃度が上がったら換気扇を回し、下がったら止める自動化。
チャタリング防止と回しっぱなし防止の設計入り。

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fsabio0215%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fblueprints%2Fco2_ventilation_control.yaml)

- ファイル：[`blueprints/co2_ventilation_control.yaml`](blueprints/co2_ventilation_control.yaml)
- 解説：[docs/co2-ventilation.md](docs/co2-ventilation.md)

## 使い方

上のボタンから取り込むか、YAMLファイルを
`config/blueprints/automation/` に配置して、設定 → 自動化とシーン →
ブループリント から自動化を作成してください。

## 利用条件

[LICENSE](LICENSE) を参照してください。個人利用は自由です。
再配布する場合は出典（このリポジトリへのリンク）を明記してください。

---

Home Assistant blueprints refined in real daily use — with hysteresis,
sustained-condition triggers, max run time and cooldown, not just
"turn on above a threshold". See each blueprint's doc for details.
