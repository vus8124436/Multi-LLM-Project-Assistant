# CLAUDE.md — Multi-LLM Project Assistant

## Project Overview

Windows Desktop Application (WPF + C# + .NET 8) ที่ทำหน้าที่เป็น Project Assistant
เชื่อมต่อ LLM อย่างน้อย 2 ตัว (ChatGPT + Gemini) ผ่าน **direct HTTP REST** เท่านั้น — ห้ามใช้ vendor SDK

เป็นงานกลุ่ม NIT6150 Advanced Project, Victoria University
Supervisor: Dr. Alex (Wenjie) Ye

## Team & Roles

| Member | Role | Project/Namespace |
|--------|------|-------------------|
| Ali Raza | Team Leader & UI Developer | MultiLLMProjectAssistant.UI (WPF) |
| Cheng You Leong | Backend & LLM Connector | MultiLLMProjectAssistant.Connectors |
| **Pong (Pongporn Takham)** | **File & Storage Developer** | **MultiLLMProjectAssistant.Core** |
| Kushal Dahal | Memory & QA Developer | MultiLLMProjectAssistant.Tests |

## Pong's Modules (This Developer)

Pong รับผิดชอบ **Storage Layer** ทั้งหมด ใน namespace `MultiLLMProjectAssistant.Core`:

### Services ที่ต้องสร้าง
- **ProjectService** — สร้าง/เปิด/ปิดโปรเจกต์, สร้าง folder hierarchy
- **EncryptionService** — DPAPI (Windows) + AES-256-CBC fallback (macOS/Linux)
- **FileStoreService** — import ไฟล์, SHA-256 hash, metadata indexing (files/index.json)
- **FileEmbedder** — ดึงเนื้อหาไฟล์แนบเข้า JSON request (content/summary mode)
- **RedactionFilter** — ลบ API key patterns ออกจาก log/export ด้วย Regex
- **AppLogger** — structured logging ลง logs/app.log (ใช้ RedactionFilter)
- **KeyStore** — อ่าน/เขียน keys.enc (ใช้ EncryptionService)
- **TraceService** — REQ-xxx_trace.json บันทึก referenced files + injected memory
- **ExportService** — export sanitised artefacts

### Interfaces ที่ต้อง define (Stage 0 — Day 1)
- `IProjectService` — CreateProject, OpenProject, CloseProject, ListProjects, DeleteProject
- `IFileStore` — ImportFile, GetFileList, GetFileContent, GetFileById, DeleteFile
- `IEncryptionService` — Encrypt, Decrypt

## Platform Constraint ⚠️

Pong พัฒนาบน **macOS** — ใช้ VS Code + C# Dev Kit (ไม่ใช่ Visual Studio)
- ❌ ห้ามใช้ DPAPI-only code — ต้องมี AES-256 fallback เสมอ
- ❌ ห้าม build WPF project บน macOS — build เฉพาะ Core + Tests
- ✅ ใช้ `dotnet build MultiLLMProjectAssistant.Core` แทน build ทั้ง solution

## Solution Structure

```
MultiLLMProjectAssistant.UI.slnx              ← Solution file
├── src/MultiLLMProjectAssistant.UI/           ← WPF UI (Ali) — ไม่ build บน macOS
├── src/MultiLLMProjectAssistant.Core/         ← Storage & Services (Pong) ← งานหลัก
│   ├── Interfaces/
│   │   ├── IProjectService.cs
│   │   ├── IFileStore.cs
│   │   └── IEncryptionService.cs
│   ├── Models/
│   │   ├── ProjectInfo.cs
│   │   ├── FileMetadata.cs
│   │   └── MemoryNote.cs
│   └── Services/
│       ├── ProjectService.cs
│       ├── EncryptionService.cs
│       ├── FileStoreService.cs
│       ├── FileEmbedder.cs
│       ├── RedactionFilter.cs
│       ├── AppLogger.cs
│       ├── KeyStore.cs
│       ├── TraceService.cs
│       └── ExportService.cs
├── src/MultiLLMProjectAssistant.Connectors/   ← LLM HTTP clients (Cheng)
└── tests/MultiLLMProjectAssistant.Tests/      ← xUnit + Moq (Kushal)
```

## Project Workspace Structure (Runtime — folder-based storage)

แต่ละโปรเจกต์ที่ user สร้างจะมีโครงสร้าง:

```
ProjectData/
  {ProjectKey}/
    project.json           ← ProjectInfo: name, key, created, providers
    keys.enc               ← API keys encrypted (binary, never plain text)
    files/
      index.json           ← List<FileMetadata>
      F001_spec.md         ← imported files
      F002_source.cs
    memory/
      items.json           ← List<MemoryNote> (Kushal's module reads this)
    requests/
      REQ-001_request.json
      REQ-001_response_raw.json
      REQ-001_response_normalised.json
      REQ-001_trace.json   ← { referencedFiles, injectedMemoryIds }
    logs/
      app.log              ← structured log (secrets redacted)
```

## Build & Test Commands

```bash
# Build เฉพาะ Core (ทำได้บน macOS)
dotnet build src/MultiLLMProjectAssistant.Core

# Run tests
dotnet test tests/MultiLLMProjectAssistant.Tests

# Build ทั้ง solution (เฉพาะ Windows)
dotnet build MultiLLMProjectAssistant.UI.slnx
```

## Code Conventions

- **Target Framework:** net8.0 (Core/Tests), net8.0-windows (UI only)
- **Nullable:** enable
- **ImplicitUsings:** enable
- **JSON:** System.Text.Json (ไม่ใช่ Newtonsoft)
- **Hashing:** SHA-256 (❌ ห้ามใช้ MD5)
- **Encryption:** AES-256-CBC + PBKDF2 (Rfc2898DeriveBytes, 100,000 iterations)
- **Testing:** xUnit + Moq
- **Naming:** PascalCase for public, camelCase for private, suffix `Async` for async methods
- **Async:** ใช้ async/await ทุก I/O operation

## Security Rules ⚠️

กฎเหล่านี้สำคัญมาก — อาจารย์จะตรวจ:

1. **API keys ห้ามอยู่ใน:** source code, log files, request JSON, Git history, UI screenshots
2. **keys.enc** ต้องเป็น binary encrypted — ตรวจด้วย hex editor ต้องไม่เห็น plain text
3. **RedactionFilter.Redact()** ต้องเรียกก่อนเขียน log ทุกครั้ง และก่อนบันทึก request JSON
4. **Regex patterns สำหรับ redaction:**
   - OpenAI: `sk-[a-zA-Z0-9_-]{20,}` → `[REDACTED]`
   - Gemini: `AIza[a-zA-Z0-9_-]{35}` → `[REDACTED]`
   - Grok: `xai-[a-zA-Z0-9_-]{20,}` → `[REDACTED]`
   - Bearer: `Bearer\s+[A-Za-z0-9_-]{20,}` → `[REDACTED]`
5. **.gitignore** ต้องมี: `*.enc`, `ProjectData/`, `logs/`
6. **UI masking:** แสดง key เป็น `••••••••XXXX` (last 4 chars only)

## Git Workflow

- Branch จาก `develop`: `feature/pong-{task-name}`
- PR ต้องมีคนรีวิวอย่างน้อย 1 คน
- Commit message: `feat:`, `fix:`, `refactor:`, `test:`, `docs:`
- ห้าม commit secrets (มี pre-commit hook ตรวจ)

## Dependencies (Pong's modules)

Core project ไม่ควรมี dependency นอกจาก:
- System.Text.Json (built-in)
- System.Security.Cryptography (built-in)
- ไม่ต้อง install NuGet packages เพิ่ม

## WBS Task Order (Pong — 14 tasks)

ทำตามลำดับนี้ (dependency chain):

```
0.2 Define Interfaces
 ├→ 1.8 ProjectService
 │   ├→ 1.9 Folder hierarchy
 │   └→ 1.11 AppLogger
 ├→ 1.10 EncryptionService
 │   ├→ 2.6 RedactionFilter
 │   └→ 2.7 KeyStore (keys.enc)
 │
 ├→ 3.1 FileStore (import, SHA-256, metadata)
 │   ├→ 3.2 File embedding strategy
 │   │   └→ 3.3 Per-request traceability
 │   │
 ├→ 4.7 Storage layer polish
 │   └→ 4.8 ExportService
 │
 └→ 5.6 Storage architecture docs
    5.7 Security & privacy docs
```

## Common Prompts for Claude Code

เวลาสั่ง Claude Code ให้ทำงาน อ้างอิงไฟล์นี้:

```
# สร้าง service ใหม่
"สร้าง ProjectService.cs ตาม IProjectService interface ใน Core project"

# เขียน test
"เขียน xUnit test สำหรับ EncryptionService ครอบคลุม encrypt/decrypt round-trip"

# แก้ bug
"dotnet build แล้วเจอ error: [วาง error] ช่วยแก้ให้หน่อย"

# ตรวจ security
"scan ทุกไฟล์ใน Core project หา hardcoded secrets หรือ plain text API key"
```

## Reference Documents

- Project Brief: `Project_guides/NIT6150_Group_Project_Brief_Multi-LLM_Windows_Desktop .docx`
- Design Report: `Project_guides/System analysis and Design Report.pdf`
- WBS: `NIT6150_Production_Plan_WBS.docx`
- JSON Schema: ดู Appendix A ใน Project Brief
