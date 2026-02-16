# PowerApproval — Penjelasan Proyek & Flow Pembuatan Endpoint

## 🎯 Apa Itu PowerApproval?

PowerApproval adalah aplikasi **Multi-Page Application (MPA)** untuk sistem persetujuan dokumen (approval workflow). Dibangun dengan framework **Poyo** yang mengintegrasikan:

| Layer | Teknologi |
|-------|-----------|
| **Server** | .NET 10, ASP.NET Core MVC, Dapper/SP |
| **Client** | React 19, TypeScript, Vite, TanStack Query |
| **Database** | SQL Server (via Stored Procedures) |
| **Styling** | Tailwind CSS v4, Shadcn/UI |

### Fitur Utama
- **Approval Builder** — Membuat dan mengelola modul, koneksi, user management, grup, dan workflow approval
- **Approval Tree** — Visualisasi pohon approval
- **Delegation** — Delegasi tugas approval
- **Document Approval** — Pengajuan dan persetujuan dokumen (HR, Harvest, Inventory, Purchasing, Risk Management)

---

## 🏗️ Arsitektur Proyek

```mermaid
graph TB
    subgraph Client["Client (React + TypeScript)"]
        Page["📄 Page Component"]
        Hook["🪝 Hook (useQuery/useMutation)"]
        Service["📡 Service Layer"]
        Endpoint["🔗 ENDPOINTS constant"]
    end

    subgraph Server["Server (.NET 10)"]
        Controller["🎮 API Controller"]
        SvcLayer["⚙️ Service Layer"]
        Repo["💾 Repository"]
        SP["🗄️ Stored Procedure"]
    end

    subgraph Models["Shared Models"]
        Req["📥 Request Model"]
        Res["📤 Response Model"]
    end

    Page --> Hook
    Hook --> Service
    Service --> Endpoint
    Endpoint -->|"HTTP POST + encrypted payload"| Controller
    Controller --> SvcLayer
    SvcLayer --> Repo
    Repo --> SP
    SP -->|"DataSet"| Repo
    Repo -->|"DataSet"| SvcLayer
    SvcLayer -->|"Response Model"| Controller
    Controller -->|"JSend JSON"| Service

    Req -.-> Controller
    Req -.-> Repo
    Res -.-> SvcLayer
    Res -.-> Controller
```

### Struktur Direktori

```
PowerApproval/
├── PowerApproval.Server/          # 🖥️ Backend .NET
│   ├── Controllers/Api/           # API Controllers (JSON endpoints)
│   ├── Services/                  # Business logic & DataSet mapping
│   ├── Data/                      # Repositories (Stored Procedure calls)
│   ├── Models/                    # Request & Response DTOs
│   │   └── [Domain]/
│   │       ├── Requests/          # Request models
│   │       └── Responses/         # Response models (with column constants)
│   ├── Sql/                       # SQL scripts / migrations
│   ├── Primitives/                # JSend response wrapper
│   └── Program.cs                 # DI registration & route config
│
├── powerapproval.client/          # ⚛️ Frontend React
│   └── src/
│       ├── pages/                 # Page components (*.page.tsx)
│       ├── hooks-api/             # TanStack Query hooks
│       │   └── [domain]/
│       │       ├── queries/       # useQuery hooks (GET data)
│       │       └── mutations/     # useMutation hooks (POST/PUT/DELETE)
│       ├── services/              # API call functions (axios/httpClient)
│       ├── lib/api/
│       │   ├── endpoints.ts       # API endpoint URL constants
│       │   └── query-keys.ts      # TanStack Query cache keys
│       ├── schemas/               # Auto-generated TypeScript types
│       └── hooks/                 # App-level hooks (usePage, etc.)
│
└── routes.json                    # Single Source of Truth for routing
```

---

## 🔄 Flow Lengkap: Membuat Endpoint Baru

Misalnya kita ingin membuat endpoint **`GetWorkflows`**. Berikut langkah-langkahnya secara berurutan:

---

### Step 1: Buat Request & Response Models (Server)

> Lokasi: `PowerApproval.Server/Models/[Domain]/`

#### Request Model
```csharp
// Models/ApprovalBuilder/WorkflowBuilder/Requests/GetWorkflowsRequest.cs
namespace PowerApproval.Server.Models.ApprovalBuilder.WorkflowBuilder.Requests;

public class GetWorkflowsRequest : BaseContextRequest
{
    public string Search { get; set; } = "";
    public int Length { get; set; } = 10;
    public int From { get; set; } = 0;
    public int OrderCol { get; set; } = 0;
    public string OrderType { get; set; } = "ASC";
    public string Module { get; set; } = "";
    // ... filter fields lainnya
}
```

