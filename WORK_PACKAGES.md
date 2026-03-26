# Work Packages — Pong (File & Storage Developer)
## Prompt-Based Plan สำหรับ Claude Code

> แต่ละ Work Package (WP) = 1 Chat Session ใน Claude Code
> ทำจบในตัวเอง → ตรวจสอบ → ส่ง output ให้ WP ถัดไป

---

## แผนผัง Dependency

```
WP-01  Foundation (สร้าง Core project + Models + Interfaces)
  │
  ├──→ WP-02  ProjectService + Folder Hierarchy
  │      │
  │      ├──→ WP-05  AppLogger
  │      │
  │      ├──→ WP-06  FileStoreService
  │      │      │
  │      │      └──→ WP-07  FileEmbedder + TraceService
  │      │
  │      └──(ใช้ folder path จาก ProjectService)
  │
  ├──→ WP-03  EncryptionService
  │      │
  │      └──→ WP-04  RedactionFilter + KeyStore
  │
  └──→ WP-08  ExportService + Storage Polish
         │
         └──→ WP-09  Integration Test + Final Verification
```

**ทำได้พร้อมกัน (parallel):**
- หลัง WP-01 เสร็จ → WP-02 กับ WP-03 ทำพร้อมกันได้
- หลัง WP-02 เสร็จ → WP-05 กับ WP-06 ทำพร้อมกันได้
- WP-04 ต้องรอ WP-03 เสร็จก่อน
- WP-07 ต้องรอ WP-06 เสร็จก่อน
- WP-08 ต้องรอ WP-02 ถึง WP-07 เสร็จทั้งหมด
- WP-09 ต้องรอ WP-08 เสร็จก่อน

---

## WP-01: Foundation — สร้าง Core Project + Models + Interfaces

### ข้อมูลเบื้องต้น
- **WBS:** 0.2, 0.6
- **ก่อนหน้า:** ไม่มี (เริ่มได้ทันที)
- **Output ที่ WP อื่นต้องใช้:** Core project (.csproj), Interfaces 3 ตัว, Models 3 ตัว

### Prompt สำหรับ Claude Code

```
อ่าน CLAUDE.md ก่อน แล้วทำงานต่อไปนี้:

=== WP-01: Foundation — สร้าง Core Project + Models + Interfaces ===

สถานะปัจจุบัน: repo มี MultiLLMProjectAssistant.UI.slnx กับ src/MultiLLMProjectAssistant.UI/ อยู่แล้ว
ต้องสร้าง Core project ใหม่เพิ่มเข้ามา

ขั้นตอนที่ 1 — สร้าง Core class library project:
- สร้าง src/MultiLLMProjectAssistant.Core/MultiLLMProjectAssistant.Core.csproj
  - TargetFramework: net8.0 (ไม่ใช่ net8.0-windows เพราะต้อง build บน macOS ได้)
  - Nullable: enable
  - ImplicitUsings: enable
- เพิ่ม Core project เข้า solution file (MultiLLMProjectAssistant.UI.slnx)
- สร้างโครงสร้างโฟลเดอร์: Interfaces/, Models/, Services/

ขั้นตอนที่ 2 — สร้าง Models (ใน Models/):

2a) ProjectInfo.cs:
- ProjectKey: string (GUID without dashes)
- ProjectName: string
- Description: string
- CreatedAt: DateTime
- LastOpenedAt: DateTime
- Providers: List<string> (เช่น ["chatgpt", "gemini"])
- ใช้ System.Text.Json serialization attributes

2b) FileMetadata.cs:
- FileId: string (format: "F001", "F002", ...)
- OriginalName: string
- FileType: string (extension เช่น ".cs", ".md")
- FileSizeBytes: long
- Sha256Hash: string
- ImportedAt: DateTime
- IsAttached: bool (ถูกเลือกแนบใน request หรือไม่)

2c) MemoryNote.cs:
- Id: string (format: "MEM-001", "MEM-002", ...)
- Title: string
- Content: string
- Tags: List<string>
- CreatedAt: DateTime
- UpdatedAt: DateTime

2d) TraceRecord.cs:
- RequestId: string
- ReferencedFileIds: List<string>
- InjectedMemoryIds: List<string>
- Timestamp: DateTime

2e) LogEntry.cs:
- Timestamp: DateTime
- Level: string (INFO, WARN, ERROR)
- RequestId: string? (nullable)
- Provider: string?
- StatusCode: int?
- Message: string

ขั้นตอนที่ 3 — สร้าง Interfaces (ใน Interfaces/):

3a) IProjectService.cs:
- CreateProject(projectName: string, description: string) → ProjectInfo
- OpenProject(projectKey: string) → ProjectInfo
- CloseProject(projectKey: string) → void
- ListProjects() → List<ProjectInfo>
- DeleteProject(projectKey: string) → bool
- GetProjectPath(projectKey: string) → string

3b) IFileStore.cs:
- ImportFileAsync(projectKey: string, sourceFilePath: string) → Task<FileMetadata>
- GetFileList(projectKey: string) → List<FileMetadata>
- GetFileContent(projectKey: string, fileId: string) → string
- GetFileById(projectKey: string, fileId: string) → FileMetadata?
- DeleteFile(projectKey: string, fileId: string) → bool

3c) IEncryptionService.cs:
- Encrypt(plainText: string) → byte[]
- Decrypt(cipherData: byte[]) → string

3d) IKeyStore.cs:
- SaveKey(projectKey: string, provider: string, apiKey: string) → void
- GetKey(projectKey: string, provider: string) → string?
- DeleteKey(projectKey: string, provider: string) → bool
- ListProviders(projectKey: string) → List<string>

3e) IAppLogger.cs:
- Log(level: string, message: string, requestId: string? = null) → void
- LogRequest(requestId: string, provider: string, statusCode: int) → void

ขั้นตอนที่ 4 — ตรวจสอบ:
- รัน: dotnet build src/MultiLLMProjectAssistant.Core
- ต้อง build ผ่านไม่มี error ไม่มี warning
- ตรวจว่า namespace ทุกไฟล์ถูกต้อง (MultiLLMProjectAssistant.Core.Models, .Interfaces, .Services)

ขั้นตอนที่ 5 — สร้าง .gitignore (ถ้ายังไม่มี):
เพิ่ม rules: bin/, obj/, .vs/, *.enc, ProjectData/, logs/, *.user, .DS_Store
```

