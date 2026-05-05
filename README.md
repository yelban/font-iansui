# font-iansui

芫荽（Iansui） 的 woff2 webfont，子集化後僅含 CJ（中日）字符（移除韓文以縮小檔案）。供 jsDelivr CDN 直接引用。

- **來源**：[ButTaiwan/iansui](https://github.com/ButTaiwan/iansui) `v1.020`
- **授權**：SIL Open Font License 1.1（見 `OFL.txt`）
- **建置**：fonttools `pyftsubset --flavor=woff2 --with-zopfli`、移除 Hangul codepoints

## 檔案

- `Iansui-Regular.woff2` (2.8M)

## CDN 用法

```css
@font-face {
  font-family: "Iansui";
  font-weight: 400;
  font-display: swap;
  src: url("https://cdn.jsdelivr.net/gh/yelban/font-iansui@v1.0.0/Iansui-Regular.woff2") format("woff2");
}```

## 字符範圍

**保留**：ASCII / Latin Extended / 一般標點 / 通用符號 / 平假名 / 片假名 / CJK 統一漢字（含 Ext A/B/C/D/E/F/I）/ CJK 相容字 / 全形半形（去韓文段）

**排除**：Hangul Jamo / Hangul Syllables（U+1100-11FF, U+3130-318F, U+A960-A97F, U+AC00-D7AF, U+D7B0-D7FF, U+FFA0-FFDC）

## 版本對應

| 此 repo tag | 對應上游版本 | 變更 |
|---|---|---|
| v1.0.0 | v1.020 | 初版 |