#### Response Model
```csharp
// Models/ApprovalBuilder/WorkflowBuilder/Responses/GetWorkflowsResponse.cs
namespace PowerApproval.Server.Models.ApprovalBuilder.WorkflowBuilder.Responses;

public class WorkflowItem
{
    // ⚠️ Column constants — WAJIB untuk mapping DataSet
    public const string Col_No = "ROW_NUM";
    public const string Col_DexRowId = "DexRowId";
    public const string Col_WorkflowNumber = "WorkflowNumber";
    // ... column constants lainnya

    // Properties
    public int IndexRow { get; set; }
    public int DexRowId { get; set; }
    public string WorkflowNumber { get; set; } = "";
    // ... properties lainnya
}

public class GetWorkflowsResponse
{
    public const string Col_TotalRow = "TOTALROW";
    public const string Col_TotalFilteredRow = "TOTALFILTEREDROW";

    public List<WorkflowItem> Data { get; set; } = new();
    public int TotalRecords { get; set; }
    public int FilteredRecords { get; set; }
}
```

> [!IMPORTANT]
> Column constants (`Col_*`) digunakan untuk mapping dari `DataSet`/`DataRow` ke properties. **JANGAN hardcode string** di Service.

---

### Step 2: Buat Repository Interface & Implementation (Server)

> Lokasi: `PowerApproval.Server/Data/[Domain]/`

#### Interface
```csharp
// Data/ApprovalBuilders/IApprovalBuildersRepository.cs
Task<DataSet> GetWorkflowsAsync(GetWorkflowsRequest request);
```

#### Implementation — memanggil Stored Procedure
```csharp
// Data/ApprovalBuilders/ApprovalBuildersRepository.cs
public async Task<DataSet> GetWorkflowsAsync(GetWorkflowsRequest request)
{
    var parameters = new Dictionary<string, object>
    {
        { "@Search", request.Search ?? string.Empty },
        { "@Length", request.Length },
        { "@From", request.From },
        { "@OrderCol", request.OrderCol },
        { "@OrderType", request.OrderType },
        // ... parameter lainnya
    };

    // Eksekusi Stored Procedure → return DataSet
    var dataSet = await _db.ExecuteDataSetAsync(
        "PWO_APPROVAL_SP_APPROVALBUILDER_GET_WORKFLOWS",
        parameters,
        commandTimeout: 60
    );

    return dataSet;
}
```

> [!NOTE]
> Repository **SELALU** return `DataSet`. Mapping ke Response Model dilakukan di Service layer.

---

### Step 3: Buat Service Interface & Implementation (Server)

> Lokasi: `PowerApproval.Server/Services/[Domain]/`

#### Interface
```csharp
// Services/ApprovalBuilder/IApprovalBuilderService.cs
Task<GetWorkflowsResponse> GetWorkflowsAsync(GetWorkflowsRequest request);
```

#### Implementation — mapping DataSet ke Response
```csharp
// Services/ApprovalBuilder/ApprovalBuilderService.cs
public async Task<GetWorkflowsResponse> GetWorkflowsAsync(GetWorkflowsRequest request)
{
    var dataSet = await _repository.GetWorkflowsAsync(request);
    var response = new GetWorkflowsResponse();

    // Table 0: Count
    if (dataSet.Tables.Count > 0 && dataSet.Tables[0].Rows.Count > 0)
    {
        var row = dataSet.Tables[0].Rows[0];
        response.TotalRecords = Convert.ToInt32(row[GetWorkflowsResponse.Col_TotalRow]);
        response.FilteredRecords = Convert.ToInt32(row[GetWorkflowsResponse.Col_TotalFilteredRow]);
    }

    // Table 1: Data items
    if (dataSet.Tables.Count > 1 && dataSet.Tables[1].Rows.Count > 0)
    {
        foreach (DataRow row in dataSet.Tables[1].Rows)
        {
            var item = new WorkflowItem
            {
                // Gunakan column constants dari Model
                IndexRow = Convert.ToInt32(row[WorkflowItem.Col_No]),
                DexRowId = Convert.ToInt32(row[WorkflowItem.Col_DexRowId]),
                WorkflowNumber = row[WorkflowItem.Col_WorkflowNumber]?.ToString() ?? "",
                // ... mapping lainnya
            };
            response.Data.Add(item);
        }
    }

    return response;
}
```

---

### Step 4: Buat API Controller Endpoint (Server)

