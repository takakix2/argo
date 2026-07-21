# argo

A real shell in your pocket — a terminal with panes, SSH, and
sessions that survive disconnects.

This repository ships **prebuilt Android releases**. The source is private.

## Install (Android)

1. Download the `.apk` from [Releases](../../releases)
2. Allow "install from unknown sources" when prompted
3. Open the downloaded file

**Requirements**: Android 7.0 (API 24)+ / **arm64-v8a** 端末

**Note**: 署名の異なるビルドは上書きインストールできません。以前に別ビルドを入れている場合は先にアンインストールしてください。

> アイコンには現在 **hsh** と表示されます（シェル本体の名前です)。次のビルドで **argo** に統一します。

## Beta feedback

ベータです。**報告が入ってくることが、そのまま品質になります。**

**特に壊れやすいところ**（ここを触ってもらえると助かります）:

1. **日本語入力・IME** — 変換、キーボード上の記号バー
2. **切断からの復帰(reattach)** — SSH で母艦に繋ぎ、機内モードにする/アプリを閉じる → 戻れるか
3. **ペイン分割** — 右上の **☰** →「右に分割」。特にタブレット横持ち
4. **普通のシェル操作** — パイプ、リダイレクト、補完

**報告のしかた** — [Discord](https://discord.gg/XU2GZcrRR4) へ:

- 何をしたら、何が起きたか（スクショがあると助かります）
- **`argo info` の出力**（端末・ビルド情報が入ります）

---

**English**: This is a beta. The areas most likely to break are IME/text
input, reconnect-and-reattach after losing the network, split panes on a
tablet, and ordinary shell work (pipes, redirects, completion). Report on
[Discord](https://discord.gg/XU2GZcrRR4) with what you did, what happened,
and the output of `argo info`.

## Status

Beta.
