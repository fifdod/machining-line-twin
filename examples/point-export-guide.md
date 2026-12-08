# 从设备导出记录生成三维回放

在工程的 `frontend` 目录运行。工具只读取本地文件。`point-export-map.example.json` 与 `point-export-raw.example.jsonl` 使用虚构点名和模拟读数。`point-export-replay.example.json` 是该示例转换后的网页回放包。

```powershell
node scripts/convert-point-export.mjs public/examples/point-export-map.example.json public/examples/point-export-raw.example.jsonl replay.json
node scripts/convert-point-export.mjs --template my-point-map.json
```

在网页的记录导入入口选择 `replay.json`。本例中，夹具工件号为 `0007`，X 从原始半径 54 mm 转为直径 108 mm。第 2 秒模拟进给保持，Z 保持在 0 mm，主轴仍有 5000 r/min 的有效反馈；第 3 秒主轴点质量变坏，第 4 秒收到明确的 0 r/min。已有输出文件不会被覆盖。

## 准备设备记录

车床的 Vc、f、ap 是工艺设定，按[车床三要素约定](./machine-feedback-guide.md)绑定逻辑点。实际转速与刀尖位置独立映射；导出中同时具备这两类点位时，网页保留各自的来源和质量。

1. `--template` 生成当前网页支持的所有设备与点位。复制到现场私有目录，移除没有采集的项。`alias` 是输入记录使用的非空唯一点名；也可以在 `address` 填现场实际地址，通过地址匹配。只使用导出别名时地址可以留空。一个原始点只对应一个目标字段。点表由设备方核实后，真实采集用的独立点表和采集文件都标 `recorded`。示例文件保留 `simulated`。
2. 数值按 `原始值 × scale × direction + offset` 换算为目标值。`scale` 为正数，`direction` 为 `1` 或 `-1`，`offset` 使用目标单位。`rawUnit` 用于记录原始单位，实际换算由这三个数决定。确认坐标系、零点、轴正向与 X 半径／直径制，再填写参数。布尔值通过 `trueValue`、`falseValue` 精确匹配，数字 `1` 和字符串 `"1"` 各自独立。工件标识应为字符串，以保留前导零。只配置反馈信号；单个限位未触发不能确认对端到位。
3. 普通 JSON 输入为 `{"schema":"machine-point-export/v1","source":"recorded","rows":[...]}`。也支持一行一个 JSON 对象的 JSONL，首行填写 `schema` 和 `source`，后续每行填写 `alias` 或 `address`、`sourceTime`、`quality` 和 `value`。`sourceTime` 使用 Unix 毫秒或带时区的 ISO 时间；`quality` 取 `good`、`uncertain`、`bad` 或 `unknown`。未取到读数时可写非 `good` 质量和 `null`，不能用零代替缺测。
4. 完成映射后用同一条命令转换，第三个参数选择新的本地输出文件。工具会核对全部点位、规范化时间、合并同一时刻同质量的数据并剔除完全重复的点。同点同时的不同读数、未识别质量、未映射点名或不一致的来源会使转换失败。输出仅保留规范设备编号、逻辑字段和读数，原始地址及别名保留在本地对照表中；含真实设备数据和工件编号的文件应保存在现场授权目录。
