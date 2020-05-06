- ## 如何在 shell script 中，以 JSON 結構化輸出？
  ```bash
  $ echo '{"profile": {"name": "TJ", "birth": {"year": 2000, "month": 4}}}'
  {"profile": {"name": "TJ", "birth": {"year": 2000, "month": 4}}}
  ```
  使用 ```python -m json.tool```
  ```bash
  $ echo '{"profile": {"name": "TJ", "birth": {"year": 2000, "month": 4}}}' | python -m json.tool
  {
      "profile": {
          "birth": {
              "month": 4,
              "year": 2000
          },
          "name": "TJ"
      }
  }
  ```
  