### เกณฑ์ผ่าน (Done Criteria)
- [ ] `dotnet build src/MultiLLMProjectAssistant.Core` ผ่านไม่มี error
- [ ] มี 5 Models, 5 Interfaces
- [ ] Core project อยู่ใน solution
- [ ] .gitignore ครบ

---

## WP-02: ProjectService + Folder Hierarchy

### ข้อมูลเบื้องต้น
- **WBS:** 1.8, 1.9
- **ก่อนหน้า:** WP-01 (ต้องมี IProjectService + ProjectInfo + Core project)
- **Output ที่ WP อื่นต้องใช้:** ProjectService.cs ที่สร้าง folder structure ได้จริง

### Prompt สำหรับ Claude Code

```
อ่าน CLAUDE.md ก่อน แล้วทำงานต่อไปนี้:

=== WP-02: ProjectService + Folder Hierarchy ===

สถานะปัจจุบัน: Core project มี IProjectService interface และ ProjectInfo model อยู่แล้ว
(ถ้ายังไม่มีให้แจ้ง — ต้องทำ WP-01 ก่อน)

สร้าง src/MultiLLMProjectAssistant.Core/Services/ProjectService.cs ที่ implement IProjectService:

1. CreateProject(projectName, description):
   - สร้าง ProjectKey จาก Guid.NewGuid().ToString("N") (32 chars, no dashes)
   - สร้างโครงสร้างโฟลเดอร์:
     {BasePath}/{ProjectKey}/
       project.json         ← serialize ProjectInfo
       keys.enc             ← empty file (placeholder)
       files/
         index.json          ← "[]"
       memory/
         items.json           ← "[]"
       requests/
       logs/
   - BasePath default = Path.Combine(Environment.GetFolderPath(
       Environment.SpecialFolder.LocalApplicationData),
       "MultiLLMProjectAssistant", "ProjectData")
   - Return ProjectInfo object

2. OpenProject(projectKey):
   - อ่าน project.json จาก {BasePath}/{projectKey}/
   - อัพเดท LastOpenedAt = DateTime.UtcNow แล้วเขียนกลับ
   - Return ProjectInfo
   - Throw DirectoryNotFoundException ถ้าไม่มี project นี้

3. ListProjects():
   - scan ทุก subdirectory ใน BasePath
   - อ่าน project.json ของแต่ละอัน
   - Return List<ProjectInfo> sorted by LastOpenedAt descending

4. DeleteProject(projectKey):
   - ลบทั้ง directory (recursive)
   - Return true ถ้าลบสำเร็จ, false ถ้าไม่มี

5. CloseProject(projectKey):
   - อัพเดท LastOpenedAt แล้วเขียน project.json
   - (ในอนาคตอาจ flush log buffer)

6. GetProjectPath(projectKey):
   - Return full path ไปยัง project folder

Design decisions:
- Constructor รับ basePath เป็น parameter (สำหรับ unit test inject temp path ได้)
- ใช้ System.Text.Json สำหรับ serialize/deserialize
- ใช้ JsonSerializerOptions { WriteIndented = true } เพื่อให้ JSON อ่านง่าย
- Thread-safe ไม่จำเป็น (desktop app, single user)

ตรวจสอบ:
- dotnet build src/MultiLLMProjectAssistant.Core ผ่าน
- สร้าง test ง่ายๆ: เรียก CreateProject แล้วตรวจว่า folder + files ถูกสร้าง
  ใส่ไว้ใน tests/MultiLLMProjectAssistant.Tests/ProjectServiceTests.cs
  (สร้าง test project ถ้ายังไม่มี — xUnit, reference Core)
- Test ต้องใช้ temp directory แล้วลบหลัง test เสร็จ
- รัน: dotnet test tests/MultiLLMProjectAssistant.Tests
```

