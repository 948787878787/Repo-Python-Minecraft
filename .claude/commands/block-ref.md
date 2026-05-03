列出 Minecraft Pi Edition 常用方塊 ID 對照表，並搜尋此專案中所有用到的方塊 ID，標示每個 ID 出現在哪些檔案。

```bash
grep -rn "setBlock\|setBlocks" . --include="*.py" | grep -oP '\d+(?=\))' | sort -n | uniq -c | sort -rn
```

輸出格式：
1. 專案使用的 ID 頻率排行
2. 完整 mcpi 常用 ID 速查表（0–255 常見值）
