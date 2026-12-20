# 『もう二度と』初日の追加収録

台詞はすべて本作用に用意し、開発用 PC の [AivisSpeech](https://aivis-project.com/) で合成しました。実在の出演者の演技や推薦を示すものではありません。音声モデル本体は同梱していません。

[収録台帳](recordings.json) の name に .m4a を付けると音源名になります。役ごとに使用したモデルと版、公開元を示します。元から同梱していたバスの音声と同じモデルで、初日の台詞を読み直しました。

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

廃村の葵の「立たなきゃ」「陽菜、まだ……」は、にせの合成音声に間、音高、音量の調整を施しました。収録台帳の rise-again と still-here に加工条件を記録しました。

屋台で遠くから聞こえる「眠るまで」の節（lantern-on-the-wind）は、まおの村人女性Ｂのテイクから音節ごとに音高と長さを編集し、残響を加えました。元の弦のフレーズに合わせた短い歌唱です。伴奏の lantern-street.m4a はプロジェクト内の lantern-strings.wav を伸縮・残響処理したものです。栞の返事は花音の音声です。

夜道の呼びかけ（road-coax、road-distant）はまおの声に反響を加えました。足跡を見つける声と宿への呼びかけなどの葵のテイクはにせ、屋台で分け合う提案をする蓮は収録台帳の offer-share です。

ファイルを移す場合はこの表示と収録台帳も一緒に移してください。

## 12月20日　バスから最初のループまで

本編の166音源と選び直し用の別読み166音源は、上表の7モデルを用いた日本語の合成音声です。声の演出、台本と旋律は本作のために作成しました。窓側（window）120本、桔梗（still）27本と直下の19本を使用します。別読みは readings に置いています。二曲の旋律は共通で、そのあとの話し声を別々に収録しています。到着時の子ども（arrivalChild）はコハクの別スタイル、屋台の人（vendor）は澤原 玄二郎で、立ち位置は circle1 です。

収録台帳の delivery.group は台詞の識別名、choice は採用テイク、caption は対応字幕、captionsAt と speechAt は改ページと発話の時刻です。字幕だけの内心や写真の選択による台詞の合成は Unity Timeline 側で編集します。delivery のない項目は以前の収録です。番号や記号は優劣を示しません。

同じ役の声で読み方や速度、抑揚、間の異なるものを作り、発音、役柄、前後の台詞とのつながりで選びました。切り出し、無音区間、抑揚、帯域、音量、ピークの調整と AAC 化を行いました。二通りの「灯りをひとつ」の歌は母音の高さと長さを旋律に合わせて編集しています。音源に人工的な息を重ねていません。場所による響きや録音機から聞こえる声は本編で処理します。

元テイクと編集記録は開発用の tools 以下の window-seat（歌用の2本を含む122本）、bellflower（27本）、field-read（19本）、alternate-read（本編と共通の歌用2本を含む168本）にあります。各フォルダーの sources.json に音声モデルの話者ID、入力、設定、音源のハッシュ、cuts.json に採用した区間と加工内容を記録しています。凌の合成音声には別読みおよび元テイクを含めて上記のクレジットと [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) を適用します。エンジンとモデル本体はゲームに含めていません。

再現の際は VillageWebMock で `node tools/window-seat/render.mjs <プロジェクト外の作業フォルダー> <ffmpeg.exeのパス> --check` のようにフォルダーごとに実行します。変換に用いたものと同じバージョン・設定のエンコーダーが必要です。通常の選択と調整は Unity Timeline から行えます。
