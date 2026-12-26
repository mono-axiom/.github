# Security Policy

## 通報方式

如果你在 `mono-axiom` 組織下任何倉庫中發現安全性漏洞、潛在權杖外洩或危險的記憶體／解析問題，**請勿直接公開建立 Issue**。

請改用以下私密管道通報：

1. 前往受影響倉庫的 **Security → Report a vulnerability**（GitHub Private Vulnerability Reporting）提交私密報告。
2. 若該倉庫尚未啟用私密漏洞通報，請透過 GitHub 組織維護者聯絡管道私下告知漏洞摘要與重現步驟。

## 密鑰管理提醒

- 禁止將任何 Personal Access Token（PAT）、API 金鑰、私鑰或含憑證之環境檔提交至 Git 歷史紀錄。
- 若不慎外洩權杖，請立即至 GitHub 設定頁撤銷並重新簽發，同時通報維護者協助清理受影響分支與歷史紀錄。

## 回應原則

維護者將於收到報告後儘速確認收悉、評估影響範圍，並協調修補與公開時程。
