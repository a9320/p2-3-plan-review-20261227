# CHUNKS_MANIFEST · givegpt.rar · base64 分块（10 块）

**目标文件**：`givegpt.rar`，58336 字节，SHA-256 `e80df864b1e2041ba8a1818b54ce5838650ffefa720626ee9d5466ba167f6fb9`。
**拼法**：按 part01 → part10 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 77784 个字符的 base64 串；`base64.b64decode(...)` 后应为 58336 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `83077feddfa87e15a40085ee6bba5696b296279a4358a92f78002dc17e41a42d` | 6000 | `0d89c2509a2897dbf3bc50ffabd23ef7e78e9a5fcd590d9ef2f8910c905b8de7` |
| `part02.txt` | 8000 | `497c7e0f3cacbc9c3c10906f6aafea944d405e75fa9583f774c5014cb29c2cc6` | 6000 | `7e90602651d29da83ea28210200871019ce41cdaa91740d9cf97aaf2f70d3809` |
| `part03.txt` | 8000 | `e74ad3ed90b40625aa193180efaa71205e05c953d7c810ad1ba33f46af31491f` | 6000 | `2d1accf3df088c741c0b774634a843860ad5cb6f85fb5fea062426e6cbfc61da` |
| `part04.txt` | 8000 | `522029d4e371c9119a34f3dfae981ee62ff9684dfac5bbfe27751da6e2a59443` | 6000 | `90bb82bc4cfd7172883ce9eed98edc7593fcf58bc49c628fe57fb1a29261d918` |
| `part05.txt` | 8000 | `7cb277f7507c6928bb3d664e195dbb3f712e5a8b2e7bb1bb9f1050c8bea244a0` | 6000 | `6e481abedb9191b770d4937462c2b8b621090bdbb5e28141a1d280a29d2e770c` |
| `part06.txt` | 8000 | `9f1ce504473ce97b6f6cf5981ded01bfc998e2a610130d7656b74aa439709c9d` | 6000 | `3b230f351c6b833efd039a8c4524018ebeb003ff32f8e4b3d64b4dad86815b1c` |
| `part07.txt` | 8000 | `ccf768ba134970008c8eb190903aae8c6b4830b2ffeb2f41014c76c380e378cf` | 6000 | `6e914cb025633cb6b245bd0e4f44235b7a41b86b6c4645aa52c18ba3c41e89a7` |
| `part08.txt` | 8000 | `46b2cc704fcf1fcd361b35cae93e4b98d63a21475a5bb876b3849c914e3e5120` | 6000 | `7c76652b3c18cde71ee2fb7939de329dc37a9e46230d164c42b3f5ef853ddd3a` |
| `part09.txt` | 8000 | `66eb04700f82f6df46ebc9da3598d9c96cf2b3981a704f0e4e4a90f232857e54` | 6000 | `6ab299820a2e6eb31f77ea8e0ac83deb594aec3eba299d36c6d26392aa6de0ac` |
| `part10.txt` | 5784 | `08e064f14d105a46f3a17bd0cbf9f4ea7b0dc862f6c4c71996f9c9741e480e19` | 4336 | `87fd064f3fa1050a343344d68a5a1385b76fde15a4c3ce0cb3551405a3934b39` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "83077feddfa87e15a40085ee6bba5696b296279a4358a92f78002dc17e41a42d", "decoded_bytes": 6000, "decoded_sha256": "0d89c2509a2897dbf3bc50ffabd23ef7e78e9a5fcd590d9ef2f8910c905b8de7"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "497c7e0f3cacbc9c3c10906f6aafea944d405e75fa9583f774c5014cb29c2cc6", "decoded_bytes": 6000, "decoded_sha256": "7e90602651d29da83ea28210200871019ce41cdaa91740d9cf97aaf2f70d3809"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "e74ad3ed90b40625aa193180efaa71205e05c953d7c810ad1ba33f46af31491f", "decoded_bytes": 6000, "decoded_sha256": "2d1accf3df088c741c0b774634a843860ad5cb6f85fb5fea062426e6cbfc61da"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "522029d4e371c9119a34f3dfae981ee62ff9684dfac5bbfe27751da6e2a59443", "decoded_bytes": 6000, "decoded_sha256": "90bb82bc4cfd7172883ce9eed98edc7593fcf58bc49c628fe57fb1a29261d918"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "7cb277f7507c6928bb3d664e195dbb3f712e5a8b2e7bb1bb9f1050c8bea244a0", "decoded_bytes": 6000, "decoded_sha256": "6e481abedb9191b770d4937462c2b8b621090bdbb5e28141a1d280a29d2e770c"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "9f1ce504473ce97b6f6cf5981ded01bfc998e2a610130d7656b74aa439709c9d", "decoded_bytes": 6000, "decoded_sha256": "3b230f351c6b833efd039a8c4524018ebeb003ff32f8e4b3d64b4dad86815b1c"}, {"part": "part07.txt", "chars": 8000, "text_sha256": "ccf768ba134970008c8eb190903aae8c6b4830b2ffeb2f41014c76c380e378cf", "decoded_bytes": 6000, "decoded_sha256": "6e914cb025633cb6b245bd0e4f44235b7a41b86b6c4645aa52c18ba3c41e89a7"}, {"part": "part08.txt", "chars": 8000, "text_sha256": "46b2cc704fcf1fcd361b35cae93e4b98d63a21475a5bb876b3849c914e3e5120", "decoded_bytes": 6000, "decoded_sha256": "7c76652b3c18cde71ee2fb7939de329dc37a9e46230d164c42b3f5ef853ddd3a"}, {"part": "part09.txt", "chars": 8000, "text_sha256": "66eb04700f82f6df46ebc9da3598d9c96cf2b3981a704f0e4e4a90f232857e54", "decoded_bytes": 6000, "decoded_sha256": "6ab299820a2e6eb31f77ea8e0ac83deb594aec3eba299d36c6d26392aa6de0ac"}, {"part": "part10.txt", "chars": 5784, "text_sha256": "08e064f14d105a46f3a17bd0cbf9f4ea7b0dc862f6c4c71996f9c9741e480e19", "decoded_bytes": 4336, "decoded_sha256": "87fd064f3fa1050a343344d68a5a1385b76fde15a4c3ce0cb3551405a3934b39"}]
```

