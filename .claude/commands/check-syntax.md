檢查專案內所有 Python 檔案的語法錯誤，列出有問題的檔案與錯誤位置，並提供修正建議。

```bash
find . -name "*.py" | sort | while read f; do
  python -m py_compile "$f" 2>&1 && echo "OK: $f" || echo "FAIL: $f"
done
```

對每個有語法錯誤的檔案，說明錯誤原因並列出修正方式。
