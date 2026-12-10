# TIAP-Code-Tool

Ferramenta para **Siemens TIA Portal** (`.zap*` / `.ap*`) com extração/importação via **TIA Portal Openness (`tiap-export.exe`)** e fluxo **100% offline** no **VS Code / Antigravity IDE** para leitura, análise com IA, validação XSD e normalização de blocos antes do retorno ao TIA.

- **Autor:** F. Leitão
- **Versão:** `0.1.0` *(em desenvolvimento)*

---

## Pré-requisitos Conhecidos (Leia Antes de Usar)

1. **Extração e Importação (`tiap-export.exe`):**
   - Exige **Siemens TIA Portal** (ex.: V14–V20) instalado na máquina/VM onde o `tiap-export.exe` (x64, .NET Framework 4.6.1+, compatível com Windows 7 SP1 e Windows 10/11) for executado (roda em modo *headless*, sem abrir a interface gráfica do TIA).
   - O usuário Windows precisa pertencer ao grupo local **`Siemens TIA Openness`**.
   - Na primeira execução do `tiap-export.exe`, aceite o prompt de segurança do TIA Openness (*Yes to all*) para liberar o executável.
   - Blocos protegidos por **Know-How Protection** não são exportáveis via Openness sem desbloqueio prévio.
2. **Análise, Resumo LAD/FBD e Normalização XML (VS Code / Antigravity):**
   - Roda **100% offline em qualquer PC** (não precisa de TIA Portal instalado) sobre as pastas já extraídas (`01_Catalog/` e `02_exported/`).

---

## Como Usar

### 1. Baixar o Extrator (`tiap-export.exe`)
- Baixe a versão mais recente do **`tiap-export.exe`** (e o manual em PDF) na página de **GitHub Releases**:
  - https://github.com/feliperodolfo/TIAP-Code-Tool/releases
- **Uso direto na VM (duplo clique):** execute `tiap-export.exe`, selecione o arquivo `.zap*` ou `.ap*`, escolha os blocos e exporte para a pasta desejada.
- **Uso integrado no VS Code / Antigravity:** configure o caminho do executável em `tiapCodeTool.extractorPath` nas configurações da extensão.

### 2. Fluxo em 4 Pastas
1. **`01_Catalog/`**: `blocks_index.json`, `blocks_index.md`, `tags/*.csv` e `tiap-code-tool.log`.
2. **`02_exported/`**:
   - `SCL`, `AWL/STL`, `DB`, `UDT` em texto puro (`UTF-8`: `.scl`, `.awl`, `.db`, `.udt`).
   - `LAD`, `FBD`, `GRAPH` em **SimaticML (`.xml`)**.
3. **`03_XML_Summaries/`**: resumos legíveis em Markdown (`.md`) gerados a partir dos `.xml` para leitura humana e análise com IA.
4. **`04_to_tia/`**: arquivos editados de `02_exported/` já validados e normalizados (`ID`s, `UId`s, `<Parts>`/`<Wires>`, `<Interface>`) prontos para retorno ao TIA Portal.
