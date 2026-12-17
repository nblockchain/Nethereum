# Nethereum

Please note, this is a FORK of Nethereum, just built as a simplification of its version 3, combining all (most) libs into one (.NETStandard2.0) with Mono compatibility.

DO NOT USE IN PRODUCTION; this project is discontinued and won't likely receive any updates. Use [upstream Nethereum](https://github.com/Nethereum/nethereum) instead.

## Project dependency map

This map shows selected projects and omits tests and testing infrastructure. An arrow **A → B** means A declares a direct MSBuild `ProjectReference` to B. Labels omit the common `Nethereum.` prefix. NuGet packages, assembly references and linked source files are not edges.

### Core libraries, wallet and contract APIs

```mermaid
flowchart LR
    HdWallet & StandardTokenEIP20 & Uport --> Web3
    ENS --> ABI & Contracts & Hex & RPC & Util & Web3
    Web3 --> ABI & Accounts & Contracts & Hex & KeyStore & RPC & Signer & Util
    Contracts --> ABI & Hex & RPC
    Accounts --> KeyStore & RPC & Signer & Util
    RPC --> Hex & Util
    ABI --> Hex & Util
    Signer --> Hex & RLP & Util
    Util --> Hex & RLP
    KeyStore --> Hex
    RLP --> Hex
    EVM --> Hex
```

<details>
<summary>Code generators</summary>

```mermaid
flowchart LR
    ConsoleApp["Generator.Console"] --> Net["Generators.Net"] & Generators
    Net --> Generators
    PBNet["Generators.ProtocolBuffers.Net"] & PB["Generators.ProtocolBuffers"] --> Generators
    UI["Generators.Desktop.UI"] & Mac["Generators.Desktop.XamMac"] --> Desktop["Generators.Desktop"]
    Desktop --> Core["Generators.Desktop.Core"] & Net
    Core --> Net
```

</details>