### เกณฑ์ผ่าน (Done Criteria)
- [ ] `dotnet build` ผ่าน
- [ ] `dotnet test` — test CreateProject, OpenProject, ListProjects, DeleteProject ผ่านทั้งหมด
- [ ] เรียก CreateProject แล้วได้ folder structure ตาม spec
- [ ] project.json อ่านกลับมาเป็น ProjectInfo ได้ถูกต้อง

---

## WP-03: EncryptionService

### ข้อมูลเบื้องต้น
- **WBS:** 1.10
- **ก่อนหน้า:** WP-01 (ต้องมี IEncryptionService interface)
- **Output ที่ WP อื่นต้องใช้:** EncryptionService.cs ที่ encrypt/decrypt ได้

### Prompt สำหรับ Claude Code

```
อ่าน CLAUDE.md ก่อน แล้วทำงานต่อไปนี้:

=== WP-03: EncryptionService ===

สถานะปัจจุบัน: Core project มี IEncryptionService interface อยู่แล้ว

สร้าง src/MultiLLMProjectAssistant.Core/Services/EncryptionService.cs:

ข้อจำกัดสำคัญ: Pong ใช้ macOS — ห้ามใช้ DPAPI-only
ต้องใช้ AES-256-CBC + PBKDF2 เป็นหลัก (cross-platform)

Implementation:
1. Encrypt(plainText: string) → byte[]
   - สร้าง random salt (16 bytes)
   - สร้าง random IV (16 bytes)
   - Derive key ด้วย Rfc2898DeriveBytes:
     - password = machine-specific identifier
       (ใช้ Environment.MachineName + Environment.UserName เป็น base)
     - salt = random salt ที่สร้าง
     - iterations = 100,000
     - hashAlgorithm = HashAlgorithmName.SHA256
     - keySize = 32 bytes (256 bits)
   - Encrypt ด้วย Aes (CBC mode, PKCS7 padding)
   - Return format: [salt 16 bytes][IV 16 bytes][ciphertext]

2. Decrypt(cipherData: byte[]) → string
   - แยก salt (first 16), IV (next 16), ciphertext (rest)
   - Derive key ด้วย Rfc2898DeriveBytes (same params)
   - Decrypt แล้ว return plain text
   - Throw CryptographicException ถ้า data ผิด format หรือ key ไม่ match

Design:
- ไม่มี state — ทุก method เป็น pure function (ยกเว้น machine identifier)
- Constructor ไม่รับ parameter (ใช้ machine info อัตโนมัติ)
- เพิ่ม overload constructor ที่รับ passphrase: string สำหรับ testing

Unit Tests (tests/MultiLLMProjectAssistant.Tests/EncryptionServiceTests.cs):
- test_encrypt_decrypt_roundtrip: encrypt แล้ว decrypt ได้ค่าเดิม
- test_empty_string: encrypt/decrypt string ว่างได้
- test_unicode_string: encrypt/decrypt ภาษาไทย/อิโมจิได้
- test_long_string: encrypt/decrypt string 10,000 chars ได้
- test_different_ciphertext: encrypt same text 2 ครั้ง ได้ ciphertext ต่างกัน (เพราะ random salt/IV)
- test_wrong_passphrase: decrypt ด้วย passphrase ผิด → throw exception
- test_corrupted_data: decrypt ข้อมูลที่ถูกแก้ → throw exception

ตรวจสอบ:
- dotnet build ผ่าน
- dotnet test ผ่านทุก test
```

