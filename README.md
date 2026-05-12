*Thinking...*

> **Building workflow steps**
> 
> I need to outline our build flow, starting with bootstrap tasks like setting up directories and manifest. Then, I’ll implement verification processes, moving into JSON schema setups and validator schemas.
> 
> I also need to focus on the audit ledger, ensuring it's append-only, and then shift towards API module development. Finally, I’ll tackle the various gates and finish with detailed reports and documentation for handoff. There are a lot of components to keep track of here!
> 
> **Organizing documentation and tasks**
> 
> I’m considering whether the documentation might already exist. For the tasks at hand, I need to address the Quality Debt Ledger and extract lessons learned, along with freezing the G1 kernel baseline. The user mentioned wanting a "Factory Kernel," but we might not need a UI for that right now. I’ll include the C2 leak scanner as a contract requirement for the future. 
> 
> I should structure the work units in “Phase lanes” to segment tasks effectively while ensuring each one has specific paths, even if the list remains sequential.
> 
> **Defining work units clearly**
> 
> I need to include the "C2 handoff" and set a "No edits" policy, while ensuring we cover the required fields. However, I worry that the Work Units may become overloaded with details. I’m thinking about possibly reducing the number to 30 instead of 39, to maintain manageability.
> 
> For the minimum, WU-001 should start with the Bootstrap Repo Control Plane, focusing on the manifest, policies, and basic scripts. I might want to include a minimal runner for scripts too, but that could make it quite large, so I’ll split the tasks better.
> 
> **Adjusting work unit budgets**
> 
> I’m considering making WU-001 include a fully implemented minimal manifest verifier and a basic non-secret check. The Work Unit file budget is set to a max of 8 files, but since WU-001 needs more, I might override this to 16 files for bootstrap purposes.
> 
> To keep the allowed paths concise, I could propose a "Bootstrap exception approved by C2" if this plan gets approved. Including a budget field might help communicate these adjustments, so I should also clarify that WU-001 and WU-002 can exceed the default. I'll break down the tasks accordingly to manage everything smoothly!
> 
> **Planning W/B8 commands and work units**
> 
> The user is asking for "W/B8 command checks," and it seems I can implement these using POSIX shell commands rather than existing scripts. For WU-003, I'll create scripts, but cross-platform compatibility is important, so I'll opt for Node commands instead. Initially, I’ll formulate W/B8 commands to run simply using Node or pnpm after the script creation.
> 
> For each work unit, I should specify "Primary commands" and then add a full W/B8 gate command after WU-030. I’ll clarify that from WU-001 to WU-006, the commands are direct since the complete wb8:gate won't be ready yet. That gives us a solid plan to follow!
> 
> **Designing work units and rules**
> 
> Starting from WU-025, I need to ensure that I run `pnpm wb8:gate -- --work-unit ...` alongside other commands, since the user requested specific commands for each Work Unit. I’ll outline that the "Factory Kernel" completion requires the passing of WU-001 through WU-034, which is important for organization.
> 
> I'll set up some preliminary rules, ensuring that each AI only sees assigned Work Units and referenced contracts without having access to the entire plan. Each Work Unit will have specific outputs listed for clarity, starting with creating a minimal repo framework and establishing governance for the root package.
> 
> **Developing work unit details**
> 
> I’m considering if I should include specific W/B8 commands in WU-002, like `test -f ...`, `find . -maxdepth 2 ...`, and `node -e require('./package.json')`, but I won’t add code directly. Scripts might fit better in WU-003.
> 
> For WU-002, it will focus on creating the core directory structure with placeholders, allowing for top-level directories and `.gitkeep` files, without any source implementation. I'll use checks to ensure there are no forbidden directories.
> 
> In WU-003, I’ll include bootstrap scripts to verify the manifest and paths for no secrets, incorporating potential package scripts as needed.
> 
> **Defining work unit scripts and outputs**
> 
> I need to create a script using built-in functions since the `tsx` dependency from WU-001 is available. This script will perform real checks, such as validating allowed roots, forbidden patterns, and an owner approval list, all while ensuring no secrets are exposed. For WU-004, I'll work on the Shared Kernel, focusing on canonical JSON and SHA256, with outputs like stable stringify and file hashes.
> 
> WU-005 will cover ID, time, result, and error primitives. For WU-006, I’ll address permissions and role-based access control (RBAC) primitives. Lastly, WU-007 is about establishing base contracts using JSON schema, potentially creating several contract files.
> 
> **Organizing work unit schemas and scripts**
> 
> I’m considering splitting the current tasks into two separate work units. WU-007 will focus on core entity schemas like Project, Requirement, WorkUnit, Artifact, and Evidence, while WU-008 will handle ThreadTrace, WB8, Owner, and Lesson schemas. I think a contract verifier command might be necessary for WU-008, and I'll also create a script for verifying contracts in WU-009 using Ajv.
> 
> For WU-008, I want to include scripts for contract verification, validating JSON schemas, and running tests. In WU-009, the focus will be on OpenAPI contract definitions for kernel APIs. Lastly, WU-010 might address the UI binding contract specifics.
> 
> **Defining audit and thread trace work units**
> 
> I want to incorporate minimal validators, such as an output binding ID parser, with the option to enforce fetch rules later. For WU-010, I plan to focus on the audit ledger, specifically an append-only core that handles append events, computes event hashes, and reads JSONL format. 
> 
> Moving to WU-011, it will be about creating a verifier and snapshot script for the ledger, ensuring chain verification while detecting any tampering. WU-012 will focus on the core model for ThreadTrace, with outputs related to the node and edge types. Lastly, WU-013 and WU-014 will handle the state machine validator and coverage engine, respectively, including a verification script.
> 
> **Structuring core models and validations**
> 
> I'm defining the outputs for coverage requirements and including a script with commands like `pnpm verify:threadtrace`. 
> 
> For WU-015, I'm considering the core model and validator for WorkUnit. It might be best placed in `packages/shared-kernel`, but we could also create it under `packages/threadtrace-core`. I want to ensure it can validate allowedPaths and somehow align with existing schemas.
> 
> Moving on to WU-016, I need to establish artifact and evidence core models with a hash verifier script. There's no artifacts core package yet, but adding a subdirectory might be permissible. Lastly, WU-017 focuses on the UI contract core, which includes a binding manifest parser and guards. I'll use the corresponding directory and contract paths for this.
> 
> **Defining API server and validation layers**
> 
> For WU-018, I'm focusing on creating an API server skeleton that will include an envelope for health and version checks. Allowed files like `apps/api-server/src/main.ts` help outline where to configure things like middleware for request IDs and error handling. I’m considering adding a `modules/system` directory, though it wasn't originally in the design. While it's a new subdirectory, this could still align with the allowedPaths. The output will include a Node HTTP app, health/version endpoints, and we’ll need to run commands like `pnpm typecheck` and `pnpm test -- api-server`.
> 
> Moving to WU-019, I'll establish middleware for authentication, session handling, and RBAC, utilizing appropriate roles and tests.
> 
> **Structuring API server components**
> 
> For WU-020, I'm focused on integrating audit middleware into the API server, allowing for event tracking on API calls. This will enable me to capture audit events with a test framework in place. 
> 
> In WU-021, I started outlining project and requirement modules but realized it might be too big. So, I'm splitting it into several work units. WU-021 will handle a storage repository abstraction, while WU-022 will focus on the project module, allowing endpoints like `POST /projects` and `GET` for project details. Lastly, WU-023 will center on the requirement API module, integrating with ThreadTrace as needed.
> 
> **Organizing API modules and testing structures**
> 
> For WU-024, I'm focusing on the ThreadTrace API module to manage operations like fetching graphs, validating events, and ensuring RBAC compliance. 
> 
> Next, WU-025 will involve the WorkUnit API module, where I'll streamline processes including planning and submitting work while enforcing allowed paths. 
> 
> Then there's WU-026, which will handle the Artifact/Evidence API module, allowing artifact registration and content verification. 
> 
> Lastly, WU-029 will create a skeleton for a worker queue with sandbox policies, ensuring secure path validation and no external execution. Overall, I'll ensure thorough tests for each module to maintain quality.
> 
> **Developing the WB8 Engine Components**
> 
> I’m creating a validation system for AI submission, comparing file lists against allowed ones and building artifact metadata. 
> 
> For WU-031, I'm focusing on the base decision/report model, including rules and reports. It’s essential to ensure that everything runs smoothly, so I'll run type checks and tests.
> 
> Next, WU-032 involves defining the scope and path for Gate G1, while WU-033 will deal with the contract aspects for Gate G2.
> 
> As I progress, I'll outline additional gates like ThreadTrace and security/privacy measures in upcoming tasks. It’s necessary to think about splitting the API module once the engine is set up properly.
> 
> **Organizing the WB8 Module Integration**
> 
> I’m thinking about WU-040, which involves orchestrating all gates and API server modules for WB8. This feels like a lot, so I'll break it down into WU-040 as an orchestrator CLI and WU-041 for the API server module specifically.
> 
> For the integration tests, WU-042 will focus on the project-to-requirement-to-thread-to-workunit flow, while WU-043 will verify the workflow submission process against artifact/evidence for WB8. 
> 
> WU-044 is set for full OpenAPI/API contracts comparison, and I’ll compile documentation in WU-045.
> 
> Lastly, WU-046 will handle snapshots, focusing on clarity while condensing each work unit for better presentation.
> 
> **Planning the Documentation Structure**
> 
> I need to consider keeping the final document around 15k words, while making sure it's not overly repetitive. To present the 46 work units (WUs), I'll think about using YAML-like blocks, but they might get too lengthy. Instead, using a combination of markdown headings and bullet points could work better.
> 
> Creating a table with columns like ID, Assignee, allowedPaths, Outputs, and WB8 commands sounds useful, but lengthy entries could be cumbersome. A numbered list might be a more straightforward approach. I also need to clearly define canonical scripts first since the exact commands like `pnpm test -- --run ...` might vary. I'll aim for a standard format for scripts using `pnpm typecheck`, `pnpm lint`, and `pnpm test -- <pattern>`, ensuring that commands remain consistent for practical use.
> 
> **Defining Test Commands**
> 
> I need to establish a "canonical test command" for our plan. Instead of using a `runInBand` option, I think it’s better to go with something like `pnpm test -- packages/shared-kernel`. This will help ensure efficiency since if the package script is `vitest run`, it will append arguments correctly.
> 
> Additionally, we should create specific commands like `pnpm test:contract`, `pnpm test:integration`, and `pnpm wb8:gate -- --work-unit WU-XXX`. For early work units (WUs), I want to run commands like `pnpm verify:manifest`, `pnpm verify:no-secrets`, `pnpm typecheck`, and `pnpm test`. 
> 
> Establishing a "no new dependencies" check with `pnpm verify:dependencies` is essential, too. I’ll also need to define the standard commands expected by the plan in the context of WU-003, then specify how they apply per each WU.
> 
> **Establishing Command Standards**
> 
> I’m compiling the necessary commands for our workflow, like `pnpm verify:manifest`, `pnpm verify:dependencies`, and others focusing on verifying various aspects including contracts and UI binding, as well as type checking and testing.
> 
> For WU-001 and WU-002, I’ll apply a "bootstrap check" until WU-003 is ready. The "Factory Kernel" won’t include frontends, so I have to limit allowedPaths to avoid interactions with UI components. I’m pondering over how to define suitable roles, including `AI-K00-SCAFFOLD` through `AI-K08-INTEGRATION`, and maybe each WU should reference these roles for clarity!
> 
> **Outlining the WorkUnit Plan**
> 
> I see a potential issue with "AI-K07-WB8" since it builds the W/B8 engine but requires independent checks. This is fine if we separate AI and human audits. Adding a "dependency order" called "dependsOn" could be really useful, even if the user didn’t specifically ask for it, so I'll include it in each WorkUnit.
> 
> Starting with the overall plan, I'll set it up to clarify boundaries, requirements, and roles. I'll also define milestones for better organization. Each WorkUnit will follow these guidelines to ensure clarity and accountability!
> 
> **Deciding on WorkUnits**
> 
> I need to finalize the exact number of WorkUnits. I think 44 should be sufficient, possibly even 40, as I want to avoid making it overly long. The prompt from C2 expects a comprehensive plan, so I’ll go for 42 detailed WorkUnits.
> 
> For "AllowedPaths," I should list directories rather than individual files, although I’m cautious that this might allow too much. Each WorkUnit will use specific subdirectories, starting with WU-001, which will focus on bootstrapping the root workspace. The outputs will include a root package with placeholder scripts that get defined later—perhaps not in WU-001 itself, but I’ll figure it out for WU-003.
> 
> **Outlining Workspace and WorkUnits**
> 
> I'm working on the workspace configuration for apps and packages. The environment example won’t have any real secrets. For the WB8 checks, I’m using Node.js scripts to validate the existence of certain files and properties in package.json, along with a directory check.
> 
> Then for **WU-002**, I'm defining a fixed directory skeleton, allowing directories like `.apex/manifest` and others. This WorkUnit may create multiple directories, acting as a bootstrap exception. The output will be a directory skeleton.
> 
> For **WU-003**, I'll allow specific files in `.apex/manifest` and `.apex/templates`, with outputs like `apex.manifest.json` and `path-policy.yaml`. 
> 
> Finally, **WU-004** focuses on package scripts, allowing `package.json` and certain verification scripts while ensuring we’re careful with which script locations we include.
> 
> **Defining Scripts and WorkUnits**
> 
> I'm considering whether to include `scripts/common/` and the exact scripts like `scripts/verify-manifest.ts`, `scripts/verify-no-secrets.ts`, `scripts/verify-dependencies.ts`, and `scripts/common.ts`. The output should contain scripts that perform actual checks.
> 
> For **WU-005**, it focuses on setting up a lint/typecheck/test harness, allowing files like `package.json`, `eslint.config.mjs`, and various test scripts. The goal is to create a test framework with outputs for `lint`, `typecheck`, and different test types.
> 
> As we move to later WorkUnits like **WU-006** to **WU-010**, I need to set up shared resources, including permissions and JSON schemas, which are essential for the project's structure and requirements.
> 
> **Defining Additional WorkUnits**
> 
> I need to define several new WorkUnits for the project. For **WU-011**, I'm focusing on a contract verifier along with fixtures, while **WU-012** encompasses the OpenAPI v1 kernel endpoints. Then, for **WU-013**, I'll create an event catalog and a UI Binding manifest baseline, which might include files like `event-catalog.v1.yaml`, `ui-binding.contract.v1.yaml`, and a script for verifying UI bindings.
> 
> As I progress, **WU-014 to WU-020** deal with audit functionalities and ThreadTrace models. Lastly, **WU-021 to WU-032** cover various API aspects, including health checks, authentication, storage, and auditing processes. I'm thinking these stages will set a solid foundation for the overall architecture.
> 
> **Outlining Additional WorkUnits**
> 
> I think I can define several more WorkUnits but might want to consider the overall length. For WorkUnit **WU-032**, I’ll create a worker queue skeleton and a path jail. Following that, **WU-033** handles artifact capture and submission validation. 
> 
> As I detail further, **WU-034** focuses on the WB8 engine base, and **WU-035** to **WU-041** breaks down the various gates for tasks, testing, security, UI binding, and project management. I'm considering splitting **WU-042** into two for clarity.
> 
> In total, I have 48 WorkUnits lined up — that feels a bit lengthy, but it could be manageable!
> 
> **Assessing WorkUnit Quantity and Commands**
> 
> I'm wondering if having 48 WorkUnits might be too many. Since the user mentioned "băm nhỏ," it feels like they're looking for thoroughness. I need to ensure that C2 has a complete plan, possibly including all 48 units.
> 
> For each WorkUnit, I plan to detail the "W/B8 commands" directly. Starting from WorkUnit **WU-043**, I can use commands like `pnpm wb8:gate -- --work-unit WU-xxx`, but for earlier units, I'll provide direct commands. Plus, I could introduce command bundles, like `WB8-COMMON` for commonly used commands, while being clear about specifics for each WorkUnit.
> 
> **Defining Command Bundles and Structuring WorkUnits**
> 
> I’m considering defining a command bundle, named `WB8-BUNDLE-COMMON`, to streamline the process in each WorkUnit. Each unit could include "WB8: WB8-COMMON + pnpm test -- packages/...". That seems manageable, and I’ll include the necessary commands directly for clarity.
> 
> I also want to present commands in a straightforward way, perhaps like this:
> 
> ```
> Lệnh W/B8:
>   - pnpm verify:manifest
>   - pnpm verify:no-secrets
>   - pnpm typecheck
>   - pnpm lint
>   - pnpm test -- packages/shared-kernel
> ```
> 
> Additionally, I should clarify allowedPaths for wider directories using globs and specify mandatory outputs. Finally, including the current date in the ID, like "2026-05-12", could help with tracking.
> 
> **Finalizing the Plan in Vietnamese**
> 
> I need to make sure to include the phrase "Không báo đã chạy nếu chưa chạy" to convey that things should only be reported if they’ve actually run. I'll draft the final plan in Vietnamese, making it assertive with a note that says, "Đây là kế hoạch, chưa phải báo cáo thực thi." 
> 
> At the start, I need a prompt to ensure "Mọi AI thi công chỉ nhận một WU, không nhận toàn bộ." 
> 
> I'll also verify that the "W/B8 command" uses `pnpm verify:dependencies`, which I didn’t include in previous plans. It should reference `dependency-policy` from D01 oddly enough. Potential inclusion of "external deps permitted" in WU-004 will add clarity, listing the necessary devDependencies like `typescript`, `eslint`, and `ajv`, while noting that no React is needed as this plan doesn't entail UI building—this keeps the scope focused!
> 
> **Refining Plan Details**
> 
> I think I need to clarify that C2's approval of the plan essentially greenlights the dependency allowlist. I'll include "Approved bootstrap deps" as part of WU-004. It seems `pnpm` is the package manager we’ll use, and there's no need for payment here. 
> 
> Now a potential issue is that W/B8 commands might not work before the `pnpm install` step. I’ll specify that the first command after WU-004 should be `pnpm install --frozen-lockfile` if a lockfile exists, or `pnpm install --lockfile-only` during WU-004 if not. 
> 
> Also important is that `pnpm-lock.yaml` should be included in the allowed paths for WU-004. This output will encompass the lockfile as well. I'll also mention that using frozen is good if the lockfile is created by AI, though WU-001 previously had no lockfile. Furthermore, I may need to allow `eslint.config.mjs` in WU-005, and I'll need to consider modifications to `package.json` for new scripts across several WUs. 
> 
> However, I’ll keep the default instruction of "no package changes" for others. Lastly, it's crucial to note that allowedPaths cannot include `package.json` in later WUs unless a script is added.
> 
> **Listing WorkUnits**
> 
> I’m organizing all the detailed WorkUnits for the project. Here’s what I have so far:
> 
> - **WU-001**: Root workspace bootstrap
> - **WU-002**: Directory skeleton
> - **WU-003**: Governance manifest/template pack
> - **WU-004**: Dependency & verification bootstrap
> - **WU-005**: Quality command harness
> - **WU-006**: Shared kernel hash canonical-json
> - **WU-007**: Shared kernel IDs, time, results, errors
> - **WU-008**: Shared kernel RBAC permissions
> - **WU-009**: Contract schemas A
> - **WU-010**: Contract schemas B
> - **WU-011**: Contract verifier
> 
> And I’ll continue listing through to **WU-048**, with each WorkUnit serving a specific purpose in this structured framework. It’s crucial to ensure clarity in each WU's definition!
> 
> **Drafting Commands for WorkUnits**
> 
> I need to specify that each WorkUnit (WU) has a blocked condition if it’s missing a previous dependency, which is good to clarify. Now, I want to draft the exact commands for each WU without repeating too much.
> 
> For **WU-006**, the commands would be:
> ```
> pnpm verify:manifest
> pnpm verify:dependencies
> pnpm verify:no-secrets
> pnpm typecheck
> pnpm lint
> pnpm test -- packages/shared-kernel/src/hash
> ```
> For **WU-014**, I’d use:
> ```
> pnpm test -- packages/audit-ledger
> pnpm verify:no-secrets
> pnpm typecheck
> pnpm lint
> ```
> And for **WU-021**, I can say:
> ```
> pnpm test -- apps/api-server/src/tests
> pnpm test:contract
> pnpm typecheck
> pnpm lint
> pnpm verify:no-secrets
> ```
> It's critical to ensure these commands are clear and purposeful as we proceed with the development.
> 
> **Setting Commands for WorkUnits**
> 
> For **WU-032**, I have the commands:
> ```
> pnpm test -- apps/worker
> pnpm verify:no-secrets
> ```
> For **WU-043**, it looks like:
> ```
> pnpm wb8:gate -- --work-unit WU-043 --self-test
> ```
> This self-test implementation could be useful during tests. I’m considering that each WorkUnit after WU-043 should also include:
> ```
> pnpm wb8:gate -- --work-unit WU-XXX
> ```
> As for earlier WUs, once the orchestrator is in place, W/B8 could rerun past WorkUnits.
> 
> I also need to outline allowed paths for output reports. The AI shouldn't modify reports directly; it should only write. Specifically, `reports/` should not generally be included in allowed paths, except maybe for WU-048 documentation. Plus, I need to clarify that “data” can be allowed at runtime but not code, focusing on OpenAPI kernel endpoints with all API paths, while leaving out detailed outputs.
> 
> **Finalizing WorkUnit Specifications**
> 
> It seems that for WU-045 and WU-046, I shouldn't have to adjust the code—the tests should catch any issues. If a test fails, the defects will be noted. For WU-047, the "API route inventory script" will need to read the app code and OpenAPI specs. That’s good since I can add the `scripts/verify-contracts.ts` update and link it with `tests/contract`.
> 
> For WU-048, the "baseline freeze" likely won’t involve coding, just documentation and report templates. The AI can run `pnpm audit:snapshot`, but it won’t generate an actual snapshot.
> 
> I want to set clear "hard blocks" at the top, including: 
> 
> - No AI can change the allowedPaths of its WorkUnit. 
> - If a W/B8 command is missing, it should be marked as `BLOCKED_DEPENDENCY_MISSING`.
> - If the test script is absent due to a prior WorkUnit, it should block without creating anything ad hoc.
> 
> Lastly, for each WorkUnit, I’ll include the required fields: "Giao cho ai", "allowedPaths", "Đầu ra bắt buộc", and "Lệnh kiểm định W/B8", adding "Phụ thuộc" as well while keeping the same labels.