> Lokasi: `PowerApproval.Server/Controllers/Api/`

```csharp
// Controllers/Api/ApprovalBuilderController.cs
[HttpPost("GetWorkflows")]
[EncryptedPayload]                                                    // ← Middleware enkripsi
[ProducesResponseType(typeof(JSendResponse<GetWorkflowsResponse>), StatusCodes.Status200OK)]
[ProducesResponseType(typeof(JSendResponse<object>), StatusCodes.Status400BadRequest)]
public async Task<IActionResult> GetWorkflows(
    [FromBody] GetWorkflowsRequest request)
{
    try
    {
        _logger.LogInformation("API: Getting Workflows for InterId: {InterId}", request.InterId);
        var response = await _moduleService.GetWorkflowsAsync(request);
        return Ok(JSend.Success(response));    // ← JSend wrapper
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "API: Error getting Workflows");
        return BadRequest(JSend.Error($"Failed to get Workflows: {ex.Message}"));
    }
}
```

> [!TIP]
> Setiap endpoint WAJIB menggunakan:
> - `[EncryptedPayload]` — Untuk enkripsi payload
> - `JSend.Success()` / `JSend.Error()` — Standar response format
> - `[ProducesResponseType]` — Untuk dokumentasi OpenAPI/Swagger

---

### Step 5: Daftarkan DI di Program.cs (Server)

> Lokasi: `PowerApproval.Server/Program.cs`

```csharp
// Jika belum terdaftar, tambahkan:
builder.Services.AddScoped<IApprovalBuildersRepository, ApprovalBuildersRepository>();
builder.Services.AddScoped<IApprovalBuilderService, ApprovalBuilderService>();
```

---

### Step 6: Generate TypeScript Types (Client)

Setelah server berjalan, jalankan:

```bash
npm run generate:dtos      # Generate TypeScript types dari OpenAPI
npm run generate:schemas   # Generate Zod schemas dari TypeScript types
```

Ini akan menghasilkan file `src/schemas/dts.generated.ts` yang berisi semua tipe request/response dari server.

---

### Step 7: Tambah Endpoint Constant (Client)

> Lokasi: `powerapproval.client/src/lib/api/endpoints.ts`

```typescript
export const ENDPOINTS = {
  APPROVAL_BUILDER: {
    WORKFLOW_BUILDER: {
      LIST: "/api/ApprovalBuilder/GetWorkflows",      // ← Tambahkan
      // ... endpoint lainnya
    },
  },
} as const satisfies EndpointTree;
```

---

### Step 8: Buat Service Function (Client)

> Lokasi: `powerapproval.client/src/services/[domain]/`

```typescript
// services/approval-builder/workflow-builder.service.ts
import { httpClient } from "@pwo/core/lib";
import { ENDPOINTS } from "~/lib/api";
import type { components } from "~/schemas/dtos.generated";

export const workflowBuilderService = {
  async getWorkflows(
    request: components["schemas"]["GetWorkflowsRequest"],     // ← Tipe auto-generated
    options?: HttpRequestConfig,
  ) {
    const response = await httpClient.post<{
      status: string;
      data: components["schemas"]["GetWorkflowsResponse"];     // ← Tipe auto-generated
    }>(ENDPOINTS.APPROVAL_BUILDER.WORKFLOW_BUILDER.LIST, request, options);

    return response.data.data;
  },
};
```

---

### Step 9: Tambah Query Key (Client)

> Lokasi: `powerapproval.client/src/lib/api/query-keys.ts`

```typescript
export const queryKeys = {
  approvalBuilder: {
    workflowBuilder: {
      all: ["workflowBuilder"] as const,
      list: (payload: components["schemas"]["GetWorkflowsRequest"]) =>
        [...queryKeys.approvalBuilder.workflowBuilder.all, "list", payload] as const,
    },
  },
};
```

---

### Step 10: Buat TanStack Query Hook (Client)

> Lokasi: `powerapproval.client/src/hooks-api/[domain]/`

#### Untuk GET (Query):
```typescript
// hooks-api/approval-builder/workflow-builder/queries/use-workflows.ts
import { keepPreviousData, useQuery } from "@tanstack/react-query";
import type { ApiQueryOptions } from "~/hooks-api/types";
import { queryKeys } from "~/lib/api/query-keys";
import type { components } from "~/schemas/dts.generated";
import { workflowBuilderService } from "~/services";

export const useWorkflows = (
  payload: components["schemas"]["GetWorkflowsRequest"],
  options?: ApiQueryOptions<components["schemas"]["GetWorkflowsResponse"]>,
) => {
  const { request: requestOptions, ...queryOptions } = options || {};
  return useQuery({
    queryKey: queryKeys.approvalBuilder.workflowBuilder.list(payload),
    queryFn: ({ signal }) =>
      workflowBuilderService.getWorkflows(payload, { signal, ...requestOptions }),
    placeholderData: keepPreviousData,
    ...queryOptions,
  });
};
```