### เกณฑ์ผ่าน (Done Criteria)
- [ ] `dotnet build` + `dotnet test` ผ่าน
- [ ] Encrypt แล้ว decrypt กลับได้ค่าเดิม ทุก test case
- [ ] ไม่มี DPAPI dependency (build ได้บน macOS)
- [ ] Same plaintext → different ciphertext ทุกครั้ง

---

## WP-04: RedactionFilter + KeyStore

### ข้อมูลเบื้องต้น
- **WBS:** 2.6, 2.7
- **ก่อนหน้า:** WP-03 (ต้องมี EncryptionService)
- **Output ที่ WP อื่นต้องใช้:** RedactionFilter.cs, KeyStore.cs

### Prompt สำหรับ Claude Code

```
อ่าน CLAUDE.md ก่อน แล้วทำงานต่อไปนี้:

=== WP-04: RedactionFilter + KeyStore ===

สถานะปัจจุบัน: Core project มี EncryptionService, IKeyStore interface อยู่แล้ว

--- Part A: RedactionFilter ---

สร้าง src/MultiLLMProjectAssistant.Core/Services/RedactionFilter.cs:

เป็น static class ที่มี method เดียว:
- static string Redact(string text)

ใช้ Regex.Replace แทนที่ API key patterns ทั้งหมดด้วย "[REDACTED]":

| Provider | Pattern | ตัวอย่าง |
|----------|---------|----------|
| OpenAI | sk-[a-zA-Z0-9_-]{20,} | sk-abc123def456... |
| Gemini | AIza[a-zA-Z0-9_-]{35} | AIzaSyA1B2C3D4E5... |
| Grok | xai-[a-zA-Z0-9_-]{20,} | xai-abc123def456... |
| Bearer | Bearer\s+[A-Za-z0-9_-]{20,} | Bearer eyJhbGci... |

- Compile Regex ด้วย RegexOptions.Compiled เพื่อ performance
- ถ้า text เป็น null ให้ return ""
- ต้องจับได้หลายตัวใน string เดียว

--- Part B: KeyStore ---

สร้าง src/MultiLLMProjectAssistant.Core/Services/KeyStore.cs ที่ implement IKeyStore:

ใช้ EncryptionService เก็บ API keys ลงไฟล์ keys.enc ของแต่ละ project

Storage format:
- อ่าน keys.enc → decrypt → ได้ JSON string → deserialize เป็น Dictionary<string, string>
  (key = provider name, value = API key)
- เขียน: serialize Dictionary → encrypt → เขียน binary ลง keys.enc

Methods:
1. SaveKey(projectKey, provider, apiKey):
   - โหลด existing keys (ถ้ามี), เพิ่ม/อัพเดท entry, encrypt ทั้ง dictionary, เขียนกลับ
2. GetKey(projectKey, provider):
   - โหลด + decrypt → return key ของ provider นั้น (null ถ้าไม่มี)
3. DeleteKey(projectKey, provider):
   - โหลด, ลบ entry, encrypt, เขียนกลับ
4. ListProviders(projectKey):
   - โหลด + decrypt → return list of provider names

Constructor รับ: IEncryptionService, IProjectService (เพื่อ get project path)

ถ้า keys.enc ไม่มีหรือว่าง → ถือว่า empty dictionary

--- Unit Tests ---

tests/MultiLLMProjectAssistant.Tests/RedactionFilterTests.cs:
- test_redact_openai_key
- test_redact_gemini_key
- test_redact_grok_key
- test_redact_bearer_token
- test_redact_multiple_keys_in_one_string
- test_redact_no_keys_returns_unchanged
- test_redact_null_returns_empty
- test_redact_partial_key_not_matched (string สั้นเกินไปไม่ match)

tests/MultiLLMProjectAssistant.Tests/KeyStoreTests.cs:
- test_save_and_get_key
- test_get_nonexistent_key_returns_null
- test_delete_key
- test_list_providers
- test_overwrite_existing_key
- test_keys_enc_is_binary (อ่าน raw file ต้องไม่เห็น plain text)

ตรวจสอบ:
- dotnet build + dotnet test ผ่านทุก test
- ตรวจ keys.enc ด้วย manual inspection ว่าเป็น binary จริง
```