# AF-G1-WU-PLAN-001  
# Danh sách Kế hoạch WorkUnit xây dựng **Factory Kernel**

**Owner:** C2  
**Trạng thái:** Bản kế hoạch thi công — **chưa phải báo cáo đã thực thi**  
**Phạm vi:** Factory Kernel Giai đoạn 1  
**Không bao gồm trong plan này:** Web Factory UI đầy đủ, customer-web marketplace, payment live, production deployment, external AI/provider integration.

---

## 0. Luật vận hành bắt buộc trước khi giao cho AI thi công

Mỗi AI thi công **chỉ được nhận 1 WorkUnit tại một thời điểm**.

AI thi công không được nhận toàn bộ kiến trúc D01/D02/D03 nếu không cần thiết. Khi giao việc, C2 chỉ đưa:

```text
1. WorkUnit hiện tại
2. Các file contract/schema liên quan
3. Definition of Done liên quan
4. Quy tắc cấm: không sửa ngoài allowedPaths
```

---

## 0.1. Quy tắc không báo khống

Mọi WorkUnit khi nộp phải có:

```text
AI Submission Packet
Danh sách file thay đổi
Hash SHA-256 của file thay đổi
Lệnh đã chạy
Exit code
Evidence ID hoặc log artifact
Known limitations nếu có
```

AI thi công **không được nói**:

```text
Đã xong
Đã verify
Rất tốt
Không lỗi
Chắc chắn 100%
```

nếu không có evidence.

---

## 0.2. Quy tắc nếu thiếu dữ liệu

Nếu AI thi công thấy thiếu file, thiếu dependency, thiếu script, thiếu contract, thiếu schema, hoặc WorkUnit quá lớn, phải trả đúng một trong các trạng thái:

```text
BLOCKED_DEPENDENCY_MISSING
BLOCKED_NEEDS_C2_APPROVAL
WORKUNIT_TOO_LARGE_NEEDS_SPLIT
BLOCKED_OUT_OF_SCOPE_NEEDS_C2_APPROVAL
```

Không được tự bịa đường vòng.

---

## 0.3. Quy tắc allowedPaths

`allowedPaths` là hàng rào cứng.

Nếu WorkUnit chỉ cho sửa:

```text
packages/shared-kernel/src/hash/
```

thì AI không được sửa:

```text
apps/api-server/
contracts/
README.md
package.json
```

trừ khi các path đó được ghi rõ trong cùng WorkUnit.

---

## 0.4. Quy tắc W/B8

W/B8 độc lập kiểm từng WorkUnit.

Nếu lệnh kiểm định chưa tồn tại vì phụ thuộc WorkUnit trước chưa hoàn thành, W/B8 phải trả:

