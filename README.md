# PbdJsonTool

PBD ⇄ JSON 转换工具，提供命令行版和拖拽版。

## 下载

请到 [Releases](https://github.com/shuxuejiaTCR/PbdJsonTool/releases) 下载：

- `v2.0.0`：拖拽版，包含 `PBD转JSON.exe` 和 `JSON转PBD.exe`
- `v1.0.0`：原始命令行版

## 命令行用法

```powershell
# PBD 转 JSON
.\PbdJsonTool.exe unpack .\ .\

# JSON 转 PBD
.\PbdJsonTool.exe pack .\ .\
```

## 拖拽版用法

把 `.pbd` 或 `.json` 文件/文件夹拖到对应 exe：

- `PBD转JSON.exe`：`.pbd` → `.json`
- `JSON转PBD.exe`：`.json` → `.pbd`

两个拖拽版 exe 需和 `PbdJsonTool.exe` 放在同一文件夹。

## 编译

```powershell
dotnet publish .\PbdJsonTool.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o .\publish
```
