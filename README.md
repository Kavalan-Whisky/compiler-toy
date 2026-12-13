# 編譯器玩具 — KavScript

自創小語言 KavScript 的編譯管線教學站：Lexer（tokens 表）→ 遞迴下降 Parser → AST 樹狀檢視 → 樹狀直譯器執行，並由 AST 產生等價 JavaScript 對照。語言支援變數、算術/比較/邏輯、if/else、while、函式（遞迴與閉包）、字串、陣列與 len/push/abs/floor 內建函式；錯誤訊息含行列位置。範例：費氏數列、FizzBuzz、質數篩、階乘與閉包。

單一 `index.html`，無外部相依，可離線開啟。實際執行為直譯器，產生的 JS 僅供對照、不會被 eval。