```text
WB8_BLOCKED_DEPENDENCY_MISSING
```

Không được đánh pass giả.

---

# 1. Bảng vai trò AI thi công

| Mã vai trò | Tên vai trò | Nhiệm vụ |
|---|---|---|
| `AI-K00-SCAFFOLD` | Bootstrap AI | Tạo khung repo, manifest, policy |
| `AI-K01-CONTRACT` | Contract AI | Schema, OpenAPI, binding, event catalog |
| `AI-K02-SHARED` | Shared Kernel AI | Hash, ID, Result, RBAC, utilities |
| `AI-K03-AUDIT` | Audit Ledger AI | Append-only ledger, hash chain, snapshot |
| `AI-K04-TRACE` | ThreadTrace AI | Graph, state machine, coverage |
| `AI-K05-API` | API Kernel AI | API server, middleware, modules |
| `AI-K06-WORKER` | Worker AI | Queue, sandbox, path jail, submission capture |
| `AI-K07-WB8-BUILDER` | W/B8 Engine Builder | Xây engine kiểm định, không tự duyệt code mình viết |
| `AI-K08-INTEGRATION` | Integration Test AI | Test liên thông, regression, parity |
| `WB8-AUDITOR` | Kiểm định độc lập | Chạy gate, tạo report, reject/approve theo rulebook |

**Luật:** `AI-K07-WB8-BUILDER` được viết W/B8 engine nhưng **không được tự approve** engine đó. Phải có `WB8-AUDITOR` độc lập kiểm lại.

---

# 2. Mốc lớn của kế hoạch

```text
M0 — Repo Control Plane
  WU-001 → WU-005

M1 — Shared Kernel + Contracts
  WU-006 → WU-013

M2 — Audit + ThreadTrace + Artifact Core
  WU-014 → WU-020

M3 — API Factory Kernel
  WU-021 → WU-031

M4 — Worker Kernel
  WU-032 → WU-033

M5 — W/B8 Engine
  WU-034 → WU-044

M6 — Integration + Freeze
  WU-045 → WU-048
```

---

# 3. Danh sách WorkUnit chi tiết

---

# WU-001 — Root Workspace Bootstrap

## Giao cho ai?

```text
AI-K00-SCAFFOLD
```

## Phụ thuộc

```text
Không có
```

## Phạm vi được phép sửa — allowedPaths

```text
package.json
pnpm-workspace.yaml
tsconfig.base.json
.env.example
.gitignore
README.md
OWNER_APPROVAL.md
.apex/locks/stage-01.lock.yaml
```

## Đầu ra bắt buộc

AI phải tạo khung root tối thiểu:

```text
1. package.json đánh dấu private true.
2. pnpm-workspace.yaml khai báo apps/* và packages/*.
3. tsconfig.base.json dùng chung cho TypeScript.
4. .env.example không chứa secret thật.
5. .gitignore có data/runtime, data/sqlite, reports generated, node_modules.
6. README.md mô tả đây là Apex Factory G1 Kernel.
7. OWNER_APPROVAL.md nêu mọi quyết định cuối thuộc C2.
8. .apex/locks/stage-01.lock.yaml ghi scope G1 đang khóa.
```

Không được tạo code runtime.  
Không được thêm dependency ngoài package bootstrap tối thiểu.

## Lệnh kiểm định của W/B8

```bash
node -e "const fs=require('fs'); for (const f of ['package.json','pnpm-workspace.yaml','tsconfig.base.json','.env.example','.gitignore','README.md','OWNER_APPROVAL.md','.apex/locks/stage-01.lock.yaml']) { if (!fs.existsSync(f)) { console.error('missing', f); process.exit(1); } }"

node -e "const p=require('./package.json'); if (p.private !== true) { console.error('package.json must set private=true'); process.exit(1); }"

node -e "const fs=require('fs'); const env=fs.readFileSync('.env.example','utf8'); if (/sk-|api[_-]?key\s*=.+[A-Za-z0-9]{16,}|password\s*=\s*[^\\n]+/i.test(env)) { console.error('possible real secret in .env.example'); process.exit(1); }"
```

---

# WU-002 — Fixed Directory Skeleton

## Giao cho ai?

```text
AI-K00-SCAFFOLD
```

## Phụ thuộc

```text
WU-001
```

## Phạm vi được phép sửa — allowedPaths

```text
.apex/manifest/
.apex/templates/
docs/stage-01/
docs/adr/
docs/diagrams/
contracts/openapi/
contracts/binding/
contracts/events/
contracts/schemas/
contracts/rules/
apps/api-server/
apps/worker/
packages/shared-kernel/
packages/audit-ledger/
packages/threadtrace-core/
packages/ui-contract-core/
packages/web-factory-core/
packages/wb8-engine/
scripts/
tests/fixtures/
tests/contract/
tests/integration/
tests/e2e/
reports/ai-submissions/
reports/wb8/
reports/threadtrace/
reports/audit/
data/runtime/
data/artifacts/
data/ledger/
data/sqlite/
data/quarantine/
```

## Đầu ra bắt buộc

Tạo cây thư mục chuẩn theo D01, nhưng chỉ được tạo:

```text
1. Thư mục.
2. File .gitkeep nếu cần giữ thư mục rỗng.
3. README.md ngắn trong package/app nếu cần.
```

Không được viết implementation logic ở WorkUnit này.

Không được tạo các thư mục cấm:

```text
tmp/
temp/
backup/
old/
final/
final2/
misc/
demo2/
test2/
```

## Lệnh kiểm định của W/B8

```bash
node -e "const fs=require('fs'); const dirs=['.apex/manifest','docs/stage-01','contracts/openapi','contracts/binding','contracts/schemas','apps/api-server','apps/worker','packages/shared-kernel','packages/audit-ledger','packages/threadtrace-core','packages/ui-contract-core','packages/wb8-engine','scripts','tests/contract','tests/integration','reports/wb8','data/artifacts','data/ledger','data/quarantine']; for (const d of dirs) { if (!fs.existsSync(d) || !fs.statSync(d).isDirectory()) { console.error('missing dir', d); process.exit(1); } }"

node -e "const fs=require('fs'); const bad=['tmp','temp','backup','old','final','final2','misc','demo2','test2']; const found=[]; function walk(p){ for(const x of fs.readdirSync(p,{withFileTypes:true})){ if(['node_modules','.git'].includes(x.name)) continue; const full=p+'/'+x.name; if(x.isDirectory()){ if(bad.includes(x.name)) found.push(full); walk(full); } } } walk('.'); if(found.length){ console.error('forbidden dirs', found); process.exit(1); }"
```

---

# WU-003 — Governance Manifest & Template Pack

## Giao cho ai?

```text
AI-K00-SCAFFOLD
```

## Phụ thuộc

```text
WU-001
WU-002
```

## Phạm vi được phép sửa — allowedPaths

```text
.apex/manifest/apex.manifest.json
.apex/manifest/path-policy.yaml
.apex/manifest/dependency-policy.yaml
.apex/manifest/stage-01-scope.yaml
.apex/manifest/forbidden-patterns.yaml
.apex/templates/workunit.template.yaml
.apex/templates/ai-submission.template.yaml
.apex/templates/wb8-report.template.yaml
.apex/templates/owner-decision.template.yaml
```

## Đầu ra bắt buộc

Tạo bộ governance tối thiểu:

```text
1. apex.manifest.json có allowedRoots, runtimeOnlyRoots, forbiddenRootPatterns.
2. path-policy.yaml mô tả root/path được phép.
3. dependency-policy.yaml chứa allowlist dependency G1.
4. stage-01-scope.yaml khóa scope Factory Kernel.
5. forbidden-patterns.yaml chứa thư mục, text, secret pattern cấm.
6. Template WorkUnit.
7. Template AI Submission Packet.
8. Template W/B8 report.
9. Template Owner Decision.
```

`dependency-policy.yaml` phải tách:

```text
runtimeDependencies
devDependencies
blockedDependencies
ownerApprovalRequired
```

## Lệnh kiểm định của W/B8

```bash
node -e "const fs=require('fs'); JSON.parse(fs.readFileSync('.apex/manifest/apex.manifest.json','utf8'));"

node -e "const fs=require('fs'); const files=['.apex/manifest/path-policy.yaml','.apex/manifest/dependency-policy.yaml','.apex/manifest/stage-01-scope.yaml','.apex/manifest/forbidden-patterns.yaml','.apex/templates/workunit.template.yaml','.apex/templates/ai-submission.template.yaml','.apex/templates/wb8-report.template.yaml','.apex/templates/owner-decision.template.yaml']; for (const f of files) { const s=fs.readFileSync(f,'utf8'); if (!s.trim()) { console.error('empty file', f); process.exit(1); } }"

node -e "const fs=require('fs'); const m=JSON.parse(fs.readFileSync('.apex/manifest/apex.manifest.json','utf8')); for (const k of ['allowedRoots','runtimeOnlyRoots','forbiddenRootPatterns','ownerApprovalRequiredFor']) { if (!Array.isArray(m[k])) { console.error('manifest missing array', k); process.exit(1); } }"
```

---

# WU-004 — Dependency & Verification Bootstrap

## Giao cho ai?

```text
AI-K00-SCAFFOLD
```

## Phụ thuộc

```text
WU-003
```

## Phạm vi được phép sửa — allowedPaths

```text
package.json
pnpm-lock.yaml
scripts/common.ts
scripts/verify-manifest.ts
scripts/verify-dependencies.ts
scripts/verify-no-secrets.ts
```

## Đầu ra bắt buộc

Tạo bootstrap kiểm định thật, không giả pass:

```text
1. package.json có scripts:
   - verify:manifest
   - verify:dependencies
   - verify:no-secrets

2. Dev dependencies chỉ nằm trong dependency-policy allowlist.

3. verify-manifest.ts:
   - Đọc .apex/manifest/apex.manifest.json.
   - Kiểm allowedRoots tồn tại.
   - Kiểm không có forbidden root.

4. verify-dependencies.ts:
   - Đọc package.json.
   - So sánh dependencies/devDependencies với dependency-policy.
   - Fail nếu dependency ngoài allowlist.

5. verify-no-secrets.ts:
   - Scan source/config/doc cơ bản.
   - Bỏ qua node_modules, .git, data/runtime nếu policy cho phép.
   - Fail khi thấy pattern secret rõ ràng.
```

Dependency bootstrap được phép nếu có trong `dependency-policy.yaml`:

```text
typescript
tsx
vitest
@types/node
eslint
@eslint/js
typescript-eslint
yaml
ajv
```

Không được thêm React, Fastify, Express, Prisma, Stripe, cloud SDK trong WorkUnit này.

## Lệnh kiểm định của W/B8

```bash
pnpm install --frozen-lockfile
pnpm verify:manifest
pnpm verify:dependencies
pnpm verify:no-secrets
```

---

# WU-005 — Quality Command Harness

## Giao cho ai?

```text
AI-K00-SCAFFOLD
```

## Phụ thuộc

```text
WU-004
```

## Phạm vi được phép sửa — allowedPaths

```text
package.json
eslint.config.mjs
tsconfig.base.json
tests/fixtures/smoke/
tests/contract/smoke.test.ts
tests/integration/smoke.test.ts
```

## Đầu ra bắt buộc

Bổ sung command harness:

```text
1. pnpm typecheck
2. pnpm lint
3. pnpm test
4. pnpm test:contract
5. pnpm test:integration
```

Smoke test được phép đơn giản nhưng phải test thật:

```text
- contract smoke đọc được manifest.
- integration smoke kiểm runtime chưa có forbidden dirs.
```

Không được tạo test luôn pass bằng `expect(true).toBe(true)` nếu không kiểm artifact thật.

## Lệnh kiểm định của W/B8

```bash
pnpm verify:manifest
pnpm verify:dependencies
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test
pnpm test:contract
pnpm test:integration
```

---

# WU-006 — Shared Kernel: Canonical JSON & SHA-256 Hash

## Giao cho ai?

```text
AI-K02-SHARED
```

## Phụ thuộc

```text
WU-005
```

## Phạm vi được phép sửa — allowedPaths

```text
packages/shared-kernel/src/canonical-json/
packages/shared-kernel/src/hash/
packages/shared-kernel/src/index.ts
packages/shared-kernel/README.md
packages/shared-kernel/src/hash/hash.test.ts
packages/shared-kernel/src/canonical-json/canonical-json.test.ts
```

## Đầu ra bắt buộc

Tạo utility lõi:

```text
1. canonicalJson(value):
   - Sắp xếp key ổn định.
   - Không phụ thuộc thứ tự object đầu vào.
   - Reject undefined/function/symbol nếu không serialize được.

2. sha256Text(text)
3. sha256Buffer(buffer)
4. sha256File(path)
5. hashCanonicalJson(value)
6. Unit test chứng minh:
   - Hai object cùng nội dung khác thứ tự key cho cùng hash.
   - Nội dung khác cho hash khác.
```

