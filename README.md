
<div align="center">

# LuisR385

**Game Programmer / Library & Tools Developer**

C / C++ · Graphics · Middleware · Open Source

<img src="https://skillicons.dev/icons?i=c,cpp,cmake,git,github,visualstudio,neovim&theme=dark" />

<br>

**Building libraries and tools for game development.**

</div>

---

## About Me

ゲームプログラミングを学びながら、C / C++ を中心に
ゲーム開発向けライブラリや開発支援ツールを制作しています！

特に、リアルタイムレンダリング、グラフィックスAPI、
ミドルウェアの統合、低レベルプログラミングに関心があります！

既存ライブラリの内部実装を調査し、
不具合の修正やAPIの改善など、OSSへのコントリビューションにも取り組んでいます！

使いやすいAPIと信頼性の高い内部実装を両立させることを目指しています！

## Selected Projects

### NOTE : including WIP project

### Game Development Libraries

| Project | Description | Technology |
| :--- | :--- | :--- |
| [rtextJP](https://github.com/LuisR385/rtextJP) | 日本語テキスト処理・レイアウトライブラリ | C99 / raylib |
| [DxLImGui](https://github.com/LuisR385/DxLImGui) | DxLibとDear ImGuiの統合ライブラリ | C++17 / DirectX 11 |
| [raylib-effekseer](https://github.com/LuisR385/raylib-effekseer) | Effekseerのエフェクト再生をraylibに統合 | C++17 / OpenGL |
| [raylib-jolt](https://github.com/LuisR385/raylib-jolt) | raylibとJolt Physicsの統合プロジェクト | C++17 / Jolt Physics |
| [GA](https://github.com/LuisR385/GA) | ゲーム向けオーディオライブラリ開発プロジェクト | C / Audio |

### Developer Tools

| Project | Description |
| :--- | :--- |
| [msvc-tools.nvim](https://github.com/LuisR385/msvc-tools.nvim) | Neovim向けMSVC開発支援ツール |
| [How-To-Github-OIC](https://github.com/LuisR385/How-To-Github-OIC) | Git / GitHubに関する学習資料 |

### Project Showcase

<div align="center">

<a href="https://github.com/LuisR385/raylib-effekseer">
  <img src="https://raw.githubusercontent.com/LuisR385/raylib-effekseer/HEAD/docs/raylib-effekseer-demo.gif" width="80%" alt="raylib-effekseer demo" />
</a>

**raylib-effekseer — Real-time Visual Effects**

</div>

---

## Open Source Contributions

raylib のメモリリーク修正や描画関数の引数チェックに取り組んでいます。
公式チートシートの日本語訳を作成し、バージョンアップに合わせて更新しています。

### [raylib](https://github.com/raysan5/raylib)

| PR | Description | Status |
| :--- | :--- | :--- |
| [#6507](https://github.com/raysan5/raylib/pull/6507) | Add a camera frustum culling example | Open |
| [#5968](https://github.com/raysan5/raylib/pull/5968) | Fix a clipboard image memory leak | Merged |
| [#5963](https://github.com/raysan5/raylib/pull/5963) | Fix a memory leak when loading WAV files | Merged |
| [#5909](https://github.com/raysan5/raylib/pull/5909) | Validate ring counts in DrawCapsule and DrawCapsuleWires | Merged |
| [#5907](https://github.com/raysan5/raylib/pull/5907) | Fix a memory leak in UnloadModel() | Merged |

### [raylib.com](https://github.com/raysan5/raylib.com)

| PR | Description | Status |
| :--- | :--- | :--- |
| [#135](https://github.com/raysan5/raylib.com/pull/135) | Link to the Russian cheatsheet from the Japanese version | Merged |
| [#131](https://github.com/raysan5/raylib.com/pull/131) | Update the Japanese cheatsheet for raylib 6.2 | Merged |
| [#128](https://github.com/raysan5/raylib.com/pull/128) | Propose Japanese translation updates and a Russian language link | Closed (unmerged) |
| [#125](https://github.com/raysan5/raylib.com/pull/125) | Restore the missing English audio module | Merged |
| [#122](https://github.com/raysan5/raylib.com/pull/122) | Add the Japanese cheatsheet translation | Merged |

[外部リポジトリへの公開PRを見る →](https://github.com/pulls?q=is%3Apr+is%3Apublic+author%3ALuisR385+-user%3ALuisR385)

### Pull Requests in My Projects

<details>
<summary>自作ライブラリの開発履歴を見る（rtextJP / DxLImGui / raylib-effekseer）</summary>

#### [rtextJP](https://github.com/LuisR385/rtextJP)

| PR | 変更内容 |
| :--- | :--- |
| [#11](https://github.com/LuisR385/rtextJP/pull/11) | ヘッダーの更新 |
| [#10](https://github.com/LuisR385/rtextJP/pull/10) | バージョンを 0.2.0 に更新 |
| [#9](https://github.com/LuisR385/rtextJP/pull/9) | 回転描画サンプルでフォントにバイリニアフィルタを適用 |
| [#8](https://github.com/LuisR385/rtextJP/pull/8) | 描画先の矩形の計算を見直し |
| [#7](https://github.com/LuisR385/rtextJP/pull/7) | テキストの回転描画サンプルを追加 |
| [#6](https://github.com/LuisR385/rtextJP/pull/6) | DrawEx API を追加 |
| [#5](https://github.com/LuisR385/rtextJP/pull/5) | Draw Range Ex API を追加 |
| [#4](https://github.com/LuisR385/rtextJP/pull/4) | README と CI を更新 |
| [#3](https://github.com/LuisR385/rtextJP/pull/3) | ビルド設定を改善 |
| [#2](https://github.com/LuisR385/rtextJP/pull/2) | ローカル用の .clangd 設定を削除 |
| [#1](https://github.com/LuisR385/rtextJP/pull/1) | CODEOWNERS を追加 |

#### [DxLImGui](https://github.com/LuisR385/DxLImGui)

| PR | 変更内容 |
| :--- | :--- |
| [#15](https://github.com/LuisR385/DxLImGui/pull/15) | StylePreset の型宣言を整理 |
| [#14](https://github.com/LuisR385/DxLImGui/pull/14) | シングルヘッダー版のビルド設定を追加 |
| [#13](https://github.com/LuisR385/DxLImGui/pull/13) | レンダーターゲット作成 API を公開 |
| [#12](https://github.com/LuisR385/DxLImGui/pull/12) | LoadImageFromFile API の TODO を追加 |
| [#11](https://github.com/LuisR385/DxLImGui/pull/11) | 入力処理を分離 |
| [#10](https://github.com/LuisR385/DxLImGui/pull/10) | UpdateKeyMappingsDxLImGui を BeginFrame に組み込み |
| [#9](https://github.com/LuisR385/DxLImGui/pull/9) | コントローラーのスティック入力処理を変更 |
| [#8](https://github.com/LuisR385/DxLImGui/pull/8) | コントローラー入力を追加 |
| [#7](https://github.com/LuisR385/DxLImGui/pull/7) | 入力処理を追加 |
| [#6](https://github.com/LuisR385/DxLImGui/pull/6) | Zed 向けの入力補完を追加 |
| [#5](https://github.com/LuisR385/DxLImGui/pull/5) | スクリプトの使い方を文書化 |
| [#4](https://github.com/LuisR385/DxLImGui/pull/4) | dist を削除して追跡対象から除外 |
| [#3](https://github.com/LuisR385/DxLImGui/pull/3) | Issue などのテンプレートを追加 |
| [#2](https://github.com/LuisR385/DxLImGui/pull/2) | CODEOWNERS を設定 |
| [#1](https://github.com/LuisR385/DxLImGui/pull/1) | リリース用のバッチと Python スクリプトを追加 |

#### [raylib-effekseer](https://github.com/LuisR385/raylib-effekseer)

| PR | 変更内容 |
| :--- | :--- |
| [#2](https://github.com/LuisR385/raylib-effekseer/pull/2) | トレース用 API を追加 |
| [#1](https://github.com/LuisR385/raylib-effekseer/pull/1) | エフェクトアセット用クラスと EffectHandle 構造体を追加 |

[すべての公開PRを見る →](https://github.com/pulls?q=is%3Apr+is%3Apublic+author%3ALuisR385)

</details>

---

## Technical Interests

<table>
<tr>
<td width="50%" valign="top">

### Graphics & Rendering

- Real-time rendering
- Vulkan
- OpenGL
- DirectX 11
- Shader programming
- Skeletal animation
- GPU skinning

</td>
<td width="50%" valign="top">

### Library Development

- C / Modern C++
- C API design
- Memory management
- RAII & resource ownership
- Single-header libraries
- Middleware integration
- API usability

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Developer Tools

- Dear ImGui
- Debug visualization
- Asset inspection
- Development workflow
- Neovim / MSVC

</td>
<td width="50%" valign="top">

### Software Engineering

- CMake
- Git / GitHub
- GitHub Actions
- Automated testing
- ASan / UBSan
- Technical documentation

</td>
</tr>
</table>

---

## Currently Exploring

- Vulkan-based rendering and graphics abstractions
- Real-time character animation
- Game audio library development
- C / C++ memory layout and performance
- Library architecture and API design

---

## Development Philosophy

> Simple APIs. Reliable implementations.

- 利用者が理解しやすいAPIを設計する。
- リソースの所有権とライフタイムを明確にする。
- 実装だけでなく、テストやドキュメントも重視する。
- 既存技術の内部構造を理解し、開発に応用する。

---

## GitHub Activity

<div align="center">

<img width="95%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=LuisR385&theme=github_dark" />

<img width="47%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=LuisR385&theme=github_dark" />
<img width="47%" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=LuisR385&theme=github_dark" />

</div>

---

<div align="center">

**Learn. Build. Improve. Contribute.**

<sub>C / C++ · Graphics · Libraries · Developer Tools · Open Source</sub>

</div>