### เกณฑ์ผ่าน (Done Criteria)
- [ ] RedactionFilter จับ pattern ได้ครบทุก provider
- [ ] KeyStore encrypt/decrypt keys.enc สำเร็จ
- [ ] keys.enc เป็น binary (ไม่เห็น plain text)
- [ ] ทุก test ผ่าน

---

## WP-05: AppLogger

### ข้อมูลเบื้องต้น
- **WBS:** 1.11
- **ก่อนหน้า:** WP-02 (ต้องมี ProjectService เพื่อรู้ path), WP-04 (ต้องมี RedactionFilter)
- **Output ที่ WP อื่นต้องใช้:** AppLogger.cs

### Prompt สำหรับ Claude Code

```
อ่าน CLAUDE.md ก่อน แล้วทำงานต่อไปนี้:

=== WP-05: AppLogger ===

สถานะปัจจุบัน: Core project มี IAppLogger interface, ProjectService, RedactionFilter อยู่แล้ว

สร้าง src/MultiLLMProjectAssistant.Core/Services/AppLogger.cs ที่ implement IAppLogger:

1. Log(level, message, requestId?):
   - เรียก RedactionFilter.Redact(message) ก่อนเขียนทุกครั้ง
   - Format: [2026-03-27 14:30:00 UTC] [INFO] message
   - ถ้ามี requestId: [2026-03-27 14:30:00 UTC] [INFO] [REQ-001] message
   - เขียน append ลงไฟล์ {projectPath}/logs/app.log
   - สร้าง logs/ directory ถ้ายังไม่มี

2. LogRequest(requestId, provider, statusCode):
   - เรียก Log(level, message) ภายใน
   - Format message: "Request {requestId} to {provider} returned {statusCode}"
   - level = statusCode >= 200 && < 300 ? "INFO" : "ERROR"

Design:
- Constructor รับ projectPath: string (path ไปยัง project folder)
- ใช้ StreamWriter ใน append mode
- Thread-safe: ใช้ lock object สำหรับ concurrent writes
- ห้ามบันทึก prompt content หรือ response body — แค่ metadata

Unit Tests (tests/MultiLLMProjectAssistant.Tests/AppLoggerTests.cs):
- test_log_creates_file_and_writes
- test_log_appends_not_overwrites
- test_log_redacts_api_keys (ใส่ fake API key ใน message ต้องถูก redact)
- test_log_request_formats_correctly
- test_log_with_request_id

ตรวจสอบ:
- dotnet build + dotnet test ผ่าน
- อ่าน app.log output ตรวจว่าไม่มี API key patterns
```

### เกณฑ์ผ่าน (Done Criteria)
- [ ] app.log ถูกสร้างและเขียน format ถูกต้อง
- [ ] API keys ใน message ถูก redact ก่อนเขียน
- [ ] append mode ทำงานถูกต้อง
- [ ] ทุก test ผ่าน

---

## WP-06: FileStoreService

### ข้อมูลเบื้องต้น
- **WBS:** 3.1
- **ก่อนหน้า:** WP-02 (ต้องมี ProjectService เพื่อรู้ folder structure)
- **Output ที่ WP อื่นต้องใช้:** FileStoreService.cs, files/index.json

### Prompt สำหรับ Claude Code