Không được thêm dependency mới.

## Lệnh kiểm định của W/B8

```bash
pnpm verify:manifest
pnpm verify:dependencies
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- packages/shared-kernel/src/hash
pnpm test -- packages/shared-kernel/src/canonical-json
```

---

# WU-007 — Shared Kernel: IDs, Time, Result, Errors

## Giao cho ai?

```text
AI-K02-SHARED
```

## Phụ thuộc

```text
WU-006
```

## Phạm vi được phép sửa — allowedPaths

```text
packages/shared-kernel/src/ids/
packages/shared-kernel/src/time/
packages/shared-kernel/src/result/
packages/shared-kernel/src/errors/
packages/shared-kernel/src/index.ts
packages/shared-kernel/src/ids/ids.test.ts
packages/shared-kernel/src/time/time.test.ts
packages/shared-kernel/src/result/result.test.ts
packages/shared-kernel/src/errors/errors.test.ts
```

## Đầu ra bắt buộc

Tạo primitive chuẩn:

```text
1. ID validators:
   - ProjectId
   - ThreadId
   - RequirementId
   - WorkUnitId
   - ArtifactId
   - EvidenceId
   - DefectId
   - Wb8RunId
   - OwnerDecisionId
   - LessonId

2. Time utility:
   - nowIso()
   - assertIsoTimestamp()

3. Result type:
   - ok(data)
   - err(code, messageVi, details?)

4. Error code constants:
   - APEX_TRACE_MISSING
   - APEX_TRACE_BROKEN
   - APEX_BINDING_UNKNOWN
   - APEX_CONTRACT_DRIFT
   - APEX_FORBIDDEN_PATH
   - APEX_EVIDENCE_MISSING
   - APEX_ARTIFACT_HASH_MISMATCH
   - APEX_OWNER_APPROVAL_REQUIRED
   - APEX_WB8_REJECTED
   - APEX_SECRET_DETECTED
   - APEX_SCOPE_VIOLATION
```

## Lệnh kiểm định của W/B8

```bash
pnpm verify:dependencies
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- packages/shared-kernel/src/ids
pnpm test -- packages/shared-kernel/src/time
pnpm test -- packages/shared-kernel/src/result
pnpm test -- packages/shared-kernel/src/errors
```

---

# WU-008 — Shared Kernel: Permissions & RBAC

## Giao cho ai?

```text
AI-K02-SHARED
```

## Phụ thuộc

```text
WU-007
```

## Phạm vi được phép sửa — allowedPaths

```text
packages/shared-kernel/src/permissions/
packages/shared-kernel/src/index.ts
packages/shared-kernel/src/permissions/permissions.test.ts
```

## Đầu ra bắt buộc

Tạo RBAC primitive:

```text
1. Roles:
   - guest
   - customer
   - operator
   - owner_c2
   - ai_worker
   - wb8_auditor
   - system

2. Permission helpers:
   - hasRole(actor, role)
   - assertRole(actor, allowedRoles)
   - canAccessProject(actor, project)
   - canUsePort(actor, portName)

3. Test bắt buộc:
   - ai_worker không được owner decision.
   - customer không được audit full.
   - wb8_auditor không được sửa code/module.
   - owner_c2 có quyền quyết định cuối.
```

## Lệnh kiểm định của W/B8

```bash
pnpm verify:dependencies
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- packages/shared-kernel/src/permissions
```

---

# WU-009 — Contract Schemas Set A: Project, Requirement, WorkUnit, Artifact, Evidence

## Giao cho ai?

```text
AI-K01-CONTRACT
```

## Phụ thuộc

```text
WU-008
```

## Phạm vi được phép sửa — allowedPaths

```text
contracts/schemas/project.schema.json
contracts/schemas/requirement.schema.json
contracts/schemas/workunit.schema.json
contracts/schemas/artifact.schema.json
contracts/schemas/evidence.schema.json
tests/fixtures/projects/
tests/fixtures/requirements/
tests/fixtures/workunits/
tests/fixtures/artifacts/
tests/fixtures/evidence/
```

## Đầu ra bắt buộc

Tạo JSON Schema cho:

```text
1. Project
2. Requirement
3. WorkUnit
4. Artifact
5. Evidence
```

Mỗi schema phải có:

```text
schemaVersion
required fields
id format pattern
createdAt/updatedAt ISO
status enum nếu có
```

Fixtures phải có:

```text
valid example
invalid example
```

Không được sửa implementation code.

## Lệnh kiểm định của W/B8

```bash
pnpm verify:manifest
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
node -e "const fs=require('fs'); for (const f of ['contracts/schemas/project.schema.json','contracts/schemas/requirement.schema.json','contracts/schemas/workunit.schema.json','contracts/schemas/artifact.schema.json','contracts/schemas/evidence.schema.json']) JSON.parse(fs.readFileSync(f,'utf8'));"
```

---

# WU-010 — Contract Schemas Set B: ThreadTrace, WB8, Owner Decision, Lesson, Preview

## Giao cho ai?

```text
AI-K01-CONTRACT
```

## Phụ thuộc

```text
WU-009
```

## Phạm vi được phép sửa — allowedPaths

```text
contracts/schemas/threadtrace.schema.json
contracts/schemas/wb8-run.schema.json
contracts/schemas/owner-decision.schema.json
contracts/schemas/lesson.schema.json
contracts/schemas/preview.schema.json
tests/fixtures/threadtrace/
tests/fixtures/wb8/
tests/fixtures/owner-decisions/
tests/fixtures/lessons/
tests/fixtures/previews/
```

## Đầu ra bắt buộc

Tạo schema cho:

```text
1. ThreadTrace graph:
   - nodes
   - edges
   - coverage
   - status

2. WB8 run:
   - runId
   - gates
   - rules
   - decision
   - evidenceRefs

3. Owner decision:
   - decisionType
   - targetType
   - targetId
   - decision
   - owner actor

4. Lesson:
   - source defect/rejection
   - approved status

5. Preview:
   - previewId
   - projectId
   - status
   - artifactRefs
```

Preview chỉ là schema nền. Không implement Web Factory trong WorkUnit này.

## Lệnh kiểm định của W/B8

```bash
pnpm verify:manifest
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
node -e "const fs=require('fs'); for (const f of ['contracts/schemas/threadtrace.schema.json','contracts/schemas/wb8-run.schema.json','contracts/schemas/owner-decision.schema.json','contracts/schemas/lesson.schema.json','contracts/schemas/preview.schema.json']) JSON.parse(fs.readFileSync(f,'utf8'));"
```

---

# WU-011 — Contract Verifier

## Giao cho ai?

```text
AI-K01-CONTRACT
```

## Phụ thuộc

```text
WU-009
WU-010
```

## Phạm vi được phép sửa — allowedPaths

```text
package.json
scripts/verify-contracts.ts
tests/contract/schema-validation.test.ts
tests/fixtures/
```

## Đầu ra bắt buộc

Tạo command:

```text
pnpm verify:contracts
```

Nhiệm vụ:

```text
1. Load tất cả JSON schema trong contracts/schemas.
2. Validate schema JSON parse được.
3. Validate fixtures valid phải pass.
4. Validate fixtures invalid phải fail.
5. Fail nếu schema thiếu schemaVersion.
```

Không được sửa schema trong WorkUnit này, trừ khi lỗi nhỏ do chính test chỉ ra và nằm trong allowedPaths?  
Vì schema không thuộc allowedPaths, nếu cần sửa schema phải tạo WorkUnit sửa riêng hoặc trả `BLOCKED_NEEDS_C2_APPROVAL`.

## Lệnh kiểm định của W/B8

```bash
pnpm verify:manifest
pnpm verify:dependencies
pnpm verify:contracts
pnpm test:contract
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
```

---

# WU-012 — OpenAPI v1 Kernel Contract

## Giao cho ai?

```text
AI-K01-CONTRACT
```

## Phụ thuộc

```text
WU-011
```

## Phạm vi được phép sửa — allowedPaths

```text
contracts/openapi/apex-api.v1.yaml
tests/contract/api-openapi.test.ts
```

## Đầu ra bắt buộc

Tạo OpenAPI contract cho Kernel API subset:

```text
1. GET  /api/v1/health
2. GET  /api/v1/version
3. POST /api/v1/auth/login
4. POST /api/v1/auth/logout
5. GET  /api/v1/session/me

6. POST /api/v1/projects
7. GET  /api/v1/projects
8. GET  /api/v1/projects/{projectId}
9. PATCH /api/v1/projects/{projectId}
10. POST /api/v1/projects/{projectId}/freeze-spec

11. POST /api/v1/projects/{projectId}/requirements/intake
12. GET  /api/v1/projects/{projectId}/requirements
13. PATCH /api/v1/requirements/{requirementId}
14. POST /api/v1/requirements/{requirementId}/approve
15. POST /api/v1/requirements/{requirementId}/reject
16. POST /api/v1/requirements/{requirementId}/clarify

17. GET  /api/v1/projects/{projectId}/threadtrace
18. GET  /api/v1/threadtrace/{threadId}
19. GET  /api/v1/threadtrace/{threadId}/coverage
20. POST /api/v1/threadtrace/{threadId}/events
21. POST /api/v1/threadtrace/{threadId}/edges
22. POST /api/v1/threadtrace/{threadId}/validate

23. POST /api/v1/projects/{projectId}/workunits/plan
24. GET  /api/v1/workunits/{workUnitId}
25. POST /api/v1/workunits/{workUnitId}/claim
26. POST /api/v1/workunits/{workUnitId}/submit
27. POST /api/v1/workunits/{workUnitId}/return-to-author
28. POST /api/v1/workunits/{workUnitId}/close

29. POST /api/v1/artifacts
30. GET  /api/v1/artifacts/{artifactId}
31. GET  /api/v1/artifacts/{artifactId}/content
32. POST /api/v1/artifacts/{artifactId}/verify

33. POST /api/v1/evidence
34. GET  /api/v1/evidence/{evidenceId}

35. POST /api/v1/wb8/runs
36. GET  /api/v1/wb8/runs/{runId}
37. POST /api/v1/wb8/runs/{runId}/decision
38. GET  /api/v1/wb8/runs/{runId}/evidence-index
39. POST /api/v1/wb8/runs/{runId}/rerun

40. GET  /api/v1/owner/pending-decisions
41. POST /api/v1/owner/decisions
42. GET  /api/v1/owner/decisions/{decisionId}

43. GET  /api/v1/audit/events
44. GET  /api/v1/audit/chain/verify
45. POST /api/v1/audit/snapshots

46. POST /api/v1/projects/{projectId}/lessons/extract
47. GET  /api/v1/lessons
48. POST /api/v1/lessons/{lessonId}/approve
```

Mọi response phải dùng envelope:

```text
Success: { ok: true, data, meta }
Error:   { ok: false, error, meta }
```

## Lệnh kiểm định của W/B8

```bash
pnpm verify:contracts
pnpm test:contract
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
```

---

# WU-013 — Event Catalog & UI Binding Baseline

## Giao cho ai?

```text
AI-K01-CONTRACT
```

## Phụ thuộc

```text
WU-012
```

## Phạm vi được phép sửa — allowedPaths

```text
contracts/events/event-catalog.v1.yaml
contracts/binding/ui-binding.contract.v1.yaml
packages/ui-contract-core/src/binding-manifest/
packages/ui-contract-core/src/guards/
packages/ui-contract-core/src/ports/
packages/ui-contract-core/src/index.ts
scripts/verify-ui-binding.ts
tests/contract/ui-binding-contract.test.ts
```

## Đầu ra bắt buộc

Tạo baseline cho binding, dù chưa xây UI:

```text
1. event-catalog.v1.yaml:
   - PROJECT_CREATED
   - REQUIREMENT_INTAKED
   - THREADTRACE_UPDATED
   - WORKUNIT_PLANNED
   - WORKUNIT_SUBMITTED
   - ARTIFACT_REGISTERED
   - EVIDENCE_REGISTERED
   - WB8_RUN_STARTED
   - WB8_RUN_DECIDED
   - OWNER_DECISION_CREATED
   - LESSON_EXTRACTED

2. ui-binding.contract.v1.yaml:
   - app customer-web: chỉ khai báo visibility và allowedPorts, chưa build UI.
   - app c2-console: chỉ khai báo visibility và allowedPorts, chưa build UI.
   - Không được tạo apps/customer-web hoặc apps/c2-console code.

3. packages/ui-contract-core:
   - parse binding manifest.
   - validate bindingId format.
   - validate role/port consistency.

4. scripts/verify-ui-binding.ts:
   - fail nếu binding ID trùng.
   - fail nếu app customer dùng owner-only port.
```

