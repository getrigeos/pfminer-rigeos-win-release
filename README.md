# pfminer-rigeos-win

RigeOS miner package for Windows that wraps the official [Pearl Fortune miner](https://github.com/pearlfortune/pearl-miner) (pfminer) with RigeOS R-scripts. RigeOS Win Client flight sheets for PEARL (PRL), Quantus (QUAN / QTC), and Tenrai (TRAI) point to the ZIP files published here.

- Each package is built from the latest official `miner-windows-vX.Y.Z.zip`; `miner.exe` is unmodified, and `release.json` records the SHA-256 of the upstream ZIP and of `miner.exe`.
- The R-scripts (`R-config.wsf`, `R-run.wsf`, `R-stats.wsf`) and `rigeos-miner.json` at the ZIP root are the compatibility layer: RigeOS Win Client starts the miner and reads hashrate and shares only through them.
- Supports PEARL (`--algorithm pearlhash`), Quantus (`--algorithm quantus`, including PF Pool `stratum+ssl-login://quantus.pearlfortune.org:7000`, InnovPool `stratum+ssl://fast-hk1.innovpool.com:23543`, and Kryptex `stratum+ssl://qtc.kryptex.network:8049`), and Tenrai (`--algorithm tenrai`, InnovPool `stratum+ssl://fast-hk1.innovpool.com:24243`), multi-server failover (repeated `--proxy`), SOCKS5 proxy via extra arguments (`--socks5`), worker name and GPU selection; overclocking is off by default.
- No wallet, pool account or launcher BAT is included.
- Business parameters stay visible in the flight sheet: if the extra arguments already contain a parameter that R-config would generate (`--algorithm`/`--algo`/`-a`, `--proxy`, `--address`/`--miningaddr`, `--worker`, `--gpu-devices`), R-config does not generate that group again; `runtime.json` lists these groups in `business_args`. `reserved_args` only blocks client wiring, overclocking and info-only parameters. pfminer has no pool password parameter.

## Use

Pick a built-in PEARL, QUAN, or TRAI flight sheet in RigeOS Win Client and enter your wallet address, or paste a JSON file from [rigeos-win-flysheet](https://github.com/getrigeos/rigeos-win-client/tree/main/rigeos-win-flysheet) with "Import flight sheet".

## Build and verify

```
python pack.py --client <rigeos-win-client checkout> --output dist --upstream miner-windows-vX.Y.Z.zip
python pack.py --verify pfminer-rigeos-win-<version>.zip
```

`"gate": "pass"` means the package holds the unmodified upstream miner, the three R-scripts and a matching `rigeos-miner.json`.

---

## 中文说明

用 RigeOS R-脚本包装 [Pearl Fortune 官方矿工](https://github.com/pearlfortune/pearl-miner)（pfminer）的 Windows 矿工包。RigeOS Win Client 的 PEARL（PRL）、Quantus（QUAN / QTC）与 Tenrai（TRAI）飞行表指向这里发布的 ZIP。

- 每个包都基于官方最新的 `miner-windows-vX.Y.Z.zip` 制作，`miner.exe` 未作修改；`release.json` 记录上游 ZIP 和 `miner.exe` 的 SHA-256。
- 包根目录的 R-脚本（`R-config.wsf`、`R-run.wsf`、`R-stats.wsf`）和 `rigeos-miner.json` 是兼容层：RigeOS Win Client 只通过它们启动矿工、读取算力和份额。
- 支持 PEARL（`--algorithm pearlhash`）、Quantus（`--algorithm quantus`，含 PF 池免费 `stratum+ssl-login://quantus.pearlfortune.org:7000`、InnovPool `stratum+ssl://fast-hk1.innovpool.com:23543` 与 Kryptex `stratum+ssl://qtc.kryptex.network:8049`）与 Tenrai（`--algorithm tenrai`，InnovPool `stratum+ssl://fast-hk1.innovpool.com:24243`）、多服务器有序切换（重复 `--proxy`）、附加参数透传 SOCKS5 代理（`--socks5`）、Worker 名称和显卡选择；超频默认不启用。
- 包内不含钱包、矿池账户或启动 BAT。
- 业务参数一律在飞行表里体现：额外参数里已经写了 R-config 会生成的参数（`--algorithm`/`--algo`/`-a`、`--proxy`、`--address`/`--miningaddr`、`--worker`、`--gpu-devices`），R-config 就不再生成该组；这些分组列在 `runtime.json` 的 `business_args`。`reserved_args` 只拦客户端技术接线、超频和只打印信息的参数。pfminer 没有矿池口令参数。

### 使用

在 RigeOS Win Client 中选择内置的 PEARL / QUAN / TRAI 飞行表并填写钱包地址，或者把 [rigeos-win-flysheet](https://github.com/getrigeos/rigeos-win-client/tree/main/rigeos-win-flysheet) 中的 JSON 用“导入飞行表”粘贴。

### 打包与校验

```
python pack.py --client <rigeos-win-client 检出目录> --output dist --upstream miner-windows-vX.Y.Z.zip
python pack.py --verify pfminer-rigeos-win-<版本>.zip
```

输出 `"gate": "pass"` 表示包内是未修改的上游矿工、三个 R-脚本和匹配的 `rigeos-miner.json`。
