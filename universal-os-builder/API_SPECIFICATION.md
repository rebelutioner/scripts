# Universal OS Builder - GraphQL API Specification

## Schema Overview

### Query Operations

```graphql
type Query {
  # Project Management
  project(id: ID!): Project
  projects(first: Int, after: String): ProjectConnection!
  myProjects(first: Int = 10): [Project!]!
  
  # Builds
  build(id: ID!): Build
  builds(projectId: ID!, first: Int = 10, after: String): BuildConnection!
  
  # Repositories
  repository(id: ID!): Repository
  repositories(projectId: ID!): [Repository!]!
  
  # Analysis & Patches
  compatibilityReport(projectId: ID!): CompatibilityReport
  patches(
    projectId: ID!
    buildId: ID
    status: PatchStatus
  ): [Patch!]!
  
  # Logs & Artifacts
  buildLogs(buildId: ID!, tail: Int = 100): BuildLogs!
  buildArtifacts(buildId: ID!): [Artifact!]!
  
  # Audit Trail
  auditLogs(
    projectId: ID!
    first: Int = 50
    after: String
  ): AuditLogConnection!
  
  # User Profile
  me: User!
  user(id: ID!): User
}

type Mutation {
  # Project Operations
  createProject(input: CreateProjectInput!): Project!
  updateProject(id: ID!, input: UpdateProjectInput!): Project!
  deleteProject(id: ID!): Boolean!
  
  # Repository Management
  addRepository(projectId: ID!, input: AddRepositoryInput!): Repository!
  updateRepository(id: ID!, input: UpdateRepositoryInput!): Repository!
  removeRepository(id: ID!): Boolean!
  syncRepositories(projectId: ID!): SyncResult!
  
  # Build Operations
  createBuild(projectId: ID!, input: CreateBuildInput!): Build!
  triggerBuild(buildId: ID!): Build!
  cancelBuild(buildId: ID!): Build!
  retryBuild(buildId: ID!): Build!
  
  # Patch Management
  generatePatches(projectId: ID!): GeneratePatchesResult!
  approvePatch(patchId: ID!): Patch!
  rejectPatch(patchId: ID!, reason: String): Patch!
  applyPatches(buildId: ID!, patchIds: [ID!]!): ApplyResult!
  
  # GitHub Integration
  connectGitHub(code: String!): AuthResult!
  disconnectGitHub: Boolean!
  createBuildWorkflow(
    projectId: ID!
    input: WorkflowInput!
  ): WorkflowResult!
  
  # User Management
  updateProfile(input: UpdateProfileInput!): User!
  inviteCollaborator(projectId: ID!, email: String!): Invitation!
}

type Subscription {
  # Real-time Updates
  buildProgress(buildId: ID!): BuildProgressUpdate!
  buildLogs(buildId: ID!): LogLine!
  patchGenerated(projectId: ID!): Patch!
}
```

### Type Definitions

```graphql
type Project {
  id: ID!
  name: String!
  description: String
  owner: User!
  platform: Platform!
  targetVersion: String!
  repositories: [Repository!]!
  builds(first: Int = 10): [Build!]!
  compatibilityReport: CompatibilityReport
  collaborators: [User!]!
  settings: ProjectSettings!
  createdAt: DateTime!
  updatedAt: DateTime!
}

type Repository {
  id: ID!
  projectId: ID!
  type: RepositoryType!
  url: String!
  branch: String!
  manifestUrl: String
  syncedAt: DateTime
  metadata: RepositoryMetadata!
  status: RepositoryStatus!
}

type RepositoryMetadata {
  deviceCodename: String
  soc: String
  osVersion: String
  kernelVersion: String
  dependencies: [String!]!
  properties: [KeyValue!]!
}

type CompatibilityReport {
  id: ID!
  projectId: ID!
  score: Int! # 0-100
  status: CompatibilityStatus!
  issues: [CompatibilityIssue!]!
  generatedAt: DateTime!
  updatedAt: DateTime!
}

type CompatibilityIssue {
  id: ID!
  severity: IssueSeverity!
  category: String!
  description: String!
  suggestion: String!
  confidence: Float! # 0.0-1.0
  evidence: [String!]
}

type Build {
  id: ID!
  projectId: ID!
  number: Int!
  status: BuildStatus!
  variant: String!
  buildType: BuildType!
  startedAt: DateTime
  completedAt: DateTime
  duration: Int # seconds
  logs: [LogFile!]!
  artifacts: [Artifact!]!
  errors: [BuildError!]!
  patches: [Patch!]!
  progress: BuildProgress!
}

type Patch {
  id: ID!
  projectId: ID!
  buildId: ID
  sourceFile: String!
  status: PatchStatus!
  diff: String!
  explanation: String!
  riskAssessment: RiskLevel!
  confidence: Float! # 0.0-1.0
  reviewedBy: User
  reviewedAt: DateTime
  appliedAt: DateTime
  rollbackAvailableUntil: DateTime
}

type Artifact {
  id: ID!
  buildId: ID!
  name: String!
  mimeType: String!
  size: Int!
  sha256: String!
  url: String!
  createdAt: DateTime!
}

type User {
  id: ID!
  login: String!
  name: String
  email: String
  avatarUrl: String
  githubId: String
  role: UserRole!
  createdAt: DateTime!
}

type AuditLog {
  id: ID!
  projectId: ID!
  userId: ID!
  action: String!
  resource: String!
  resourceId: ID!
  changes: AuditChanges!
  timestamp: DateTime!
  ipAddress: String
}

enum Platform {
  ANDROID
  LINUX
  CHROMEOS
  EMBEDDED
}

enum RepositoryType {
  ROM_BASE
  DEVICE_TREE
  KERNEL
  VENDOR
  HAL
  HARDWARE
}

enum BuildStatus {
  PENDING
  SYNCING
  BUILDING
  PACKAGING
  SUCCESS
  FAILED
  CANCELLED
}

enum PatchStatus {
  GENERATED
  REVIEWED
  APPROVED
  REJECTED
  APPLIED
}

enum IssueSeverity {
  CRITICAL
  WARNING
  INFO
}

enum RiskLevel {
  LOW
  MEDIUM
  HIGH
}
```

### Input Types

```graphql
input CreateProjectInput {
  name: String!
  description: String
  platform: Platform!
  targetVersion: String!
}

input UpdateProjectInput {
  name: String
  description: String
  targetVersion: String
}

input AddRepositoryInput {
  type: RepositoryType!
  url: String!
  branch: String = "main"
  manifestUrl: String
}

input CreateBuildInput {
  variant: String!
  buildType: BuildType!
  environmentVariables: [KeyValueInput!]
  selectedPatches: [ID!]
}

input WorkflowInput {
  name: String!
  triggers: [WorkflowTrigger!]!
  environment: [KeyValueInput!]
  notifications: NotificationConfig
}

input NotificationConfig {
  discord: DiscordNotification
  telegram: TelegramNotification
  slack: SlackNotification
}
```

## Error Handling

```graphql
type ErrorDetail {
  code: String!
  message: String!
  field: String
  details: [String!]
}

type Query {
  exampleMutation: Result!
}

type Result {
  success: Boolean!
  data: ResultData
  errors: [ErrorDetail!]
}
```

## Authentication

All requests must include a JWT token in the Authorization header:

```
Authorization: Bearer <jwt_token>
```

OAuth 2.0 GitHub flow for initial authentication.
