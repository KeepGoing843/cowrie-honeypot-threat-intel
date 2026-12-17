# Cowrie Honeypot Threat Intelligence
Threat Intelligence analysis based on Cowrie honeypot logs: tracking SSH/Telnet attack behaviors, staging infrastructure, IOC enrichment, and MITRE ATT&amp;CK mapping. （基於 Cowrie 蜜罐日誌之威脅情報分析：追蹤 SSH/Telnet 攻擊行為、惡意跳板基礎設施、IOC 情資關聯與 MITRE ATT&amp;CK 映射。）
## Overview
本專案透過自建之 Cowrie 互動式蜜罐），收集並分析真實網路環境中的 SSH/Telnet 惡意攻擊流量。研究重點聚焦於攻擊者行為模式、惡意跳板基礎設施追蹤、第二階段惡意軟體（Payload）下載機制，並將分析結果映射至 MITRE ATT&CK 框架，產出具備可執行性（Actionable）的威脅情報報告與防禦建議。
以下為完整圖文分析報告:
https://hackmd.io/@happycolorfulcake/Hk2PyMgeme
## Tool & Techniques
- 誘捕與收集：Cowrie Honeypot (SSH / Telnet)
- 情資關連與分析:VirusTotal, Python
- 威脅框架與標準：MITRE ATT&CK Mapping, IOC 去識別化與 Defang 處理
