
# ETL 清洗程式

```python
import pandas as pd
import numpy as np

RANDOM_SEED = 42
np.random.seed(RANDOM_SEED)

# 讀取原始資料
df = pd.read_csv("credit-dirty.csv", dtype={"ID": "string"})

# 記錄處理前總列數
original_rows = len(df)
print("處理前總列數：", original_rows)

# 逐欄檢查資料
for col in df.columns:
    print(f"\n欄位：{col}")
    print("缺失數量：", df[col].isna().sum())
    print("資料型別：", df[col].dtype)
    print("唯一值數量：", df[col].nunique(dropna=True))
    print("不同值範例：", df[col].dropna().unique()[:10])

# 依照 decision_log.md 確認的清洗規則進行處理
# 原始資料尚未取得，目前不任意補值或排除資料列。

# 輸出前確認必要欄位
required_columns = [
    "ID", "AGE", "MARITAL_STATUS", "PAY_0",
    "BILL_AMT1", "default", "signup_at",
    "LEAK_FUTURE_DEFAULT"
]

print("\n必要欄位檢查：")
print(set(required_columns).issubset(df.columns))

# 清洗完成後才輸出
# df.to_csv("credit-clean.csv", index=False)

print("\n目前完成原始資料逐欄檢查程式，尚未完成清洗。")
```