## Lệnh kiểm định của W/B8

```bash
pnpm verify:contracts
pnpm verify:ui-binding
pnpm test:contract
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
```

---

# WU-014 — Audit Ledger: Append-Only Hash Chain Core

## Giao cho ai?

```text
AI-K03-AUDIT
```

## Phụ thuộc

```text
WU-006
WU-007
WU-013
```

## Phạm vi được phép sửa — allowedPaths

```text
packages/audit-ledger/src/append-only/
packages/audit-ledger/src/hash-chain/
packages/audit-ledger/src/index.ts
packages/audit-ledger/README.md
packages/audit-ledger/src/append-only/append-only.test.ts
packages/audit-ledger/src/hash-chain/hash-chain.test.ts
```

## Đầu ra bắt buộc

Tạo audit ledger core:

```text
1. LedgerEvent type.
2. computePayloadHash(payload).
3. computeEventHash(eventWithoutHash).
4. appendEvent(filePath, eventPayload):
   - Đọc prevHash từ event cuối.
   - Tạo seq mới.
   - Ghi JSONL append-only.
5. Không cho sửa event cũ.
6. Unit test:
   - append 3 event seq tăng.
   - prevHash nối đúng.
   - thay payload làm verify fail ở WU sau.
```

Không được ghi vào data/ledger thật trong test nếu không dùng temp test fixture.

## Lệnh kiểm định của W/B8

```bash
pnpm verify:manifest
pnpm verify:dependencies
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- packages/audit-ledger
```

---

# WU-015 — Audit Ledger Verifier & Snapshot Script

## Giao cho ai?

```text
AI-K03-AUDIT
```

## Phụ thuộc

```text
WU-014
```

## Phạm vi được phép sửa — allowedPaths

```text
packages/audit-ledger/src/ledger-reader/
packages/audit-ledger/src/ledger-verifier/
packages/audit-ledger/src/index.ts
scripts/audit-snapshot.ts
package.json
reports/audit/snapshots/.gitkeep
packages/audit-ledger/src/ledger-verifier/ledger-verifier.test.ts
```

## Đầu ra bắt buộc

Tạo:

```text
1. readLedger(filePath)
2. verifyLedgerChain(events)
3. detect:
   - seq gap
   - prevHash mismatch
   - eventHash mismatch
   - malformed JSON line

4. pnpm audit:snapshot:
   - tạo snapshot metadata.
   - không ghi claim pass nếu chain fail.
```

## Lệnh kiểm định của W/B8

```bash
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- packages/audit-ledger
pnpm audit:snapshot -- --dry-run
```

---

# WU-016 — ThreadTrace Core: Model & Graph Builder

## Giao cho ai?

```text
AI-K04-TRACE
```

## Phụ thuộc

```text
WU-006
WU-007
WU-010
```

## Phạm vi được phép sửa — allowedPaths

```text
packages/threadtrace-core/src/model/
packages/threadtrace-core/src/graph/
packages/threadtrace-core/src/builder/
packages/threadtrace-core/src/index.ts
packages/threadtrace-core/README.md
packages/threadtrace-core/src/model/threadtrace-model.test.ts
packages/threadtrace-core/src/graph/threadtrace-graph.test.ts
packages/threadtrace-core/src/builder/threadtrace-builder.test.ts
```

## Đầu ra bắt buộc

Tạo ThreadTrace graph primitive:

```text
1. Node types:
   - INTENT
   - REQUIREMENT
   - SPEC_FRAGMENT
   - UI_SCREEN
   - UI_COMPONENT
   - UI_BINDING
   - API_PORT
   - DATA_ENTITY
   - WORK_UNIT
   - ARTIFACT
   - TEST_CASE
   - EVIDENCE
   - DEFECT
   - OWNER_DECISION
   - CUSTOMER_FEEDBACK
   - LESSON

2. Edge types:
   - DERIVES_FROM
   - IMPLEMENTS
   - BINDS_TO
   - USES_ENTITY
   - ASSIGNED_TO
   - PRODUCES
   - TESTED_BY
   - EVIDENCED_BY
   - REJECTED_BY
   - FIXES
   - SUPERSEDES
   - APPROVED_BY
   - EXTRACTS_LESSON

3. createThreadTrace(projectId, rootIntent)
4. addNode()
5. addEdge()
6. detect orphan node
7. detect duplicate nodeId
```

## Lệnh kiểm định của W/B8

```bash
pnpm verify:contracts
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- packages/threadtrace-core/src/model
pnpm test -- packages/threadtrace-core/src/graph
pnpm test -- packages/threadtrace-core/src/builder
```

---

# WU-017 — ThreadTrace State Machine Validator

## Giao cho ai?

```text
AI-K04-TRACE
```

## Phụ thuộc

```text
WU-016
```

## Phạm vi được phép sửa — allowedPaths

```text
packages/threadtrace-core/src/state-machine/
packages/threadtrace-core/src/validator/
packages/threadtrace-core/src/index.ts
packages/threadtrace-core/src/state-machine/threadtrace-state-machine.test.ts
packages/threadtrace-core/src/validator/threadtrace-validator.test.ts
```

## Đầu ra bắt buộc

Implement state machine:

```text
INTAKE
NORMALIZED
C2_REVIEW_REQUIRED
APPROVED
PLANNED
IMPLEMENTING
SELF_CHECKED
WB8_PENDING
WB8_REJECTED
WB8_APPROVED
OWNER_PENDING
OWNER_APPROVED
CUSTOMER_PREVIEW
CUSTOMER_ACCEPTED
CUSTOMER_REVISION
LESSON_EXTRACTED
CLOSED
```

Validator phải fail khi nhảy cóc:

```text
IMPLEMENTING → CLOSED
SELF_CHECKED → OWNER_APPROVED
WB8_REJECTED → OWNER_APPROVED
```

## Lệnh kiểm định của W/B8

```bash
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- packages/threadtrace-core/src/state-machine
pnpm test -- packages/threadtrace-core/src/validator
```

---

# WU-018 — ThreadTrace Coverage Engine & Verify Script

## Giao cho ai?

```text
AI-K04-TRACE
```

## Phụ thuộc

```text
WU-017
WU-011
```

## Phạm vi được phép sửa — allowedPaths

```text
packages/threadtrace-core/src/coverage/
packages/threadtrace-core/src/index.ts
scripts/verify-threadtrace.ts
package.json
tests/fixtures/threadtrace/
packages/threadtrace-core/src/coverage/threadtrace-coverage.test.ts
```

## Đầu ra bắt buộc

Tạo coverage engine:

```text
1. requirementsTotal
2. requirementsCovered
3. uiBindingCoverage
4. apiCoverage
5. testCoverage
6. evidenceCoverage
7. isClosable
```

Tạo command:

```text
pnpm verify:threadtrace
```

Command phải:

```text
- đọc fixture ThreadTrace.
- fail nếu requirement không có workunit/test/evidence khi trạng thái muốn close.
- fail nếu artifact mồ côi.
```

## Lệnh kiểm định của W/B8

```bash
pnpm verify:threadtrace
pnpm verify:contracts
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- packages/threadtrace-core/src/coverage
```

---

# WU-019 — WorkUnit Core Validator

## Giao cho ai?

```text
AI-K04-TRACE
```

## Phụ thuộc

```text
WU-018
WU-009
```

## Phạm vi được phép sửa — allowedPaths

```text
packages/threadtrace-core/src/workunit/
packages/threadtrace-core/src/index.ts
tests/fixtures/workunits/
packages/threadtrace-core/src/workunit/workunit-validator.test.ts
```

## Đầu ra bắt buộc

Tạo WorkUnit validator:

```text
1. validateWorkUnit(workUnit)
2. validateAllowedPaths(workUnit, changedFiles)
3. validateBudget:
   - maxChangedFiles
   - maxNewOrChangedLines
   - maxSingleFileLines

4. validateTraceLink:
   - workUnit.threadId bắt buộc.
   - linkedRequirements bắt buộc.

5. Fail nếu WorkUnit cho sửa root folder không được manifest cho phép.
```

## Lệnh kiểm định của W/B8

```bash
pnpm verify:manifest
pnpm verify:threadtrace
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- packages/threadtrace-core/src/workunit
```

---

# WU-020 — Artifact & Evidence Core Validator

## Giao cho ai?

```text
AI-K02-SHARED
```

## Phụ thuộc

```text
WU-006
WU-009
WU-019
```

## Phạm vi được phép sửa — allowedPaths

```text
packages/shared-kernel/src/artifacts/
packages/shared-kernel/src/evidence/
packages/shared-kernel/src/index.ts
scripts/verify-artifacts.ts
package.json
tests/fixtures/artifacts/
tests/fixtures/evidence/
packages/shared-kernel/src/artifacts/artifacts.test.ts
packages/shared-kernel/src/evidence/evidence.test.ts
```

## Đầu ra bắt buộc

Tạo artifact/evidence primitive:

```text
1. Artifact metadata validator.
2. Evidence metadata validator.
3. verifyArtifactHash(path, expectedSha256).
4. verifyEvidenceCommandResult(evidence).
5. pnpm verify:artifacts:
   - fail nếu artifact thiếu sha256.
   - fail nếu evidence claim command nhưng thiếu exitCode.
   - fail nếu artifact path ngoài policy.
```

## Lệnh kiểm định của W/B8

```bash
pnpm verify:artifacts
pnpm verify:manifest
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- packages/shared-kernel/src/artifacts
pnpm test -- packages/shared-kernel/src/evidence
```

---

# WU-021 — API Server Skeleton: Envelope, Health, Version

## Giao cho ai?

```text
AI-K05-API
```

## Phụ thuộc

```text
WU-012
WU-015
WU-020
```

## Phạm vi được phép sửa — allowedPaths

```text
apps/api-server/src/main.ts
apps/api-server/src/config/env.ts
apps/api-server/src/config/stage-flags.ts
apps/api-server/src/middleware/request-id.ts
apps/api-server/src/middleware/error-envelope.ts
apps/api-server/src/modules/system/
apps/api-server/src/tests/api-server-health.test.ts
apps/api-server/README.md
```

## Đầu ra bắt buộc

Tạo API server tối thiểu bằng Node.js HTTP API:

```text
1. GET /api/v1/health
2. GET /api/v1/version
3. Success envelope:
   { ok: true, data, meta }

4. Error envelope:
   { ok: false, error, meta }

5. requestId trong meta.
6. version trả:
   - appVersion
   - contractVersion
   - manifestHash nếu có thể tính.
```

Không được thêm framework ngoài dependency policy.  
Nếu muốn Fastify/Express phải tạo `BLOCKED_NEEDS_C2_APPROVAL`.

## Lệnh kiểm định của W/B8

```bash
pnpm verify:contracts
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- apps/api-server/src/tests/api-server-health.test.ts
```

---

# WU-022 — API Auth, Session, RBAC Middleware

## Giao cho ai?

```text
AI-K05-API
```

## Phụ thuộc

```text
WU-008
WU-021
```

## Phạm vi được phép sửa — allowedPaths

```text
apps/api-server/src/config/roles.ts
apps/api-server/src/middleware/auth-required.ts
apps/api-server/src/middleware/role-guard.ts
apps/api-server/src/modules/session/
apps/api-server/src/tests/rbac.test.ts
apps/api-server/src/tests/session-api.test.ts
```

## Đầu ra bắt buộc

Tạo auth/session tối thiểu cho G1 local:

```text
1. POST /api/v1/auth/login
2. POST /api/v1/auth/logout
3. GET /api/v1/session/me
4. Server-side role mapping.
5. Không tin role từ client header.
6. roleGuard(allowedRoles).
```

G1 được phép dùng local mock session, nhưng phải ghi rõ:

```text
NOT_PRODUCTION_AUTH
```

Không được gọi OAuth/cloud provider.

## Lệnh kiểm định của W/B8

```bash
pnpm verify:contracts
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- apps/api-server/src/tests/rbac.test.ts
pnpm test -- apps/api-server/src/tests/session-api.test.ts
```

---

# WU-023 — API Storage Repositories: Filesystem/JSONL Kernel Store

## Giao cho ai?

```text
AI-K05-API
```

## Phụ thuộc

```text
WU-021
WU-022
```

## Phạm vi được phép sửa — allowedPaths

```text
apps/api-server/src/storage/db/
apps/api-server/src/storage/repositories/
apps/api-server/src/storage/migrations/
apps/api-server/src/tests/storage-repositories.test.ts
data/runtime/.gitkeep
data/sqlite/.gitkeep
```

