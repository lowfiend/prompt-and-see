# behaviors/config.md 格式

`/setup-prompt-and-see` 輸出的固定樣板。**標題一律齊全**——沒設定的寫「未設定」，不准省略標題；下游 skill 按標題讀取，格式穩定它們才好讀。

「未設定」的意思是照讀它的那支 skill 自己的預設做法。預設做法只寫在那支 skill 裡，這裡不重抄。

標題底下是寫給人和 agent 看的文字，不是代碼：專案的做法用自己的話寫清楚即可。

MVP 不是設定項：固定住 `behaviors/mvp/`，入口固定是 `behaviors/mvp/index.html`。設計參考也不是：選填、固定住 `behaviors/design/`，入口固定是 `behaviors/design/design.md`。

## 設定檔的位置（固定，不可配置）

設定檔**永遠住在 `behaviors/config.md`**；「場景資料夾」欄位可以指向其他位置（如 `.spec/`），但設定檔本身不搬家。沒有這個檔＝未 setup。

```markdown
# prompt-and-see 設定

> 由 /setup-prompt-and-see 生成與更新。手改可以，標題結構勿動。

## 場景資料夾
behaviors/

## 場景語言
zh-TW

## 參考來源
未設定

## 收尾檢核
未設定
```

「參考來源」有設定時，寫三件事：來源各自在哪；讀到的行為要先寫成場景、可以直接照著做、還是每次再決定；來源不只一個時哪個優先。
