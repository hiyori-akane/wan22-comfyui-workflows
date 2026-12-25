# Wan2.2のComfyUIワークフロー

MacのComfyUIでWan2.2の動画を作るワークフローと、プロンプトを作るためのルールブックです。

| ファイル | 内容 | 使い方の記事 |
|---|---|---|
| wan22_flf2v_loop.json | FLF2V（最初と最後の画像を指定）で、ループ動画を作るワークフロー | [MacのOllamaでプロンプトを作り、Wan2.2のFLF2Vでループ動画にする](https://zenn.dev/hiyori_akane/articles/wan22-flf2v-loop-video) |
| SKILL.md | Wan2.2のプロンプトをLLMに書いてもらうためのルールブック | 同上 |
| examples.md | プロンプトの参考例。ローカルLLMでは、無いほうが安定します | 同上 |

モデルとカスタムノードは入っていません。必要なものは記事にまとめています。

I2V（画像から動画）のワークフローは、このリポジトリには入っていません。使い方は[記事](https://zenn.dev/hiyori_akane/articles/mac-wan22-comfyui-i2v-setup)を見てください。

## 出典とライセンス

このリポジトリのファイルは MIT License（`LICENSE`）です。ただし、`wan22_flf2v_loop.json` のもとになったComfyUI公式のテンプレートの部分は対象に含みません。その部分の著作権は Comfy Org にあり、下のライセンスに従います。

`wan22_flf2v_loop.json` は、ComfyUI公式のWan2.2のFLF2Vテンプレート（[Comfy-Org/workflow_templates](https://github.com/Comfy-Org/workflow_templates) の `video_wan2_2_14B_flf2v`）をもとに作っています。
このテンプレートは MIT License です。著作権表示とライセンス文は `THIRD_PARTY_LICENSES/Comfy-Org_workflow_templates_MIT.txt` に付けています。
プロンプトは、記事で紹介した例に差し替えてあります。