```
อ่าน CLAUDE.md ก่อน แล้วทำงานต่อไปนี้:

=== WP-06: FileStoreService ===

สถานะปัจจุบัน: Core project มี IFileStore interface, FileMetadata model, ProjectService อยู่แล้ว

สร้าง src/MultiLLMProjectAssistant.Core/Services/FileStoreService.cs ที่ implement IFileStore:

1. ImportFileAsync(projectKey, sourceFilePath) → Task<FileMetadata>:
   - ตรวจว่าไฟล์ต้นทางมีอยู่จริง (throw FileNotFoundException)
   - อ่าน index.json เพื่อหา next FileId (F001, F002, ...)
   - Copy ไฟล์ไปยัง {projectPath}/files/{FileId}_{originalName}
   - คำนวณ SHA-256 hash ของไฟล์
   - สร้าง FileMetadata object
   - เพิ่มเข้า index.json แล้วเขียนกลับ
   - Return FileMetadata

2. GetFileList(projectKey) → List<FileMetadata>:
   - อ่าน index.json → deserialize → return

3. GetFileContent(projectKey, fileId) → string:
   - หา file path จาก index.json
   - อ่านเนื้อหาไฟล์เป็น string (text-based files)
   - Throw FileNotFoundException ถ้าไม่เจอ
   - Throw NotSupportedException ถ้าเป็น binary file (ตรวจจาก extension)

4. GetFileById(projectKey, fileId) → FileMetadata?:
   - หาใน index.json, return null ถ้าไม่เจอ

5. DeleteFile(projectKey, fileId) → bool:
   - ลบไฟล์จริงจาก files/ folder
   - ลบ entry จาก index.json
   - Return true/false

SHA-256 helper:
- private static string ComputeSha256(string filePath)
- ใช้ SHA256.HashData() หรือ SHA256.Create()
- Return hex string lowercase

Supported text extensions (สำหรับ GetFileContent):
.cs, .md, .txt, .json, .xml, .html, .css, .js, .py, .java, .cpp, .h, .log, .csv, .yaml, .yml

Constructor รับ: IProjectService (เพื่อ get project path)

Unit Tests (tests/MultiLLMProjectAssistant.Tests/FileStoreServiceTests.cs):
- test_import_file_creates_copy_and_metadata
- test_import_file_generates_sha256
- test_import_file_increments_file_id
- test_get_file_list_returns_all
- test_get_file_content_reads_text
- test_get_file_content_binary_throws
- test_delete_file_removes_from_disk_and_index
- test_import_nonexistent_file_throws
- test_get_file_by_id_not_found_returns_null

ตรวจสอบ:
- dotnet build + dotnet test ผ่าน
- สร้าง temp file, import, ตรวจว่า files/ มีไฟล์ + index.json ถูกต้อง
- SHA-256 hash ตรงกับค่าที่คำนวณจาก command line
```

### เกณฑ์ผ่าน (Done Criteria)
- [ ] Import file → copy + metadata + SHA-256 ถูกต้อง
- [ ] index.json อ่าน/เขียนได้ถูกต้อง
- [ ] FileId auto-increment (F001, F002, ...)
- [ ] ทุก test ผ่าน

---

## WP-07: FileEmbedder + TraceService

### ข้อมูลเบื้องต้น
- **WBS:** 3.2, 3.3
- **ก่อนหน้า:** WP-06 (ต้องมี FileStoreService)
- **Output ที่ WP อื่นต้องใช้:** FileEmbedder.cs, TraceService.cs

### Prompt สำหรับ Claude Code

```
อ่าน CLAUDE.md ก่อน แล้วทำงานต่อไปนี้:

=== WP-07: FileEmbedder + TraceService ===

สถานะปัจจุบัน: Core project มี FileStoreService, FileMetadata, TraceRecord model อยู่แล้ว

--- Part A: FileEmbedder ---

สร้าง src/MultiLLMProjectAssistant.Core/Services/FileEmbedder.cs:

หน้าที่: แปลง file references ให้พร้อมแนบเข้า JSON request ที่ส่งไป LLM

1. EmbedFileContent(projectKey, fileId, maxChars: int = 6000) → string:
   - ดึงเนื้อหาไฟล์ผ่าน IFileStore.GetFileContent()
   - ถ้าเนื้อหายาวกว่า maxChars → ตัด + ต่อท้ายด้วย "\n... [truncated, {totalChars} chars total]"
   - Return formatted string:
     "--- File: {originalName} (ID: {fileId}) ---\n{content}\n--- End of File ---"

2. EmbedMultipleFiles(projectKey, fileIds: List<string>, maxCharsPerFile: int = 6000) → string:
   - เรียก EmbedFileContent สำหรับแต่ละ fileId
   - รวมด้วย "\n\n"
   - Return combined string

3. GetAttachmentSummary(projectKey, fileId) → string:
   - Return: "{originalName} ({fileType}, {fileSizeBytes} bytes, SHA-256: {hash})"
   - สำหรับแนบเป็น metadata ใน request โดยไม่ต้องส่งเนื้อหาทั้งหมด

--- Part B: TraceService ---

สร้าง src/MultiLLMProjectAssistant.Core/Services/TraceService.cs:

หน้าที่: บันทึก per-request traceability

1. SaveTrace(projectKey, traceRecord: TraceRecord) → void:
   - Serialize TraceRecord เป็น JSON
   - เขียนลง {projectPath}/requests/{RequestId}_trace.json
   - ใช้ WriteIndented = true

2. LoadTrace(projectKey, requestId: string) → TraceRecord?:
   - อ่าน {requestId}_trace.json
   - Return null ถ้าไม่มี

3. ListTraces(projectKey) → List<TraceRecord>:
   - Scan requests/ folder หา *_trace.json ทั้งหมด
   - Deserialize แต่ละอัน, return sorted by Timestamp descending

Constructor รับ: IProjectService, IFileStore

--- Unit Tests ---

tests/MultiLLMProjectAssistant.Tests/FileEmbedderTests.cs:
- test_embed_short_file_no_truncation
- test_embed_long_file_truncated
- test_embed_multiple_files
- test_attachment_summary_format

tests/MultiLLMProjectAssistant.Tests/TraceServiceTests.cs:
- test_save_and_load_trace
- test_load_nonexistent_returns_null
- test_list_traces_sorted_by_timestamp

ตรวจสอบ:
- dotnet build + dotnet test ผ่าน
```

