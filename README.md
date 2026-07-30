<div align="center">

# LuisR385

### Game Programmer / Engine & Tools Developer

<img
  src="https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&size=18&duration=2600&pause=900&color=00D9FF&center=true&vCenter=true&width=720&lines=C%2B%2B+%2F+C+Systems+Programming;Game+Engine+%26+Developer+Tools;Real-time+Rendering+and+Graphics;Open-source+Software+Development"
/>

<br>

[![GitHub](https://img.shields.io/badge/GitHub-LuisR385-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/LuisR385)
[![Profile Views](https://komarev.com/ghpvc/?username=LuisR385&style=for-the-badge&color=0078D6)](https://github.com/LuisR385)

</div>

---

## About Me

ゲームプログラミングとゲームエンジン開発を学んでいる学生です。

主に **C++ / C** を使用し、リアルタイムレンダリング、ゲーム向け基盤システム、  
グラフィックスライブラリの統合、開発ツールなどを制作しています。

完成した機能を作るだけでなく、次の点を重視しています。

- 所有権とライフタイムが明確なAPI設計
- デバッグ・テスト・保守を考慮したアーキテクチャ
- メモリ、描画負荷、毎フレーム処理を意識した実装
- ドキュメント、サンプル、CIを含む再利用可能なライブラリ設計

```cpp
namespace LuisR385
{
    constexpr auto Focus =
        "Game Engines / Rendering / Developer Tools / Open Source";
}
```

---

## Featured Open-Source Projects

<table>
<tr>
<td width="50%" valign="top">

### [RTextJP](https://github.com/LuisR385/rtextJP)

**Japanese-friendly text utilities for raylib**

raylibで日本語を扱いやすくするための、  
**C99 single-headerライブラリ**です。

- UTF-8デコード・検証・文字位置変換
- 日本語と英語のテキスト折り返し
- 行頭・行末の簡易禁則処理
- 横書き・縦書きレイアウト
- JIS X 0208文字セットプリセット
- 固定長バッファによるUTF-8入力
- ASan / UBSanを使用したテスト
- C++互換ヘッダ

**Tech:** `C99` `raylib` `CMake` `UTF-8`

</td>
<td width="50%" valign="top">

### [DxLImGui](https://github.com/LuisR385/DxLImGui)

**Dear ImGui integration for DxLib and DirectX 11**

DxLibの描画環境とDear ImGuiのWin32 / DirectX 11  
バックエンドを接続する **C++17ライブラリ**です。

- DxLibのD3D11デバイスをImGuiへ統合
- Keyboard / Mouse / Controller入力統合
- RAIIによる画像・描画先管理
- DxLib RenderTargetのImGui表示
- Shader Resource Viewの再利用
- Docking / Multi-Viewport対応
- リリースパッケージ生成ツール
- 回帰・安全性テスト

**Tech:** `C++17` `DirectX 11` `DxLib` `Dear ImGui`

</td>
</tr>
</table>

<div align="center">

[![RTextJP](https://github-readme-stats.vercel.app/api/pin/?username=LuisR385&repo=rtextJP&theme=github_dark&hide_border=true)](https://github.com/LuisR385/rtextJP)
[![DxLImGui](https://github-readme-stats.vercel.app/api/pin/?username=LuisR385&repo=DxLImGui&theme=github_dark&hide_border=true)](https://github.com/LuisR385/DxLImGui)

</div>

---

## Open-Source Contributions

raylibおよび関連プロジェクトに対して、不具合調査、メモリ管理、  
レンダリングAPIの入力検証、ローカライズなどの改善提案を行っています。

### raylib

- [`UnloadModel()`のスキニングモデル関連メモリリーク修正](https://github.com/raysan5/raylib/pull/5907)
- [`DrawCapsule()`の不正なrings値に対する入力検証](https://github.com/raysan5/raylib/pull/5909)
- [WAV読み込み・解放処理に関するメモリリーク修正](https://github.com/raysan5/raylib/pull/5963)
- [クリップボード画像取得処理のメモリリーク修正](https://github.com/raysan5/raylib/pull/5968)

### raylib.com

- [raylib cheatsheetの日本語翻訳](https://github.com/raysan5/raylib.com/pull/122)
- [英語版Audioモジュールの欠落パス修正](https://github.com/raysan5/raylib.com/pull/125)

> I enjoy investigating issues close to the engine layer:  
> memory ownership, rendering behavior, input validation, and platform integration.

---

## Technical Areas

<table>
<tr>
<td valign="top" width="33%">

### Engine

- Game loop architecture
- ECS / component design
- Resource management
- Asset pipelines
- Debug tooling
- Data-oriented design

</td>
<td valign="top" width="33%">

### Graphics

- DirectX 11(主にDxLibの内蔵されたもの)
- OpenGL fundamentals
- Real-time rendering
- Render targets
- Texture resource views
- UI renderer integration

</td>
<td valign="top" width="33%">

### Systems

- Modern C++
- C99 libraries
- RAII and ownership
- Memory diagnostics
- API design
- Cross-platform CMake

</td>
</tr>
</table>

---

## Languages & Tools

<div align="center">

### Core

<img src="https://skillicons.dev/icons?i=cpp,c,cmake,visualstudio,vscode,git,github&theme=dark" />

### Graphics & Game Development

<img src="https://img.shields.io/badge/DirectX_11-0078D4?style=for-the-badge&logo=windows11&logoColor=white">
<img src="https://img.shields.io/badge/OpenGL-5586A4?style=for-the-badge&logo=opengl&logoColor=white">
<img src="https://img.shields.io/badge/raylib-000000?style=for-the-badge&logo=raylib&logoColor=white">
<img src="https://img.shields.io/badge/Dear_ImGui-1F1F1F?style=for-the-badge">
<img src="https://img.shields.io/badge/DxLib-00599C?style=for-the-badge">
<img src="https://img.shields.io/badge/Unity-000000?style=for-the-badge&logo=unity&logoColor=white">

### Engineering

<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white">
<img src="https://img.shields.io/badge/clangd-262D3A?style=for-the-badge&logo=llvm&logoColor=white">
<img src="https://img.shields.io/badge/AddressSanitizer-5A45FF?style=for-the-badge">
<img src="https://img.shields.io/badge/UBSan-5A45FF?style=for-the-badge">

</div>

---

## Current Development Goals

現在は、小規模ながら完成度の高いゲームエンジンを目標に、  
次のシステムを段階的に構築しています。

```text
Engine
├── Application & Game Loop
├── Rendering Abstraction
├── Entity / Component System
├── Input System
├── Asset Management
├── Scene Management
├── Debug UI
└── Developer Tools
```

特に、機能数を増やすことよりも、

- 各サブシステムの責務を明確にする
- デバッグ可能な状態を維持する
- 小さなゲームを最後まで完成させられる構成にする
- 将来的な2D / 3D拡張を妨げない設計にする

ことを優先しています。

---

## GitHub Activity

<div align="center">

<img height="170"
  src="https://github-readme-stats.vercel.app/api?username=LuisR385&show_icons=true&theme=github_dark&hide_border=true&rank_icon=github"
/>
<img height="170"
  src="https://github-readme-stats.vercel.app/api/top-langs/?username=LuisR385&layout=compact&theme=github_dark&hide_border=true&langs_count=8"
/>

<br>

<img
  src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=LuisR385&theme=github_dark"
/>

<br>

[![GitHub Streak](https://github-readme-streak-stats.herokuapp.com?user=LuisR385&theme=github-dark-blue&hide_border=true)](https://git.io/streak-stats)

</div>

---

## Engineering Values

```text
Correctness before cleverness.
Ownership before abstraction.
Measurement before optimization.
A small finished system is more valuable than a large unfinished one.
```

---

<div align="center">

### Building reliable systems behind interactive experiences.

<sub>C++ · Game Engines · Rendering · Tools · Open Source</sub>

</div>
