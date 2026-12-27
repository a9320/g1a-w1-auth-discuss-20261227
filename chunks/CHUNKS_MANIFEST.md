# CHUNKS_MANIFEST · givegpt.rar · base64 分块（6 块）

**目标文件**：`givegpt.rar`，33763 字节，SHA-256 `8bf94859cbd969f48b256e5be1df9f932eff963e5faedd386fa696d4c60697d8`。
**拼法**：按 part01 → part06 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 45020 个字符的 base64 串；`base64.b64decode(...)` 后应为 33763 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `537874c3a335ddafac89c9262bff34df74bac4514ab10521b960f13e590f3e39` | 6000 | `899291b3875969a8e69b571009129d4d28504e882c5c5ee5c40bf3dfdbd3507d` |
| `part02.txt` | 8000 | `47853656b9b2c4370cd7b0b6f65683293f8a269cc6a9be8233c08522a3a7e9e5` | 6000 | `fa9aa8a1f1327afcdf276c86d6797aa3d712a04bb97f2962acc8b529ee3b5155` |
| `part03.txt` | 8000 | `e46d6f8f96996463e3d56c4c4739cf77db34a50252a81fb2cebdafd5d3246fe5` | 6000 | `d9ab2c6724168c1e4c31f713282f02b9f4e213ed7d664da6b380590721b4c081` |
| `part04.txt` | 8000 | `83059b69c8a1500d91f85d7d4bf4e983d1c2afcca263dd84e0f7c0dfa67ed5dc` | 6000 | `6f00ae3b5dc3c24c1414462eb71e24258ca89bdcdd513fb70a126413f434d42e` |
| `part05.txt` | 8000 | `93dc9cbfb732a42ecc09a81c3811f00cfc34e6990343b25227033030a33168f5` | 6000 | `239fb2635fd424693b6fb6e1eb7f241b92b4797d720143be620091d73742d27e` |
| `part06.txt` | 5020 | `50b134421527643464f8c7e838897f64097f9ec9863b58ef8f605a001b539026` | 3763 | `bcbf24687c91cc7079bce635bf2a80ba2409f5782a8d0902a76f7d3d54c910f8` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "537874c3a335ddafac89c9262bff34df74bac4514ab10521b960f13e590f3e39", "decoded_bytes": 6000, "decoded_sha256": "899291b3875969a8e69b571009129d4d28504e882c5c5ee5c40bf3dfdbd3507d"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "47853656b9b2c4370cd7b0b6f65683293f8a269cc6a9be8233c08522a3a7e9e5", "decoded_bytes": 6000, "decoded_sha256": "fa9aa8a1f1327afcdf276c86d6797aa3d712a04bb97f2962acc8b529ee3b5155"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "e46d6f8f96996463e3d56c4c4739cf77db34a50252a81fb2cebdafd5d3246fe5", "decoded_bytes": 6000, "decoded_sha256": "d9ab2c6724168c1e4c31f713282f02b9f4e213ed7d664da6b380590721b4c081"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "83059b69c8a1500d91f85d7d4bf4e983d1c2afcca263dd84e0f7c0dfa67ed5dc", "decoded_bytes": 6000, "decoded_sha256": "6f00ae3b5dc3c24c1414462eb71e24258ca89bdcdd513fb70a126413f434d42e"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "93dc9cbfb732a42ecc09a81c3811f00cfc34e6990343b25227033030a33168f5", "decoded_bytes": 6000, "decoded_sha256": "239fb2635fd424693b6fb6e1eb7f241b92b4797d720143be620091d73742d27e"}, {"part": "part06.txt", "chars": 5020, "text_sha256": "50b134421527643464f8c7e838897f64097f9ec9863b58ef8f605a001b539026", "decoded_bytes": 3763, "decoded_sha256": "bcbf24687c91cc7079bce635bf2a80ba2409f5782a8d0902a76f7d3d54c910f8"}]
```

