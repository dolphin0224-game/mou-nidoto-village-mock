# 『もう二度と』初日の追加収録

台詞はすべて本作用に用意し、開発用 PC の [AivisSpeech](https://aivis-project.com/) で合成しました。実在の出演者の演技や推薦を示すものではありません。音声モデル本体は同梱していません。

[収録台帳](recordings.json) の name に .m4a を付けると音源名になります。役ごとに使用したモデルと版、公開元を示します。元から同梱していたバスの音声と同じモデルで、台詞の一部を録り直しました。

| 役 | 使用したモデルと公開元 | 制作者など |
| --- | --- | --- |
| 葵 | [にせ 1.0.0](https://hub.aivis-project.com/aivm-models/6d11c6c2-f4a4-4435-887e-23dd60f8b8dd) | にせ |
| 陽菜・村人女性Ｂ | [まお 1.2.0](https://hub.aivis-project.com/aivm-models/a59cb814-0083-4369-8542-f51a29e72af7) | オズチャット -Oz Chat-、Trippy、ねゆたろ |
| 蓮・屋台の人 | [澤原 玄二郎 1.0.0](https://hub.aivis-project.com/aivm-models/2e1fdde8-d089-42d7-b64f-cf89952b1bdc) | 古山キリヲ |
| 栞 | [花音 1.0.0](https://hub.aivis-project.com/aivm-models/a670e6b8-0852-45b2-8704-1bc9862f2fe6) | 配布ページ参照 |
| 運転手・宿の主人・村人男性Ａ | [阿井田 茂 1.0.0](https://hub.aivis-project.com/aivm-models/47e53151-a378-46f3-abee-ce13aa07feb1) | 古山キリヲ |
| 村の少女 | [AivisSpeech: コハク 1.1.0](https://hub.aivis-project.com/aivm-models/22e8ed77-94fe-4ef2-871f-a86f94e9a579) | オズチャット -Oz Chat-、Trippy、ねゆたろ |
| 凌 | [M2 1.0.0](https://hub.aivis-project.com/aivm-models/d1a7446f-230d-4077-afdf-923eddabe53c) | litagin、AivisHub 配布 名無しさん@gpt |

M2 以外の上記モデルには [Aivis Common Model License 1.0](https://github.com/Aivis-Project/ACML/blob/master/ACML-1.0.md) が付属します。

**凌の音源** は [JVNV corpus](https://sites.google.com/site/shinnosuketakamichi/research-topics/jvnv_corpus) を使用した Style-Bert-VITS2 の jvnv-M2-jp から合成しました。収録台帳の role が ryo の音声ファイルは [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) で提供します。今回の加工は新規台詞の合成、速度と抑揚の調整、帯域の整理、レベルとピーク調整、ステレオ化、AAC 変換です。個別ファイルの条件は上記の台帳で確認できます。

## バスの音楽と環境音

元プロジェクト Awakening_02 の音源を使いました。

- swing.m4a は [Kevin MacLeod](https://incompetech.com/) の “Porch Swing Days - slower” です。[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) に基づき、抜粋、音量調整、フェード、AAC 変換を行いました。
- window.m4a と outside.m4a は Freesound の “Bus Interior” by joao44 と “Tokyo_Cicada.wav” by sound pro の該当部分を使用しています。[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) の音源を編集し、位置と音量を調整して AAC に変換しました。

廃村の葵の「立たなきゃ」「陽菜、まだ……」には、にせの合成音声から各帯域の強さを測り、息の音を重ねて音高と音量を時間に沿って加工したテイクを使用しています。収録台帳の rise-again と still-here に加工条件を記録しました。

屋台で遠くから聞こえる「眠るまで」の節（lantern-on-the-wind）は、まおの村人女性Ｂのテイクから音節ごとに音高と長さを編集し、残響を加えました。元の弦のフレーズに合わせた短い歌唱です。伴奏の lantern-street.m4a はプロジェクト内の lantern-strings.wav を伸縮・残響処理したものです。栞の返事は花音の音声です。

夜道の呼びかけ（road-coax、road-distant）はまおの声に反響を加えました。足跡を見つける声と宿への呼びかけなどの葵のテイクはにせ、屋台で分け合う提案をする蓮は収録台帳の offer-share です。

ファイルを移す場合はこの表示と収録台帳も一緒に移してください。

## 12月18日　桔梗　夕食から廃村の宿まで

`still/*.m4a` の27本は上表の葵、陽菜、凌、栞、蓮と同じ5モデルを使った日本語合成音声です。本人の実演収録は含みません。凌の該当ファイルおよび加工元テイクにも上記のクレジットと [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) を適用します。

`tools/bellflower/sources.json` には採用元37本の話者ID、よみ、速度、表現、ハッシュを、`recordings.json` には合成後の各カットの明細を残しました。語や文の組み替え、息の成分の加工、間と音程・音量の調整、帯域処理、リミッター、AAC化を行っています。空間の響きは本編側で加えます。

開発中は VillageWebMock で `node tools/bellflower/render.mjs <プロジェクト外の作業フォルダー> <ffmpeg.exeのパス> --check` を実行すると、同じ変換環境で音声と口形データを照合できます。照合には37本の FLAC と同じエンコーダーが必要です。モデルや外部APIの呼び出しはありません。通常の編集は Unity Timeline の音響と口形のクリップで行います。

## 12月18日　窓側　初めのバスから広場、二度目のバスまで

`window/*.m4a` 119本にも上表の日本語合成音声を使っています。到着時の子ども（arrivalChild）にはコハクの別のスタイルを使いました。屋台の声（vendor）は出演位置 circle1 に割り当てています。音声モデルと合成エンジンはゲームに含めていません。

`tools/window-seat/sources.json` に元テイク134本の声とハッシュ、`cuts.json` に採用区間、間、息、イントネーション、音量を記録しました。畑と家の歌は台詞の母音を本作用の旋律に沿って再合成しています。蓮の録音機から聞こえる声にも同じ音源を使っています。再生速度、帯域、残響などは本編側でも変化します。凌の14本および role が ryo の元テイク15本の加工音声にも前掲の [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) とクレジットが適用されます。

同じエンコーダーで照合するときは VillageWebMock で `node tools/window-seat/render.mjs <プロジェクト外の作業フォルダー> <ffmpeg.exeのパス> --check` を実行してください。元テイクの FLAC から配信用音声と口形の照合用データを生成します。
