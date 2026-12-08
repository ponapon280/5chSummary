# 生成AI関連「ツール」話題の抽出

## ComfyUI / ComfyUI Desktop

- **Stability MatrixからComfyUI Desktopへの乗り換え推奨**: ComfyUI Desktopの方が細かい改善が多く、Python・Pytorchの管理がしやすく、ComfyUI Cloudが使える環境もある。モデルの場所はStability Matrixのものをそのまま使え、パスを変えるだけで簡単に移行できる（873, 877）
- **Stability Matrixを使い続ける理由**: 面倒だからStability Matrixのままcomfy-uiもforge neoも使っている、という声（875）。モデル管理がしやすそうという理由でStability Matrix環境を継続使用する声（895）。CivitaiでのDLにChrome拡張が便利という声（889）
- **ComfyUI一強時代**: Stability Matrixはweb UIが乱立していた時期にまとめて管理できるのが便利だったが、今はcomfyui一強の時代で使う意味がなくなったという見方（898）
- **Desktop版とportable版の比較**: 当時はportable版の方が良いとされていたが今は違うかという問い（895）。portableが一番良いという意見もあり「あちこち分散されるより」という理由（894）
- **チャッピー（ChatGPT）による移行判断**: チャッピーに聞いたところ、現在のカスタムされたStability Matrix環境下でのcomfyuiからDesktop版に移る利点はあまりないと言われた（882）
- **手動git管理の運用**: 「手動ぎっぷる」→「起動しなくなったらチャッピーにlog張り付け」→「2-3分で直って利用」というノリでcomfyUIをgitで更新して使っている（891）
- **カスタムノードのモデルフォルダ問題**: Stability Matrixでは各モデルが共通Modelフォルダに入るが、カスタムノードによっては各UI直下のModelフォルダに入れないと駄目な縛りがあり面倒。ComfyUI Desktopでの対応を問う声あり（939）。回答として、それはカスタムノード側の問題なのでAIに書き換えてもらうだけで解決、共有フォルダも参照するようにする。Desktopに切り替えなくても対処可能（942, 944）
- **ComfyUI自体をAIに任せる運用**: comfy自体もうAIに任せており、たまに自分でやるのはStability Matrixのcivitai&civitai red検索インスコと自動アップデート停止が便利すぎるとのこと（943）
- **irodori v5をComfyUIで使用**: irodori v5をComfyUIで使えるようにしてみたが、滑らかだけど大袈裟になり、容量も多くv3などよりかなり重い（909）。irodoriに対してComfyUI本家が対応してくれるとありがたいという要望（884）

## Stability Matrix

- **新規参入への評価**: 新規で今からやるならメリットがほぼない。ただし既存使用者は別に気にしなくてよく、デメリットもあまりない。エージェントでComfyUIを外から管理するならシンプルな方が良いのでStability Matrixがない方が事故りにくそうだが、今のエージェントはStability Matrixがある程度で事故ることもなさそう（892）
- **流行時期の回想**: Stability Matrixは1年以上前に流行った（876）。web UIが乱立していた時期にまとめて管理できるのが便利だった（898）

## Strata（strataアプリ版 / agent）

- **ブラウザ操作対応**: strataアプリ版がブラウザを操作できるようになったらしいが、直でComfyを使ってくれるようになったかは不明（956）
- **ComfyUI同時使用時のスペック質問**: strataなどのagentとcomfyを同時に使っている人のスペックやモデルを知りたいという質問（983）
- **VRAM使用と速度**: strataとcomfyuiはVRAMの世界自動化で使えるが、自分の環境では遅い（986）
- **批判的な意見**: RAMを食って遅いゴミ、公式strataをまだ使っている人はいないだろうという厳しい評価（987）

## speech.cpp

- 音声生成の最適化実装待ちをしており、speech.cppでの最適化実装を待っているという言及（853）

## Google AU（Nano Banana関連）

- **Nano Banana試用と会員半額**: Nano Bananaを試してみたいが、Google AU新規会員半額の状況を気にしている（974）

## SANA-Video 2.5

- SANA-Video 2.5の性能についてどうなのかという関心（975）

## Yue2（音楽カバー生成ツール）

- Yue2で好みドンピシャの曲が出たが、歌詞を若干飛ばしている。Music coverのWFにその曲を入れて歌詞が直るまで修正するしかないか、という運用上の課題（970）

## forge neo

- 面倒くさいからStability Matrixのままcomfy-uiもforge neoも使っているという言及（875）

## reForge

- 眠っていたreForgeが目覚めたという噂の確認（946）

## muse（AIツール、文脈上LoRA自作に使用）

- **LoRA自作**: museが流行っているため知識ゼロから自作LoRAを作って改良している。手書き感を出したいが一定で飽和する感じ。汁（体液）は別途LoRAを作れと言われるし沼（965）
- **素材もmuseでお任せ**: 素材もmuseで作らせている。体型は指摘すればバージョンアップで改善される。cm単位で指定するとAIは分かりやすい。バイオ系の実験経験を活かし、大腸菌の株を見つける感覚で教授みたいに命令して24時間やらせている（993）
- **museの癖の問題**: museに作らせると癖が固定されてちんぽに響かなくなってしまう。参考画像を用意すべきかと思っていたが、単位でやるという方法を知った（994）