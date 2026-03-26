# Storage Architecture — MultiLLMProjectAssistant.Core

## Folder Hierarchy Design

Each user-created project is stored under `ProjectData/{ProjectKey}/` with a fixed structure:

```
ProjectData/
  {ProjectKey}/                  (32-char GUID, no dashes)
    project.json                 ProjectInfo metadata
    keys.enc                     Encrypted API keys (binary)
    files/
      index.json                 List<FileMetadata>
      F001_spec.md               Imported files (with ID prefix)
      F002_source.cs
    memory/
      items.json                 List<MemoryNote>
    requests/
      REQ-001_request.json       Outgoing LLM request
      REQ-001_response_raw.json  Raw LLM response
      REQ-001_response_normalised.json
      REQ-001_trace.json         Traceability record
    logs/
      app.log                    Structured log (secrets redacted)
```

## Service Responsibilities

### ProjectService (IProjectService)
- Creates/opens/closes/deletes projects
- Generates folder hierarchy on project creation
- Manages project.json lifecycle (serialise/deserialise)
- Validates project name (non-empty, max 100 chars)

### EncryptionService (IEncryptionService)
- Encrypts/decrypts strings using AES-256-CBC
- Key derivation: PBKDF2 (Rfc2898DeriveBytes, 100,000 iterations, SHA-256)
- Password source: machine-specific identifier (MachineName + UserName)
- Output format: [salt 16 bytes][IV 16 bytes][ciphertext]
- Cross-platform: no DPAPI dependency

### FileStoreService (IFileStore)
- Imports files into project with sequential IDs (F001, F002, ...)
- Computes SHA-256 hash for integrity verification
- Maintains index.json for metadata indexing
- File size limit: 10 MB (configurable)
- Extension whitelist for allowed file types
- Handles duplicate filenames with suffix (_2, _3, ...)

### FileEmbedder
- Converts file content into LLM-ready text blocks
- Truncation support with configurable max chars (default 6000)
- Multi-file embedding with separator formatting
- Attachment summary mode (metadata only, no content)

### RedactionFilter (static)
- Strips API key patterns from any text before logging/export
- Compiled Regex patterns for OpenAI (sk-), Gemini (AIza), Grok (xai-), Bearer tokens
- All patterns replace with "[REDACTED]"

### AppLogger (IAppLogger)
- Structured logging to logs/app.log
- Every message passes through RedactionFilter before writing
- Format: [timestamp UTC] [LEVEL] [REQ-ID?] message
- Thread-safe with lock mechanism

### KeyStore (IKeyStore)
- Stores API keys encrypted in keys.enc (binary file)
- Internal format: Dictionary<string, string> serialised to JSON, then encrypted
- Provider validation: only "chatgpt", "gemini", "grok" allowed
- Uses EncryptionService for encrypt/decrypt operations

### TraceService
- Per-request traceability records (REQ-xxx_trace.json)
- Tracks which files and memory notes were referenced in each request
- Supports listing all traces sorted by timestamp

### ExportService
- Exports sanitised project artefacts (no secrets)
- All exported text passes through RedactionFilter
- keys.enc is never included in exports

## Encryption Strategy

```
Encrypt(plainText):
  1. Generate random salt (16 bytes)
  2. Generate random IV (16 bytes)
  3. Derive key = PBKDF2(passphrase, salt, 100000, SHA256) → 32 bytes
  4. AES-256-CBC encrypt with PKCS7 padding
  5. Return: salt || IV || ciphertext

Decrypt(cipherData):
  1. Extract salt (bytes 0-15), IV (bytes 16-31), ciphertext (bytes 32+)
  2. Derive key = PBKDF2(passphrase, salt, 100000, SHA256) → 32 bytes
  3. AES-256-CBC decrypt
  4. Return: plaintext string
```

## Security Controls

1. **Encryption at rest**: API keys in keys.enc (AES-256-CBC + PBKDF2)
2. **Redaction**: RedactionFilter applied before all logging and exports
3. **UI masking**: Keys displayed as `••••••••XXXX` (last 4 chars only)
4. **.gitignore**: Excludes *.enc, ProjectData/, logs/, bin/, obj/
5. **Provider validation**: Only whitelisted provider names accepted
6. **File size limits**: Configurable max import size (default 10 MB)
7. **Extension whitelist**: Only approved file types can be imported

## Class Dependency Diagram

```
ProjectService ─────────────────────────────────┐
  │                                              │
  ├──→ FileStoreService ──→ FileEmbedder         │
  │         │                                    │
  │         └──→ TraceService                    │
  │                                              │
  ├──→ KeyStore ──→ EncryptionService            │
  │                                              │
  ├──→ AppLogger ──→ RedactionFilter (static)    │
  │                                              │
  └──→ ExportService ──→ RedactionFilter         │
                    └──→ FileStoreService ───────┘
```
