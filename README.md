# argo

A real shell in your pocket — a terminal with panes, SSH, and
sessions that survive disconnects.

This repository ships **prebuilt Android releases**. The source is private.

## Install (Android)

1. Download the `.apk` from [Releases](../../releases)
2. Allow "install from unknown sources" when prompted
3. Open the downloaded file

**Requirements**: Android 7.0 (API 24)+ / **arm64-v8a** 端末

**Note**: 署名の異なるビルドは上書きインストールできません。以前に別ビルドを入れている場合は先にアンインストールしてください（ここで配っているビルド同士は同じ鍵なので、そのまま更新できます）。

> ⏳ **ベータ版はビルドから180日で停止します。** 停止日はアプリ内の **設定 → ヘルプ → バージョン情報** に出ます。
> 期限が来たら、このページから新しいビルドに入れ替えてください。

## Beta feedback

ベータです。**報告が入ってくることが、そのまま品質になります。**

**特に壊れやすいところ**（ここを触ってもらえると助かります）:

1. **日本語入力・IME** — 変換、キーボード上の記号バー
2. **切断からの復帰(reattach)** — SSH で母艦に繋ぎ、機内モードにする/アプリを閉じる → 戻れるか
3. **ペイン分割** — 右上の **☰** →「右に分割」。特にタブレット横持ち
4. **普通のシェル操作** — パイプ、リダイレクト、補完

**報告のしかた** — [Discord](https://discord.gg/XU2GZcrRR4) へ:

- 何をしたら、何が起きたか（スクショがあると助かります）
- **設定（右上の ⚙）→ ヘルプ → バージョン情報 → 「コピー」** で取れる数行を貼ってください
  （バージョン・ビルド・端末情報が入ります）

---

**English**: This is a beta, and it stops working 180 days after it was built —
the exact date is in **Settings → Help → About**. The areas most likely to break
are IME/text input, reconnect-and-reattach after losing the network, split panes
on a tablet, and ordinary shell work (pipes, redirects, completion). Report on
[Discord](https://discord.gg/XU2GZcrRR4) with what you did, what happened, and
the few lines from **Settings → Help → About → Copy**.

## Status

Beta.