## Đầu ra bắt buộc

Tạo storage abstraction:

```text
1. ProjectRepository
2. RequirementRepository
3. ThreadTraceRepository
4. WorkUnitRepository
5. ArtifactRepository
6. EvidenceRepository
7. OwnerDecisionRepository
8. Wb8RunRepository
9. AuditRepository wrapper nếu cần
```

G1 có thể dùng filesystem JSON/JSONL local.

Không được đưa DB URL thật.  
Không được thêm Prisma/ORM/DB driver nếu chưa có C2 duyệt.

## Lệnh kiểm định của W/B8

```bash
pnpm verify:manifest
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- apps/api-server/src/tests/storage-repositories.test.ts
```

---

# WU-024 — API Project Module

## Giao cho ai?

```text
AI-K05-API
```

## Phụ thuộc

```text
WU-023
WU-016
WU-022
```

## Phạm vi được phép sửa — allowedPaths

```text
apps/api-server/src/modules/projects/
apps/api-server/src/tests/projects-api.test.ts
```

## Đầu ra bắt buộc

Implement Project APIs:

```text
1. POST /api/v1/projects
2. GET /api/v1/projects
3. GET /api/v1/projects/{projectId}
4. PATCH /api/v1/projects/{projectId}
5. POST /api/v1/projects/{projectId}/freeze-spec
```

Khi tạo project phải:

```text
- tạo projectId.
- tạo root ThreadTrace.
- tạo INTENT node từ rawBriefVi nếu có.
- ghi audit event PROJECT_CREATED.
```

Không được implement Web Factory generation trong WU này.

## Lệnh kiểm định của W/B8

```bash
pnpm verify:contracts
pnpm verify:threadtrace
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- apps/api-server/src/tests/projects-api.test.ts
```

---

# WU-025 — API Requirement Module

## Giao cho ai?

```text
AI-K05-API
```

## Phụ thuộc

```text
WU-024
WU-018
```

## Phạm vi được phép sửa — allowedPaths

```text
apps/api-server/src/modules/requirements/
apps/api-server/src/tests/requirements-api.test.ts
```

## Đầu ra bắt buộc

Implement Requirement APIs:

```text
1. POST /api/v1/projects/{projectId}/requirements/intake
2. GET /api/v1/projects/{projectId}/requirements
3. PATCH /api/v1/requirements/{requirementId}
4. POST /api/v1/requirements/{requirementId}/approve
5. POST /api/v1/requirements/{requirementId}/reject
6. POST /api/v1/requirements/{requirementId}/clarify
```

Intake G1 được phép deterministic đơn giản:

```text
- lưu raw text.
- tạo requirement nguyên tử nếu đủ actor/action/object/acceptance.
- nếu mơ hồ, status NEEDS_CLARIFICATION.
```

Không được gọi AI bên ngoài để phân tích yêu cầu trong G1 Kernel.

## Lệnh kiểm định của W/B8

```bash
pnpm verify:contracts
pnpm verify:threadtrace
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- apps/api-server/src/tests/requirements-api.test.ts
```

---

# WU-026 — API ThreadTrace Module

## Giao cho ai?

```text
AI-K05-API
```

## Phụ thuộc

```text
WU-018
WU-024
WU-025
```

## Phạm vi được phép sửa — allowedPaths

```text
apps/api-server/src/modules/threadtrace/
apps/api-server/src/middleware/trace-required.ts
apps/api-server/src/tests/threadtrace-api.test.ts
```

## Đầu ra bắt buộc

Implement ThreadTrace APIs:

```text
1. GET /api/v1/projects/{projectId}/threadtrace
2. GET /api/v1/threadtrace/{threadId}
3. GET /api/v1/threadtrace/{threadId}/coverage
4. POST /api/v1/threadtrace/{threadId}/events
5. POST /api/v1/threadtrace/{threadId}/edges
6. POST /api/v1/threadtrace/{threadId}/validate
```

Luật:

```text
- customer không được gọi internal trace write.
- ai_worker không được tự tạo edge nếu không qua WorkUnit.
- WB8/C2 được validate.
```

## Lệnh kiểm định của W/B8

```bash
pnpm verify:contracts
pnpm verify:threadtrace
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- apps/api-server/src/tests/threadtrace-api.test.ts
```

---

# WU-027 — API WorkUnit Module

## Giao cho ai?

```text
AI-K05-API
```

## Phụ thuộc

```text
WU-019
WU-026
```

## Phạm vi được phép sửa — allowedPaths

```text
apps/api-server/src/modules/workunits/
apps/api-server/src/tests/workunits-api.test.ts
```

## Đầu ra bắt buộc

Implement WorkUnit APIs:

```text
1. POST /api/v1/projects/{projectId}/workunits/plan
2. GET /api/v1/workunits/{workUnitId}
3. POST /api/v1/workunits/{workUnitId}/claim
4. POST /api/v1/workunits/{workUnitId}/submit
5. POST /api/v1/workunits/{workUnitId}/return-to-author
6. POST /api/v1/workunits/{workUnitId}/close
```

Bắt buộc:

```text
- WorkUnit phải có threadId.
- WorkUnit phải có allowedPaths.
- WorkUnit phải có linkedRequirements.
- submit phải nhận AI Submission Packet.
- close chỉ cho WB8 hoặc C2 theo rule.
```

## Lệnh kiểm định của W/B8

```bash
pnpm verify:contracts
pnpm verify:threadtrace
pnpm verify:artifacts
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- apps/api-server/src/tests/workunits-api.test.ts
```

---

# WU-028 — API Artifact & Evidence Module

## Giao cho ai?

```text
AI-K05-API
```

## Phụ thuộc

```text
WU-020
WU-027
```

## Phạm vi được phép sửa — allowedPaths

```text
apps/api-server/src/modules/artifacts/
apps/api-server/src/modules/evidence/
apps/api-server/src/tests/artifacts-api.test.ts
apps/api-server/src/tests/evidence-api.test.ts
data/artifacts/.gitkeep
```

## Đầu ra bắt buộc

Implement Artifact/Evidence APIs:

```text
1. POST /api/v1/artifacts
2. GET /api/v1/artifacts/{artifactId}
3. GET /api/v1/artifacts/{artifactId}/content
4. POST /api/v1/artifacts/{artifactId}/verify
5. POST /api/v1/evidence
6. GET /api/v1/evidence/{evidenceId}
```

Bắt buộc:

```text
- artifact path phải qua path jail.
- artifact hash phải verify được.
- evidence command_result phải có command, exitCode, stdoutHash/stderrHash hoặc artifact log.
- không cho customer đọc artifact internal nếu không có quyền.
```

## Lệnh kiểm định của W/B8

```bash
pnpm verify:contracts
pnpm verify:artifacts
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- apps/api-server/src/tests/artifacts-api.test.ts
pnpm test -- apps/api-server/src/tests/evidence-api.test.ts
```

---

# WU-029 — API Audit Module

## Giao cho ai?

```text
AI-K05-API
```

## Phụ thuộc

```text
WU-015
WU-022
WU-023
```

## Phạm vi được phép sửa — allowedPaths

```text
apps/api-server/src/modules/audit/
apps/api-server/src/middleware/audit-event.ts
apps/api-server/src/tests/audit-api.test.ts
```

## Đầu ra bắt buộc

Implement Audit APIs:

```text
1. GET /api/v1/audit/events
2. GET /api/v1/audit/chain/verify
3. POST /api/v1/audit/snapshots
```

Luật:

```text
- chỉ owner_c2 và wb8_auditor được đọc audit full.
- audit event middleware ghi event cho các mutation API.
- nếu ledger chain fail, API verify phải trả ok false.
```

## Lệnh kiểm định của W/B8

```bash
pnpm verify:contracts
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- apps/api-server/src/tests/audit-api.test.ts
pnpm audit:snapshot -- --dry-run
```

---

# WU-030 — API Owner Decision Module

## Giao cho ai?

```text
AI-K05-API
```

## Phụ thuộc

```text
WU-022
WU-027
WU-029
```

## Phạm vi được phép sửa — allowedPaths

```text
apps/api-server/src/modules/owner/
apps/api-server/src/tests/owner-decision-api.test.ts
```

## Đầu ra bắt buộc

Implement Owner APIs:

```text
1. GET /api/v1/owner/pending-decisions
2. POST /api/v1/owner/decisions
3. GET /api/v1/owner/decisions/{decisionId}
```

Bắt buộc:

```text
- chỉ owner_c2 được POST decision.
- mọi decision phải có targetType, targetId, threadId nếu liên quan.
- decision phải ghi audit event.
- owner decision không được tự động pass W/B8 nếu W/B8 còn blocker.
```

## Lệnh kiểm định của W/B8

```bash
pnpm verify:contracts
pnpm verify:threadtrace
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- apps/api-server/src/tests/owner-decision-api.test.ts
```

---

# WU-031 — API Lessons & Quality Debt Module

## Giao cho ai?

```text
AI-K05-API
```

## Phụ thuộc

```text
WU-030
WU-010
```

## Phạm vi được phép sửa — allowedPaths

```text
apps/api-server/src/modules/lessons/
apps/api-server/src/tests/lessons-api.test.ts
contracts/schemas/lesson.schema.json
```

## Đầu ra bắt buộc

Implement Lesson APIs:

```text
1. POST /api/v1/projects/{projectId}/lessons/extract
2. GET /api/v1/lessons
3. POST /api/v1/lessons/{lessonId}/approve
```

Bắt buộc:

```text
- lesson phải link source defect/rejection nếu có.
- lesson chưa C2 duyệt không được trở thành rule chính thức.
- nếu trích lesson từ defect, phải link ThreadTrace.
```

Quality Debt tối thiểu:

```text
- tạo model debt.
- lưu severity, dueByStage, owner, status.
```

## Lệnh kiểm định của W/B8

```bash
pnpm verify:contracts
pnpm verify:threadtrace
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- apps/api-server/src/tests/lessons-api.test.ts
```

---

# WU-032 — Worker Queue Skeleton & Sandbox Path Jail

## Giao cho ai?

```text
AI-K06-WORKER
```

## Phụ thuộc

```text
WU-019
WU-020
```

## Phạm vi được phép sửa — allowedPaths

```text
apps/worker/src/main.ts
apps/worker/src/queues/workunit-queue.ts
apps/worker/src/queues/wb8-queue.ts
apps/worker/src/sandbox/sandbox-policy.ts
apps/worker/src/sandbox/path-jail.ts
apps/worker/src/tests/sandbox-policy.test.ts
apps/worker/src/tests/path-jail.test.ts
apps/worker/README.md
```

## Đầu ra bắt buộc

Tạo worker skeleton:

```text
1. WorkUnit queue model.
2. WB8 queue model.
3. Sandbox policy:
   - allowedPaths only.
   - deny forbidden dirs.
   - deny root escape.
4. path-jail:
   - normalize path.
   - reject ../ escape.
   - reject absolute path ngoài repo.
```

Không được thực thi shell command của AI trong WU này.

## Lệnh kiểm định của W/B8

```bash
pnpm verify:manifest
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- apps/worker/src/tests/sandbox-policy.test.ts
pnpm test -- apps/worker/src/tests/path-jail.test.ts
```

---

# WU-033 — Worker Submission Validator & Artifact Capture

## Giao cho ai?

```text
AI-K06-WORKER
```

## Phụ thuộc

```text
WU-032
WU-027
WU-028
```

## Phạm vi được phép sửa — allowedPaths

```text
apps/worker/src/executors/web-workunit-executor.ts
apps/worker/src/executors/validation-executor.ts
apps/worker/src/sandbox/artifact-capture.ts
apps/worker/src/tests/workunit-executor.test.ts
apps/worker/src/tests/artifact-capture.test.ts
```

## Đầu ra bắt buộc

Tạo validator cho AI Submission Packet:

```text
1. Kiểm filesChanged khớp allowedPaths.
2. Kiểm file tồn tại.
3. Tính sha256 file.
4. Sinh artifact metadata.
5. Sinh evidence metadata nếu có command result.
6. Reject submission thiếu threadId/workUnitId.
```

Không được tự sửa code của WorkUnit khác.

## Lệnh kiểm định của W/B8

```bash
pnpm verify:manifest
pnpm verify:artifacts
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- apps/worker/src/tests/workunit-executor.test.ts
pnpm test -- apps/worker/src/tests/artifact-capture.test.ts
```

---

# WU-034 — W/B8 Engine Base: Decision, Reporter, Evidence Index

## Giao cho ai?

```text
AI-K07-WB8-BUILDER
```

## Phụ thuộc

```text
WU-020
WU-033
```

## Phạm vi được phép sửa — allowedPaths

