# 宮保拼音

配方：℞ **`combo-pinyin`**

[Rime](https://rime.im) 宮保拼音輸入方案

![](https://github.com/rime/home/blob/master/images/combo-pinyin-v3/combo-pinyin-logo.png)

## 簡介

宮保拼音是由 [居戎氏](https://github.com/lotem) 設計、在標準電腦鍵盤上多鍵並擊輸入拼音的方法。

*並擊* （chord-typing）是指：同時按下鍵盤上的多個按鍵。

### 指法演示

  - 〈宮保拼音並擊術〉[YouTube](https://youtube.com/shorts/iLqb8Pmah7Q) · [嗶哩嗶哩](https://www.bilibili.com/video/BV1PirLYfE1s/)
  - 〈東風破早梅〉[YouTube](https://youtu.be/ng_c5CtKQ9U) · [嗶哩嗶哩](https://www.bilibili.com/video/BV1i4ouYvEH2/)
  - 〈中州韻〉[YouTube](https://youtu.be/XmiRvFWD_7w) · [嗶哩嗶哩](https://www.bilibili.com/video/BV1fFRDY7EFY/)
  - 〈鼠鬚管〉[YouTube](https://youtu.be/PtChKETA6SQ) · [嗶哩嗶哩](https://www.bilibili.com/video/BV1euZUY5EiQ/)
  - 〈早知道，还是 RIME〉[嗶哩嗶哩](https://www.bilibili.com/video/BV1zvYnzREMC/)

### 學習資料

  - [宮保拼音教程](https://github.com/rime/home/wiki/ComboPinyin)
  - [宮保拼音鍵位練習](https://rime.io/typewriter/)

〈宮保拼音鍵位練習〉使用說明

  - 按 <kbd>回車</kbd> 輸入拼音，反查宮保拼音鍵位
  - 按 <kbd>ESC</kbd> 選擇練習題
  - 按 <kbd>ESC</kbd> <kbd>TAB</kbd> 選擇輸入方案
  - 按 <kbd>ESC</kbd> <kbd>TAB</kbd> <kbd>TAB</kbd> 選擇鍵盤佈局

### 細分方案

輸入方案 `combo_pinyin` 可通過修改配置選擇以下 [並擊鍵盤佈局](layouts.md)：

  - 七指禪，兼容通用鍵盤
  - 八指禪，用於分體式鍵盤或有拆分空格設計的鍵盤
  - 九宮格，用 3×3 小鍵盤並擊輸入拼音（待開發）
  - 速錄鍵盤（待開發）

### 縮略碼與速記

七指禪佈局支持自定義縮略碼與速記方案，利用閒置的並擊組合快速輸入常用詞。

縮略碼不遵循嚴格的編碼規則，需要使用者根據自己的用詞習慣和對拼音的理解逐一制定。
將詞語中標誌性的語音信息壓縮在一次並擊的編碼中以方便記憶，但不得與已有並擊碼衝突。

擴展速記方案與縮略碼詞庫可參考：[℞ `lotem/rime-combo-pinyin-steno`](https://github.com/lotem/rime-combo-pinyin-steno)。

### 聲調輔碼

方案 `combo_pinyin_tone_aux` 配合地球拼音詞典，支持單擊符號鍵追加聲調。

  - [演示視頻](https://www.bilibili.com/video/BV1B6g5zmEDs/)

### 聲韻調並擊

方案 `combo_pinyin_tone` 配合地球拼音詞典，支持聲韻調一次並擊。

  - [演示視頻](https://www.bilibili.com/video/BV1wA8MzEELt/)

### 音韻方言

宮保拼音的設計思路和實現方法可推廣到古漢語和各種漢語方言。

  - 古漢語並擊輸入演示：[宫保并击录入诗经「隰有苌楚」](https://www.bilibili.com/video/BV12attzGEht/)
  - 粵拼並擊輸入演示：[宫保粤拼「七指禅」并击，出鞘！](https://www.bilibili.com/video/BV1UfY3z7EUf/)
  - 宮保粵拼輸入方案 [`℞ lotem/rime-combo-jyutping`](https://github.com/lotem/rime-combo-jyutping)

## 安裝

使用 [東風破 /plum/](https://github.com/rime/plum) 安裝：

```sh
rime install combo-pinyin --frontend auto
```

安裝後按需將方案加入方案列表並重新部署。更多用法，請參閱 [東風破](https://github.com/rime/plum)、[配方文檔](https://github.com/rime/home/wiki/Recipes)。更多配方見 [rime.im/recipes](https://rime.im/recipes/)。

若要使用帶聲調輔碼的方案，可選配

  - [地球拼音](https://github.com/rime/rime-terra-pinyin) ℞ **`terra-pinyin`**

## 授權條款

見 [LICENSE](LICENSE)