### เกณฑ์ผ่าน (Done Criteria)
- [ ] FileEmbedder ตัดข้อความยาวได้ถูกต้อง
- [ ] TraceService เขียน/อ่าน trace JSON ได้
- [ ] ทุก test ผ่าน

---

## WP-08: ExportService + Storage Polish

### ข้อมูลเบื้องต้น
- **WBS:** 4.7, 4.8
- **ก่อนหน้า:** WP-02 ถึง WP-07 ทั้งหมด
- **Output ที่ WP อื่นต้องใช้:** ExportService.cs, validated storage layer

### Prompt สำหรับ Claude Code

```
อ่าน CLAUDE.md ก่อน แล้วทำงานต่อไปนี้:

=== WP-08: ExportService + Storage Polish ===

สถานะปัจจุบัน: Core project มี services ครบแล้ว:
ProjectService, EncryptionService, FileStoreService, FileEmbedder,
RedactionFilter, AppLogger, KeyStore, TraceService

--- Part A: ExportService ---

สร้าง src/MultiLLMProjectAssistant.Core/Services/ExportService.cs:

หน้าที่: export ข้อมูลโปรเจกต์แบบ sanitised (ลบ secrets ออก)

1. ExportProjectSummary(projectKey) → string:
   - อ่าน project.json, file index, memory count, request count
   - สร้าง summary text ที่ไม่มี secrets
   - Return formatted string

2. ExportRequestLog(projectKey, requestId) → string:
   - อ่าน request JSON + normalised response + trace
   - เรียก RedactionFilter.Redact() ทุก field
   - Return combined sanitised JSON string

3. ExportAllToFolder(projectKey, outputPath) → void:
   - Copy project.json (redacted)
   - Copy files/index.json
   - Copy all request/response JSON (redacted)
   - Copy all trace files
   - Copy app.log (redacted)
   - ไม่ copy keys.enc (ห้ามเด็ดขาด)

--- Part B: Storage Polish ---

ทบทวนและเพิ่ม validation ใน services ที่มีอยู่:

1. ProjectService:
   - Validate projectName ไม่ว่าง, ไม่เกิน 100 chars
   - Handle concurrent access (ใส่ file lock ถ้าจำเป็น)

2. FileStoreService:
   - Validate: ห้าม import ไฟล์ขนาดเกิน 10MB (configurable)
   - Handle duplicate file name (append _2, _3 ถ้าชื่อซ้ำ)
   - Validate file extension whitelist

3. KeyStore:
   - Validate provider name (ต้องเป็น "chatgpt", "gemini", "grok" เท่านั้น)
   - Validate API key format ก่อนเก็บ

4. เพิ่ม unit tests สำหรับ edge cases ใหม่ทั้งหมด

ตรวจสอบ:
- dotnet build + dotnet test ผ่านทุก test (เก่า + ใหม่)
- ไม่มี secrets ใน exported output
```

### เกณฑ์ผ่าน (Done Criteria)
- [ ] ExportService ทำงานได้ ไม่ export keys.enc
- [ ] ทุก exported text ผ่าน RedactionFilter
- [ ] Validation edge cases ทุกตัวมี test
- [ ] ทุก test ผ่าน

---

## WP-09: Integration Test + Final Verification

### ข้อมูลเบื้องต้น
- **WBS:** 4.9 (support Kushal), 5.6, 5.7
- **ก่อนหน้า:** WP-08 (ต้องเสร็จทั้งหมด)
- **Output:** Verified Core project พร้อม merge