```text
packages/wb8-engine/src/decision/
packages/wb8-engine/src/reporters/
packages/wb8-engine/src/evidence-index/
packages/wb8-engine/src/rules/
packages/wb8-engine/src/index.ts
contracts/rules/wb8-rulebook.v1.yaml
packages/wb8-engine/src/decision/wb8-decision.test.ts
packages/wb8-engine/src/reporters/wb8-reporter.test.ts
packages/wb8-engine/src/evidence-index/evidence-index.test.ts
```

## Đầu ra bắt buộc

Tạo base engine:

```text
1. Decision enum:
   - APPROVED
   - REJECTED
   - QUARANTINED
   - BLOCKED_NEEDS_C2

2. GateResult model.
3. RuleResult model.
4. EvidenceIndex builder.
5. Markdown reporter.
6. JSON reporter.
7. contracts/rules/wb8-rulebook.v1.yaml chứa rule IDs từ D03.
```

Không implement gate logic đầy đủ trong WU này.

## Lệnh kiểm định của W/B8

```bash
pnpm verify:contracts
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- packages/wb8-engine/src/decision
pnpm test -- packages/wb8-engine/src/reporters
pnpm test -- packages/wb8-engine/src/evidence-index
```

---

# WU-035 — W/B8 Gate G1: Scope & Path Gate

## Giao cho ai?

```text
AI-K07-WB8-BUILDER
```

## Phụ thuộc

```text
WU-034
WU-019
WU-032
```

## Phạm vi được phép sửa — allowedPaths

```text
packages/wb8-engine/src/gates/scope-path/
packages/wb8-engine/src/scanners/path-scanner.ts
packages/wb8-engine/src/index.ts
packages/wb8-engine/src/gates/scope-path/scope-path-gate.test.ts
```

## Đầu ra bắt buộc

Implement G1 rules:

```text
WB8-G1-R01 WorkUnit phải tồn tại
WB8-G1-R02 Chỉ sửa allowed paths
WB8-G1-R03 Không tạo thư mục bịa
WB8-G1-R04 File list phải khớp thực tế
WB8-G1-R05 Không vượt ngân sách WorkUnit
```

Test bắt buộc:

```text
- sửa ngoài allowedPaths bị BLOCKER.
- thêm tmp/ bị BLOCKER.
- submission khai 3 file nhưng thực tế 4 file bị fail.
```

## Lệnh kiểm định của W/B8

```bash
pnpm verify:manifest
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- packages/wb8-engine/src/gates/scope-path
```

---

# WU-036 — W/B8 Gate G2: Contract Gate

## Giao cho ai?

```text
AI-K07-WB8-BUILDER
```

## Phụ thuộc

```text
WU-034
WU-011
WU-012
WU-013
```

## Phạm vi được phép sửa — allowedPaths

```text
packages/wb8-engine/src/gates/contract/
packages/wb8-engine/src/scanners/contract-scanner.ts
packages/wb8-engine/src/index.ts
packages/wb8-engine/src/gates/contract/contract-gate.test.ts
```

## Đầu ra bắt buộc

Implement G2 rules:

```text
WB8-G2-R01 OpenAPI phải khớp endpoint
WB8-G2-R02 UI binding phải tồn tại
WB8-G2-R03 Không fetch trực tiếp trong component
WB8-G2-R04 Response envelope bắt buộc
WB8-G2-R05 Role guard phải có
```

Vì UI chưa implement, scanner UI chỉ cần có khả năng scan khi app xuất hiện sau này.

Test bắt buộc:

```text
- endpoint không có trong OpenAPI bị fail.
- binding không có trong manifest bị fail.
- owner endpoint không role guard bị BLOCKER.
```

## Lệnh kiểm định của W/B8

```bash
pnpm verify:contracts
pnpm verify:ui-binding
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- packages/wb8-engine/src/gates/contract
```

---

# WU-037 — W/B8 Gate G3: ThreadTrace Gate

## Giao cho ai?

```text
AI-K07-WB8-BUILDER
```

## Phụ thuộc

```text
WU-018
WU-034
```

## Phạm vi được phép sửa — allowedPaths

```text
packages/wb8-engine/src/gates/threadtrace/
packages/wb8-engine/src/index.ts
packages/wb8-engine/src/gates/threadtrace/threadtrace-gate.test.ts
```

## Đầu ra bắt buộc

Implement G3 rules:

```text
WB8-G3-R01 Mọi work-unit phải link thread
WB8-G3-R02 Requirement coverage
WB8-G3-R03 Không có artifact mồ côi
WB8-G3-R04 Defect phải nối ngược về gốc
WB8-G3-R05 Không đóng thread khi còn blocker
```

Test bắt buộc:

```text
- WorkUnit thiếu threadId fail.
- Requirement thiếu evidence khi close fail.
- Artifact mồ côi bị quarantine.
```

## Lệnh kiểm định của W/B8

```bash
pnpm verify:threadtrace
pnpm verify:artifacts
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- packages/wb8-engine/src/gates/threadtrace
```

---

# WU-038 — W/B8 Gate G4: Build & Static Gate

## Giao cho ai?

```text
AI-K07-WB8-BUILDER
```

## Phụ thuộc

```text
WU-034
WU-005
```

## Phạm vi được phép sửa — allowedPaths

```text
packages/wb8-engine/src/gates/build-static/
packages/wb8-engine/src/scanners/dependency-scanner.ts
packages/wb8-engine/src/index.ts
packages/wb8-engine/src/gates/build-static/build-static-gate.test.ts
```

## Đầu ra bắt buộc

Implement G4 rules:

```text
WB8-G4-R01 Dependency không tự ý thêm
WB8-G4-R02 Typecheck phải chạy
WB8-G4-R03 Lint phải chạy
WB8-G4-R04 Build phải chạy nếu đổi app/package
```

Test bắt buộc:

```text
- package.json thêm dependency ngoài policy fail.
- evidence thiếu typecheck fail.
- lint evidence exitCode 1 fail.
```

## Lệnh kiểm định của W/B8

```bash
pnpm verify:dependencies
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- packages/wb8-engine/src/gates/build-static
```

---

# WU-039 — W/B8 Gate G5: Test Gate

## Giao cho ai?

```text
AI-K07-WB8-BUILDER
```

## Phụ thuộc

```text
WU-034
WU-005
```

## Phạm vi được phép sửa — allowedPaths

```text
packages/wb8-engine/src/gates/test/
packages/wb8-engine/src/index.ts
packages/wb8-engine/src/gates/test/test-gate.test.ts
```

## Đầu ra bắt buộc

Implement G5 rules:

```text
WB8-G5-R01 Unit test bắt buộc khi có logic
WB8-G5-R02 Contract test bắt buộc khi đổi API/binding
WB8-G5-R03 E2E smoke bắt buộc khi đổi luồng khách
WB8-G5-R04 Regression test bắt buộc khi sửa defect
```

Vì Factory Kernel chưa có customer UI, E2E smoke customer chỉ được đánh:

```text
NOT_APPLICABLE_FOR_KERNEL_ONLY
```

Không được pass giả.

## Lệnh kiểm định của W/B8

```bash
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- packages/wb8-engine/src/gates/test
```

---

# WU-040 — W/B8 Gate G6: Security & Privacy Gate

## Giao cho ai?

```text
AI-K07-WB8-BUILDER
```

## Phụ thuộc

```text
WU-034
WU-004
```

## Phạm vi được phép sửa — allowedPaths

```text
packages/wb8-engine/src/gates/security-privacy/
packages/wb8-engine/src/scanners/secret-scanner.ts
packages/wb8-engine/src/scanners/network-scanner.ts
packages/wb8-engine/src/index.ts
packages/wb8-engine/src/gates/security-privacy/security-privacy-gate.test.ts
```

## Đầu ra bắt buộc

Implement G6 rules:

```text
WB8-G6-R01 Secret scan
WB8-G6-R02 Không để AI chạm tiền thật
WB8-G6-R03 Không external network ngoài policy
WB8-G6-R04 C2 console phải role-gated
WB8-G6-R05 Không lộ dữ liệu nội bộ cho customer
```

Test bắt buộc:

```text
- fake API key bị detect.
- stripe/paypal live secret pattern bị BLOCKER.
- external URL ngoài policy bị BLOCKER.
```

Không được ghi secret thật vào test. Dùng chuỗi giả rõ ràng:

```text
FAKE_SECRET_FOR_TEST_ONLY
```

## Lệnh kiểm định của W/B8

```bash
pnpm verify:no-secrets
pnpm verify:dependencies
pnpm typecheck
pnpm lint
pnpm test -- packages/wb8-engine/src/gates/security-privacy
```

---

# WU-041 — W/B8 Gate G7: UI/UX Binding & C2 Leak Scanner

## Giao cho ai?

```text
AI-K07-WB8-BUILDER
```

## Phụ thuộc

```text
WU-013
WU-034
WU-036
```

## Phạm vi được phép sửa — allowedPaths

```text
packages/wb8-engine/src/gates/ui-ux-binding/
packages/wb8-engine/src/scanners/ui-binding-scanner.ts
packages/wb8-engine/src/scanners/c2-leak-scanner.ts
scripts/verify-c2-leak.ts
package.json
packages/wb8-engine/src/gates/ui-ux-binding/ui-ux-binding-gate.test.ts
```

## Đầu ra bắt buộc

Implement G7 rules:

```text
WB8-G7-R01 Customer UI không lộ chữ nội bộ
WB8-G7-R02 Nút tương tác phải có binding ID
WB8-G7-R03 Text tiếng Việt không vỡ nghĩa
WB8-G7-R04 Responsive smoke
WB8-G7-R05 Form phải có lỗi rõ ràng
```

Vì chưa có customer-web, scanner phải:

```text
- trả NOT_APPLICABLE nếu app chưa tồn tại.
- fail nếu app tồn tại nhưng có từ cấm.
```

Tạo command:

```text
pnpm verify:c2-leak
```

## Lệnh kiểm định của W/B8

```bash
pnpm verify:ui-binding
pnpm verify:c2-leak
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- packages/wb8-engine/src/gates/ui-ux-binding
```

---

# WU-042 — W/B8 Gate G8: Evidence & Handoff Gate

## Giao cho ai?

```text
AI-K07-WB8-BUILDER
```

## Phụ thuộc

```text
WU-020
WU-034
```

## Phạm vi được phép sửa — allowedPaths

```text
packages/wb8-engine/src/gates/evidence-handoff/
packages/wb8-engine/src/index.ts
packages/wb8-engine/src/gates/evidence-handoff/evidence-handoff-gate.test.ts
```

## Đầu ra bắt buộc

Implement G8 rules:

```text
WB8-G8-R01 Không evidence, không approve
WB8-G8-R02 Cấm ngôn ngữ báo cáo khống
WB8-G8-R03 Hash artifact bắt buộc
WB8-G8-R04 Handoff cho C2 phải ngắn, rõ, thật
```

Test bắt buộc:

```text
- claim "đã verify" không evidence bị fail.
- artifact không hash bị fail.
- report thiếu residualRisks bị major.
```

## Lệnh kiểm định của W/B8

```bash
pnpm verify:artifacts
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- packages/wb8-engine/src/gates/evidence-handoff
```

---

# WU-043 — W/B8 Orchestrator CLI

## Giao cho ai?

```text
AI-K07-WB8-BUILDER
```

## Phụ thuộc

```text
WU-035
WU-036
WU-037
WU-038
WU-039
WU-040
WU-041
WU-042
```

## Phạm vi được phép sửa — allowedPaths

```text
scripts/wb8-gate.ts
package.json
packages/wb8-engine/src/index.ts
reports/wb8/runs/.gitkeep
reports/wb8/evidence/.gitkeep
reports/wb8/rejections/.gitkeep
tests/integration/wb8-gate-cli.test.ts
```

## Đầu ra bắt buộc

Tạo command:

```text
pnpm wb8:gate
```

CLI phải hỗ trợ:

```text
pnpm wb8:gate -- --work-unit WU-XXX
pnpm wb8:gate -- --work-unit WU-XXX --submission reports/ai-submissions/SUB-XXX.yaml
pnpm wb8:gate -- --self-test
```

Output bắt buộc:

```text
reports/wb8/runs/{runId}/wb8-report.json
reports/wb8/runs/{runId}/wb8-report.md
reports/wb8/runs/{runId}/evidence-index.json
reports/wb8/runs/{runId}/defects.json
reports/wb8/runs/{runId}/decision.json
```

Không được tạo report “APPROVED” nếu có gate blocker.

## Lệnh kiểm định của W/B8