#### Untuk POST/PUT/DELETE (Mutation):
```typescript
// hooks-api/approval-builder/workflow-builder/mutations/create-workflow.ts
import { useMutation } from "@tanstack/react-query";
import type { ApiMutationOptions } from "~/hooks-api/types";
import type { components } from "~/schemas/dtos.generated";
import { workflowBuilderService } from "~/services";

export const useCreateWorkflow = (
  options?: ApiMutationOptions<
    components["schemas"]["CreateWorkflowResponse"],
    unknown,
    components["schemas"]["CreateWorkflowRequest"]
  >,
) => {
  const { request, ...mutationOptions } = options || {};
  return useMutation({
    mutationFn: (data: components["schemas"]["CreateWorkflowRequest"]) =>
      workflowBuilderService.createWorkflow(data, request),
    ...mutationOptions,
  });
};
```

---

### Step 11: Gunakan di Page Component (Client)

> Lokasi: `powerapproval.client/src/pages/[PageName]/index.page.tsx`

```tsx
export default function WorkflowBuilderPage() {
  const [payload, setPayload] = useState<GetWorkflowsRequest>({
    Search: "", Length: 10, From: 0, OrderCol: 0, OrderType: "ASC",
    // ... filter fields
  });

  // Query: fetch data
  const { data, isLoading } = useWorkflows(payload);

  // Mutation: create
  const createMutation = useCreateWorkflow({
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: queryKeys.approvalBuilder.workflowBuilder.all });
    },
  });

  return (
    <div>
      <DataTable data={data?.Data} totalRecords={data?.TotalRecords} />
      <Button onClick={() => createMutation.mutate(formData)}>Create</Button>
    </div>
  );
}
```

---

## 📋 Ringkasan: Checklist Membuat Endpoint Baru

| # | Layer | File yang Dibuat/Diubah | Tipe |
|---|-------|------------------------|------|
| 1 | **Server Model** | `Models/[Domain]/Requests/[Name]Request.cs` | Baru |
| 2 | **Server Model** | `Models/[Domain]/Responses/[Name]Response.cs` | Baru |
| 3 | **Server Repo** | `Data/[Domain]/I[Domain]Repository.cs` | Edit (tambah method) |
| 4 | **Server Repo** | `Data/[Domain]/[Domain]Repository.cs` | Edit (implement SP call) |
| 5 | **Server Service** | `Services/[Domain]/I[Domain]Service.cs` | Edit (tambah method) |
| 6 | **Server Service** | `Services/[Domain]/[Domain]Service.cs` | Edit (implement DataSet mapping) |
| 7 | **Server Controller** | `Controllers/Api/[Domain]Controller.cs` | Edit (tambah action method) |
| 8 | **Server DI** | `Program.cs` | Edit (jika domain baru) |
| 9 | **Client Types** | `npm run generate:dtos` | Auto-generate |
| 10 | **Client Endpoint** | `src/lib/api/endpoints.ts` | Edit |
| 11 | **Client QueryKey** | `src/lib/api/query-keys.ts` | Edit |
| 12 | **Client Service** | `src/services/[domain]/[name].service.ts` | Baru/Edit |
| 13 | **Client Hook** | `src/hooks-api/[domain]/queries/use-[name].ts` | Baru |
| 14 | **Client Hook** | `src/hooks-api/[domain]/mutations/[name].tsx` | Baru (jika mutasi) |
| 15 | **Client Page** | `src/pages/[Page]/index.page.tsx` | Edit (konsumsi hook) |

---

## 🔑 Aturan Penting

1. **Repository HANYA return `DataSet`** — tidak boleh return Response Model
2. **Service melakukan mapping** `DataSet` → Response Model menggunakan `Col_*` constants
3. **Semua API endpoint** menggunakan `[EncryptedPayload]` dan `JSend` response wrapper
4. **Client TIDAK pernah call API langsung** — harus melalui Service → Hook
5. **Types di-generate otomatis** dari OpenAPI spec server — jangan buat manual
6. **Column names TIDAK boleh di-hardcode** — gunakan `const` di Response Model
7. **Semua I/O harus async** (`async`/`await`)