### Prompt สำหรับ Claude Code

```
อ่าน CLAUDE.md ก่อน แล้วทำงานต่อไปนี้:

=== WP-09: Integration Test + Final Verification ===

สถานะปัจจุบัน: Core project มี services ครบทั้งหมดแล้ว

--- Part A: End-to-End Integration Test ---

สร้าง tests/MultiLLMProjectAssistant.Tests/IntegrationTests.cs:

ทดสอบ workflow เต็มรูปแบบ:

test_full_workflow():
  1. สร้าง project ด้วย ProjectService
  2. เก็บ API key ด้วย KeyStore → ตรวจว่า keys.enc เป็น binary
  3. Import 2 ไฟล์ด้วย FileStoreService → ตรวจ index.json
  4. Embed ไฟล์ด้วย FileEmbedder → ตรวจ output format
  5. สร้าง TraceRecord ด้วย TraceService
  6. Log request ด้วย AppLogger → ตรวจ app.log ไม่มี secrets
  7. Export ด้วย ExportService → ตรวจไม่มี keys.enc ใน output
  8. Delete project → ตรวจว่า folder ถูกลบ

test_security_audit():
  1. สร้าง project + เก็บ API key
  2. ตรวจ keys.enc ด้วย binary read → ไม่มี "sk-", "AIza", "xai-" ใน raw bytes
  3. ตรวจ app.log → ไม่มี API key patterns
  4. ตรวจ request JSON files → ทุกอันผ่าน RedactionFilter
  5. ตรวจ git (mock): .gitignore มี *.enc, ProjectData/

--- Part B: Summary Report ---

สร้าง src/MultiLLMProjectAssistant.Core/STORAGE_ARCHITECTURE.md:
- อธิบาย folder hierarchy design
- อธิบายแต่ละ service ทำอะไร
- Encryption strategy (AES-256-CBC + PBKDF2)
- Security controls (redaction, masking, .gitignore)
- Diagram แบบ text (class dependency)

--- Part C: Final Checklist ---

รันคำสั่งตรวจสอบ:
1. dotnet build src/MultiLLMProjectAssistant.Core — ต้องผ่าน 0 errors, 0 warnings
2. dotnet test tests/MultiLLMProjectAssistant.Tests — ต้องผ่านทุก test
3. grep -r "sk-" src/MultiLLMProjectAssistant.Core/ — ต้องไม่เจอ (ยกเว้นใน Regex pattern)
4. ตรวจ .gitignore มี rules ครบ
5. ตรวจว่า Core project ไม่มี NuGet dependency ภายนอก

แสดงผลสรุป:
- จำนวน services ทั้งหมด
- จำนวน interfaces ทั้งหมด
- จำนวน models ทั้งหมด
- จำนวน test cases ทั้งหมด
- จำนวน test ผ่าน/ไม่ผ่าน
```

### เกณฑ์ผ่าน (Done Criteria)
- [ ] Integration test ผ่านครบ
- [ ] Security audit test ผ่าน — ไม่มี secrets leak
- [ ] 0 build errors, 0 warnings
- [ ] ทุก unit test ผ่าน
- [ ] STORAGE_ARCHITECTURE.md สร้างเสร็จ
- [ ] พร้อม merge เข้า develop branch

---

## สรุปภาพรวม

| WP | ชื่อ | WBS | ต้องรอ | ทำพร้อมกับ | Est. |
|----|------|-----|--------|-----------|------|
| 01 | Foundation | 0.2 | - | - | 1 session |
| 02 | ProjectService | 1.8, 1.9 | WP-01 | WP-03 | 1 session |
| 03 | EncryptionService | 1.10 | WP-01 | WP-02 | 1 session |
| 04 | Redaction + KeyStore | 2.6, 2.7 | WP-03 | WP-05, WP-06 | 1 session |
| 05 | AppLogger | 1.11 | WP-02, WP-04 | WP-06 | 1 session |
| 06 | FileStoreService | 3.1 | WP-02 | WP-05 | 1 session |
| 07 | Embedder + Trace | 3.2, 3.3 | WP-06 | - | 1 session |
| 08 | Export + Polish | 4.7, 4.8 | WP-01~07 | - | 1 session |
| 09 | Integration + Verify | 4.9, 5.6, 5.7 | WP-08 | - | 1 session |