```bash
pnpm verify:manifest
pnpm verify:contracts
pnpm verify:threadtrace
pnpm verify:ui-binding
pnpm verify:c2-leak
pnpm verify:no-secrets
pnpm verify:artifacts
pnpm typecheck
pnpm lint
pnpm test -- tests/integration/wb8-gate-cli.test.ts
pnpm wb8:gate -- --self-test
```

---

# WU-044 — API WB8 Runs Module

## Giao cho ai?

```text
AI-K05-API
```

## Phụ thuộc

```text
WU-043
WU-029
WU-030
```

## Phạm vi được phép sửa — allowedPaths

```text
apps/api-server/src/modules/wb8/
apps/api-server/src/tests/wb8-api.test.ts
```

## Đầu ra bắt buộc

Implement WB8 APIs:

```text
1. POST /api/v1/wb8/runs
2. GET /api/v1/wb8/runs/{runId}
3. POST /api/v1/wb8/runs/{runId}/decision
4. GET /api/v1/wb8/runs/{runId}/evidence-index
5. POST /api/v1/wb8/runs/{runId}/rerun
```

Bắt buộc:

```text
- only wb8_auditor, owner_c2, operator được tạo run.
- decision chỉ wb8_auditor hoặc owner_c2.
- API không được đánh APPROVED nếu report JSON có blocker.
- decision phải ghi audit event.
```

## Lệnh kiểm định của W/B8

```bash
pnpm verify:contracts
pnpm verify:threadtrace
pnpm verify:artifacts
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- apps/api-server/src/tests/wb8-api.test.ts
pnpm wb8:gate -- --work-unit WU-044 --self-test
```

---

# WU-045 — Integration Test: Project → Requirement → ThreadTrace → WorkUnit

## Giao cho ai?

```text
AI-K08-INTEGRATION
```

## Phụ thuộc

```text
WU-024
WU-025
WU-026
WU-027
WU-029
```

## Phạm vi được phép sửa — allowedPaths

```text
tests/integration/project-to-threadtrace.test.ts
tests/fixtures/projects/
tests/fixtures/requirements/
tests/fixtures/threadtrace/
tests/fixtures/workunits/
```

## Đầu ra bắt buộc

Tạo integration test chứng minh luồng:

```text
1. Tạo project từ raw brief.
2. Sinh root ThreadTrace.
3. Intake requirement.
4. Approve requirement.
5. Plan WorkUnit.
6. WorkUnit link đúng threadId và requirementId.
7. Audit event có PROJECT_CREATED, REQUIREMENT_INTAKED, WORKUNIT_PLANNED.
```

AI-K08 không được sửa source để làm test pass. Nếu test fail, tạo defect report.

## Lệnh kiểm định của W/B8

```bash
pnpm verify:manifest
pnpm verify:contracts
pnpm verify:threadtrace
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- tests/integration/project-to-threadtrace.test.ts
pnpm wb8:gate -- --work-unit WU-045 --self-test
```

---

# WU-046 — Integration Test: WorkUnit Submit → Artifact/Evidence → W/B8 Reject/Pass

## Giao cho ai?

```text
AI-K08-INTEGRATION
```

## Phụ thuộc

```text
WU-027
WU-028
WU-033
WU-043
WU-044
```

## Phạm vi được phép sửa — allowedPaths

```text
tests/integration/workunit-submit-to-wb8.test.ts
tests/fixtures/workunits/
tests/fixtures/artifacts/
tests/fixtures/evidence/
reports/ai-submissions/.gitkeep
```

## Đầu ra bắt buộc

Tạo integration test chứng minh:

```text
Case A — Reject:
1. Submission sửa file ngoài allowedPaths.
2. W/B8 G1 reject.
3. Defect được tạo.
4. WorkUnit không close.

Case B — Pass:
1. Submission hợp lệ.
2. Artifact có hash.
3. Evidence có command result.
4. W/B8 không có blocker.
5. WorkUnit chuyển WB8_APPROVED hoặc OWNER_PENDING theo design.
```

AI-K08 không được hand-edit W/B8 report để pass.

## Lệnh kiểm định của W/B8

```bash
pnpm verify:manifest
pnpm verify:contracts
pnpm verify:threadtrace
pnpm verify:artifacts
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- tests/integration/workunit-submit-to-wb8.test.ts
pnpm wb8:gate -- --work-unit WU-046 --self-test
```

---

# WU-047 — API/OpenAPI Route Parity & Contract Drift Test

## Giao cho ai?

```text
AI-K08-INTEGRATION
```

## Phụ thuộc

```text
WU-012
WU-044
```

## Phạm vi được phép sửa — allowedPaths

```text
scripts/verify-contracts.ts
tests/contract/api-openapi.test.ts
tests/contract/api-route-parity.test.ts
```

## Đầu ra bắt buộc

Tăng cường contract drift detection:

```text
1. Inventory route thực tế trong apps/api-server.
2. So sánh với contracts/openapi/apex-api.v1.yaml.
3. Fail nếu:
   - API code có route không có OpenAPI.
   - OpenAPI có route nhưng code chưa có mà không đánh NOT_IMPLEMENTED_ALLOWED.
   - Response envelope thiếu ok/data/meta hoặc ok/error/meta.
```

Không được sửa API implementation trong WU này.

## Lệnh kiểm định của W/B8

```bash
pnpm verify:contracts
pnpm test:contract
pnpm verify:no-secrets
pnpm typecheck
pnpm lint
pnpm test -- tests/contract/api-route-parity.test.ts
pnpm wb8:gate -- --work-unit WU-047 --self-test
```

---

# WU-048 — Factory Kernel Baseline Freeze & C2 Handoff Pack

## Giao cho ai?

```text
AI-K08-INTEGRATION
```

## Phụ thuộc

```text
WU-001
WU-002
WU-003
WU-004
WU-005
WU-006
WU-007
WU-008
WU-009
WU-010
WU-011
WU-012
WU-013
WU-014
WU-015
WU-016
WU-017
WU-018
WU-019
WU-020
WU-021
WU-022
WU-023
WU-024
WU-025
WU-026
WU-027
WU-028
WU-029
WU-030
WU-031
WU-032
WU-033
WU-034
WU-035
WU-036
WU-037
WU-038
WU-039
WU-040
WU-041
WU-042
WU-043
WU-044
WU-045
WU-046
WU-047
```

## Phạm vi được phép sửa — allowedPaths

```text
docs/stage-01/definition-of-done.md
docs/stage-01/owner-operating-manual.md
docs/stage-01/kernel-baseline-freeze.md
docs/adr/ADR-0001-stage-01-stack.md
docs/adr/ADR-0002-threadtrace-ledger.md
docs/adr/ADR-0003-ui-binding-gateway.md
OWNER_APPROVAL.md
```

## Đầu ra bắt buộc

Tạo handoff pack cho C2:

```text
1. definition-of-done.md:
   - điều kiện Factory Kernel được coi là baseline.

2. owner-operating-manual.md:
   - C2 xem pending decision ở đâu.
   - C2 đọc W/B8 report như thế nào.
   - C2 reject/approve ra sao.

3. kernel-baseline-freeze.md:
   - danh sách WU đã pass.
   - danh sách command bắt buộc.
   - known limitations.
   - quality debt nếu có.
   - không được ghi "không lỗi 100%".

4. ADR-0001-stage-01-stack.md:
   - TypeScript, pnpm, Node.js HTTP API, local FS/JSONL store G1.

5. ADR-0002-threadtrace-ledger.md:
   - ThreadTrace + audit ledger hash chain.

6. ADR-0003-ui-binding-gateway.md:
   - UI Binding Contract là bắt buộc cho giai đoạn UI sau.
```

AI-K08 không được claim baseline pass nếu chưa có W/B8 evidence.

## Lệnh kiểm định của W/B8

```bash
pnpm verify:manifest
pnpm verify:dependencies
pnpm verify:contracts
pnpm verify:threadtrace
pnpm verify:ui-binding
pnpm verify:c2-leak
pnpm verify:no-secrets
pnpm verify:artifacts
pnpm typecheck
pnpm lint
pnpm test
pnpm test:contract
pnpm test:integration
pnpm wb8:gate -- --self-test
pnpm audit:snapshot -- --dry-run
```

---

# 4. Ma trận phụ thuộc rút gọn

```text
WU-001
  ↓
WU-002
  ↓
WU-003
  ↓
WU-004
  ↓
WU-005
  ↓
WU-006 → WU-007 → WU-008
  ↓
WU-009 → WU-010 → WU-011 → WU-012 → WU-013
  ↓
WU-014 → WU-015
  ↓
WU-016 → WU-017 → WU-018 → WU-019
  ↓
WU-020
  ↓
WU-021 → WU-022 → WU-023
  ↓
WU-024 → WU-025 → WU-026 → WU-027 → WU-028
  ↓
WU-029 → WU-030 → WU-031
  ↓
WU-032 → WU-033
  ↓
WU-034
  ↓
WU-035 → WU-036 → WU-037 → WU-038 → WU-039 → WU-040 → WU-041 → WU-042
  ↓
WU-043 → WU-044
  ↓
WU-045 → WU-046 → WU-047
  ↓
WU-048
```

---

# 5. Điều kiện Factory Kernel được xem là hoàn thành G1-Baseline

Factory Kernel chỉ được trình C2 duyệt baseline nếu **tất cả điều kiện sau có evidence**:

```text
1. WU-001 đến WU-048 đều có AI Submission Packet.
2. Không có file sửa ngoài allowedPaths.
3. pnpm verify:manifest pass.
4. pnpm verify:dependencies pass.
5. pnpm verify:contracts pass.
6. pnpm verify:threadtrace pass.
7. pnpm verify:ui-binding pass.
8. pnpm verify:c2-leak pass hoặc NOT_APPLICABLE hợp lệ vì chưa có UI.
9. pnpm verify:no-secrets pass.
10. pnpm verify:artifacts pass.
11. pnpm typecheck pass.
12. pnpm lint pass.
13. pnpm test pass.
14. pnpm test:contract pass.
15. pnpm test:integration pass.
16. pnpm wb8:gate -- --self-test pass.
17. pnpm audit:snapshot -- --dry-run pass.
18. Audit ledger chain không đứt.
19. ThreadTrace coverage không có blocker.
20. Không còn defect severity BLOCKER hoặc MAJOR.
21. Nếu còn MINOR thì phải vào Quality Debt Ledger.
22. C2 đọc handoff pack và ra Owner Decision.
```

---

# 6. Câu lệnh chuẩn để C2 giao từng WorkUnit cho AI thi công

C2 có thể dùng mẫu này cho từng AI:

```text
Bạn là AI thi công trong Apex Factory G1.

Bạn chỉ được làm WorkUnit: WU-XXX.
Bạn chỉ được sửa allowedPaths được ghi trong WorkUnit.
Bạn không được tự tạo thư mục, endpoint, role, dependency, hoặc contract mới.
Bạn không được sửa file ngoài allowedPaths.
Bạn không được báo “đã xong/đã verify/rất tốt” nếu không có evidence.

Nếu thiếu dữ liệu, trả:
BLOCKED_DEPENDENCY_MISSING hoặc BLOCKED_NEEDS_C2_APPROVAL.

Nếu task quá lớn, trả:
WORKUNIT_TOO_LARGE_NEEDS_SPLIT.

Khi nộp, bắt buộc cung cấp:
1. summaryVi
2. filesChanged
3. sha256 từng file
4. commandsRun với exitCode
5. evidence refs/log refs
6. knownLimitations
7. xác nhận không sửa ngoài allowedPaths
```

---

# 7. Kết luận cho C2

`AF-G1-WU-PLAN-001` đã băm Factory Kernel thành **48 WorkUnit nhỏ, có thứ tự, có allowedPaths, có đầu ra bắt buộc, có lệnh W/B8 kiểm định**.

Thiết kế này nhằm chặn trực tiếp các lỗi của AI thi công cấp thấp:

```text
Tự bịa thư mục        → allowedPaths + manifest + W/B8 G1
Nhớ nhầm file         → submission packet + hash + file list check
Lách contract         → OpenAPI/UI binding contract gate
Không chạy test       → G4/G5/G8 evidence gate
Báo khống             → evidence mandatory + banned language rule
Sửa lan man           → WorkUnit budget + path jail
Lộ nội bộ             → security/privacy + C2 leak scanner
Đóng việc ẩu          → ThreadTrace coverage + Owner Decision
```

Bước kế tiếp sau khi C2 duyệt plan này:

```text
AF-G1-WU-001-PACKET
Gói giao việc chi tiết cho AI thi công đầu tiên: Root Workspace Bootstrap
```

Tôi đã dừng tại đúng yêu cầu hiện tại: **xuất danh sách kế hoạch WorkUnit cho Factory Kernel**.
