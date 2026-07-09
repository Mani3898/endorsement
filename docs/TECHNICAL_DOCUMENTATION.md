# Technical Documentation - Endorsement Automation Portal

## Table of Contents
1. [Project Overview](#project-overview)
2. [Architecture & Technology Stack](#architecture--technology-stack)
3. [Project Structure](#project-structure)
4. [API Design & Workflow](#api-design--workflow)
5. [Database Design](#database-design)
6. [Deployment & DevOps](#deployment--devops)
7. [Configuration Management](#configuration-management)
8. [Error Handling & Logging](#error-handling--logging)
9. [Integration Points](#integration-points)
10. [Performance & Scalability](#performance--scalability)
11. [Security Considerations](#security-considerations)
12. [Troubleshooting Guide](#troubleshooting-guide)

---

## 1. Project Overview

### Business Context
The Endorsement Automation Portal automates the medical insurance policy endorsement process for employee additions and deletions. The system processes 10,000+ tickets monthly, reducing manual verification workload and minimizing human error.

### Key Objectives
- Automate census file validation against supporting documents
- Validate E-card information received from TPA
- Generate compliance certificates (COC, COI, GroupCOI, JAFZA, DAFZA)
- Integrate with Zoho ManageEngine ServiceDesk Plus (SDP)
- Ensure regulatory compliance and audit trails

### Scope
**In Scope:**
- Census file validation (Step 3)
- E-card validation (Step 7)
- Certificate generation and management
- Document extraction and processing

**Out of Scope (Future):**
- Automated mail sending to TPA (Step 4)
- Automated mail sending to Broker (Step 8)

---

## 2. Architecture & Technology Stack

### Technology Stack

| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| Framework | .NET | 8.0 | Core framework for API & Web |
| Web Project | ASP.NET Core MVC | 8.0 | Web UI for team members |
| API | ASP.NET Core REST API | 8.0 | Backend services |
| Database | MSSQL Server | Latest | Data persistence |
| Document Processing | Azure Document Intelligence | Latest | Extract data from PDFs/documents |
| Excel Processing | OpenXML SDK | Latest | Parse census Excel files |
| File Upload/Download | Azure SharePoint & Graph API | Latest | Certificate management |
| Logging | Serilog | Latest | Structured logging |
| Data Mapping | AutoMapper | Latest | DTO to Model mapping |
| Message Queue | RabbitMQ | Latest | Async request processing |
| Hosting | Azure Virtual Machine (UAT) / On-Premise VM (Prod) | - | Deployment environment |
| Ticketing System | Zoho ManageEngine ServiceDesk Plus | Latest | Integration point |

### High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                     Zoho SDP (Ticketing System)                 │
│              dxbmedicalendorsement@qicuae.com                   │
└────────────────────────┬────────────────────────────────────────┘
                         │
                    [Webhooks]
                         │
         ┌───────────────┼───────────────┐
         │               │               │
    [Broker Mail] [TPA Mail]      [New Conversation]
         │               │               │
         └───────────────┼───────────────┘
                         │
              ┌──────────▼──────────┐
              │  API (REST Service) │
              │  - Census Validation│
              │  - Ecard Validation │
              │  - Certificate Gen  │
              └──────────┬──────────┘
                         │
         ┌───────────────┼───────────────┐
         │               │               │
    [RabbitMQ]    [Document Extract]  [Database]
    [Processing]  - Azure Doc Intel    (MSSQL)
                  - OpenXML for Excel
         │               │               │
         └───────────────┼───────────────┘
                         │
              ┌──────────▼──────────┐
              │  Web Portal (MVC)   │
              │  - Dashboard        │
              │  - Ticket Review    │
              │  - Manual Override  │
              └─────────────────────┘
```

### Architectural Patterns

**Repository Pattern (API Layer)**
- Abstracts data access logic
- Enables easy testing and database switching

**Service Layer Pattern**
- Encapsulates business logic
- Ensures code reusability

**Fire-and-Forget Webhook Pattern**
- Non-blocking webhook processing
- Enhanced system reliability

---

## 3. Project Structure

### Solution Organization

```
EndorsementAutomation.sln
│
├── EndorsementAutomation.API/
│   ├── Controllers/
│   │   ├── CensusValidationController.cs
│   │   ├── EcardValidationController.cs
│   │   ├── CertificateController.cs
│   │   └── DocumentController.cs
│   │
│   ├── Dtos/
│   │   ├── CensusValidationRequestDto.cs
│   │   ├── EcardValidationRequestDto.cs
│   │   ├── ValidationResultDto.cs
│   │   └── CertificateRequestDto.cs
│   │
│   ├── Models/
│   │   ├── CensusRecord.cs
│   │   ├── EcardData.cs
│   │   ├── ValidationFinding.cs
│   │   ├── Certificate.cs
│   │   └── TicketAttachment.cs
│   │
│   ├── Repository/
│   │   ├── IRepository.cs
│   │   ├── BaseRepository.cs
│   │   ├── CensusRepository.cs
│   │   ├── EcardRepository.cs
│   │   └── CertificateRepository.cs
│   │
│   ├── Service/
│   │   ├── ICensusValidationService.cs
│   │   ├── CensusValidationService.cs
│   │   ├── IEcardValidationService.cs
│   │   ├── EcardValidationService.cs
│   │   ├── ICertificateService.cs
│   │   ├── CertificateService.cs
│   │   ├── IDocumentExtractService.cs
│   │   └── DocumentExtractService.cs
│   │
│   ├── MappingProfiles/
│   │   └── AutoMapperProfile.cs
│   │
│   ├── Utilities/
│   │   ├── ExcelHelper.cs
│   │   ├── DocumentIntelligenceHelper.cs
│   │   ├── SharePointHelper.cs
│   │   ├── SdpIntegrationHelper.cs
│   │   ├── ValidationHelper.cs
│   │   └── Constants.cs
│   │
│   ├── Exceptions/
│   │   ├── ValidationException.cs
│   │   ├── DocumentProcessingException.cs
│   │   ├── SdpIntegrationException.cs
│   │   └── CertificateGenerationException.cs
│   │
│   ├── MessageQueue/
│   │   ├── RabbitMqService.cs
│   │   ├── IMessageQueueService.cs
│   │   └── EndorsementRequestMessage.cs
│   │
│   ├── appsettings.json
│   ├── appsettings.Development.json
│   ├── appsettings.UAT.json
│   ├── appsettings.Production.json
│   └── Program.cs
│
├── EndorsementAutomation.Web/
│   ├── Controllers/
│   │   ├── DashboardController.cs
│   │   ├── TicketController.cs
│   │   └── CertificateController.cs
│   │
│   ├── Models/
│   │   └── [View Models]
│   │
│   ├── Views/
│   │   ├── Dashboard/
│   │   ├── Ticket/
│   │   └── Certificate/
│   │
│   ├── wwwroot/
│   │   ├── css/
│   │   ├── js/
│   │   └── images/
│   │
│   ├── appsettings.json
│   └── Program.cs
│
└── EndorsementAutomation.Tests/
    ├── UnitTests/
    ├── IntegrationTests/
    └── TestData/
```

### Folder Responsibilities

| Folder | Responsibility |
|--------|-----------------|
| Controllers | HTTP request handling & response |
| Dtos | Data transfer objects for API contracts |
| Models | Database entities & domain models |
| Repository | Database CRUD operations |
| Service | Business logic & validation rules |
| MappingProfiles | Object-to-object mapping configuration |
| Utilities | Static helpers & common functions |
| Exceptions | Custom exception definitions |
| MessageQueue | RabbitMQ integration & message handling |

---

## 4. API Design & Workflow

### API Endpoints Overview

#### Census Validation API
```
POST /api/v1/census-validation/validate
Content-Type: application/json

Request:
{
  "ticketNo": "TKT-2024-001",
  "policyNo": "P2420000327-6",
  "sponsor": "Al Abbar Aluminium",
  "category": "Cat-D Employee",
  "effectiveDate": "2024-04-15",
  "censusBinaryData": "<base64-excel>",
  "attachments": [
    {
      "fileName": "Passport.pdf",
      "fileBinaryData": "<base64-pdf>",
      "documentType": "Passport"
    }
  ]
}

Response:
{
  "ticketNo": "TKT-2024-001",
  "validationStatus": "CompletedWithFindings",
  "totalRecords": 19,
  "validRecords": 17,
  "recordsWithFindings": 2,
  "findings": [
    {
      "rowNumber": 5,
      "memberId": "EMP-005",
      "findingType": "DOB_Mismatch",
      "description": "Date of Birth in census does not match with Passport",
      "severity": "Critical",
      "suggestedAction": "Contact Broker for clarification"
    }
  ],
  "processedAt": "2024-07-09T10:30:00Z"
}
```

#### E-card Validation API
```
POST /api/v1/ecard-validation/validate
Content-Type: application/json

Request:
{
  "ticketNo": "TKT-2024-001",
  "policyNo": "P2420000327-6",
  "ecardBinaryData": "<base64-pdf>",
  "originalCensusData": {
    "records": [...]
  }
}

Response:
{
  "ticketNo": "TKT-2024-001",
  "validationStatus": "Completed",
  "totalEcards": 19,
  "validEcards": 19,
  "ecardWithFindings": 0,
  "findings": [],
  "processedAt": "2024-07-09T11:45:00Z"
}
```

#### Certificate Generation API
```
POST /api/v1/certificates/generate
Content-Type: application/json

Request:
{
  "ticketNo": "TKT-2024-001",
  "certificateType": "COC",  // COC, COI, GroupCOI, JAFZA, DAFZA
  "scope": "Individual",  // Individual or Group
  "policyDetails": {...}
}

Response:
{
  "certificateId": "CERT-2024-001",
  "certificateUrl": "https://sharepoint.../files/CERT-2024-001.pdf",
  "generatedAt": "2024-07-09T12:00:00Z",
  "attachedToTicket": true
}
```

### Request Processing Flow

#### Step 1: Initial Document Extraction
```
Incoming Ticket from SDP
    ↓
Extract Attachments (from attachment section & mail body links)
    ↓
Separate Excel & PDF documents
    ↓
Put Request in RabbitMQ Queue
    ↓
[Async Processing Begins]
```

#### Step 2: Entry-Level Validation
```
Excel Validation:
  - Check file format matches TPA requirements
  - Validate column headers
  - Check mandatory fields are populated

PDF Validation:
  - Validate file is readable
  - Extract document type (Passport, Visa, Labour Card, etc.)
```

#### Step 3: Document Extraction
```
Excel Extraction:
  - Use OpenXML SDK
  - Parse census records
  - Extract member data

PDF Extraction:
  - Use Azure Document Intelligence
  - Extract text & structured data
  - OCR for handwritten documents
```

#### Step 4: Major Validation
```
Business Rules Validation:
  - Match census data against extracted documents
  - Apply category-specific rules
  - Check compliance requirements
  - Mark findings/discrepancies

Result:
  - Generate validation findings report
  - Send notification to SDP ticket
```

#### Step 5: Post-Validation Actions
```
If Findings Exist:
  - Add notes to SDP ticket
  - Notify Broker of discrepancies
  - Wait for Broker response
  - Resume validation with updated data

If No Findings:
  - Mark census as validated
  - Prepare for TPA transmission
```

### Webhook Integration with SDP

#### Business Rules & Custom Triggers

**Business Rule 1: Broker Email Detection**
```
Condition: Email from: [listed_broker_emails]
Action: Change ticket status to "ReceivedFromBroker"
```

**Business Rule 2: TPA Email Detection**
```
Condition: Email from: [listed_tpa_emails]
Action: Change ticket status to "ReceivedFromTPA"
```

#### Custom Triggers (Webhooks)

| Trigger | Condition | Action |
|---------|-----------|--------|
| Census Validation | Status → ReceivedFromBroker | Call CensusValidationAPI |
| E-card Validation | Status → ReceivedFromTPA | Call EcardValidationAPI |
| Census Update | New conversation + Status = ReceivedFromBroker | Call UpdateCensusValidationAPI |
| E-card Update | New conversation + Status = ReceivedFromTPA | Call UpdateEcardValidationAPI |
| COC Generation | Status → InitiateCOC | Call CertificateAPI(COC) |
| Individual COI | Status → InitiateIndividualCOI | Call CertificateAPI(IndividualCOI) |
| Group COI | Status → InitiateGroupCOI | Call CertificateAPI(GroupCOI) |
| JAFZA Certificate | Status → InitiateJAFZA | Call CertificateAPI(JAFZA) |
| DAFZA Certificate | Status → InitiateDAFZA | Call CertificateAPI(DAFZA) |

### Certificate Generation Flow

```
Certificate Request
    ↓
Validate Ticket & Policy Data
    ↓
Generate Certificate Template
    ↓
Upload to SharePoint via Graph API
    ↓
Generate Download Link
    ↓
Attach Certificate to SDP Ticket Conversation
    ↓
Log Certificate Generation Event
```

---

## 5. Database Design

### Database Schema Overview

```sql
-- Census Records Table
CREATE TABLE CensusRecords (
    Id INT PRIMARY KEY IDENTITY,
    TicketNo NVARCHAR(50) NOT NULL,
    PolicyNo NVARCHAR(50) NOT NULL,
    MemberId NVARCHAR(50) NOT NULL,
    MemberName NVARCHAR(200) NOT NULL,
    DateOfBirth DATE,
    EmployeeId NVARCHAR(50),
    Category NVARCHAR(50),
    ValidationStatus NVARCHAR(20), -- Pending, Valid, Invalid, RequiresReview
    ProcessedAt DATETIME,
    CreatedAt DATETIME DEFAULT GETDATE(),
    UpdatedAt DATETIME,
    FOREIGN KEY (TicketNo) REFERENCES Tickets(TicketNo)
);

-- Validation Findings Table
CREATE TABLE ValidationFindings (
    Id INT PRIMARY KEY IDENTITY,
    CensusRecordId INT NOT NULL,
    FindingType NVARCHAR(50), -- DOB_Mismatch, Name_Mismatch, etc.
    Description NVARCHAR(MAX),
    Severity NVARCHAR(20), -- Critical, Warning, Info
    SuggestedAction NVARCHAR(MAX),
    CreatedAt DATETIME DEFAULT GETDATE(),
    FOREIGN KEY (CensusRecordId) REFERENCES CensusRecords(Id)
);

-- Ecard Records Table
CREATE TABLE EcardRecords (
    Id INT PRIMARY KEY IDENTITY,
    TicketNo NVARCHAR(50) NOT NULL,
    MemberId NVARCHAR(50) NOT NULL,
    CardNo NVARCHAR(50),
    MemberName NVARCHAR(200),
    DateOfBirth DATE,
    EmployeeId NVARCHAR(50),
    Category NVARCHAR(50),
    ValidityDate DATE,
    ValidationStatus NVARCHAR(20), -- Valid, Invalid, Expired
    ProcessedAt DATETIME,
    CreatedAt DATETIME DEFAULT GETDATE(),
    UpdatedAt DATETIME,
    FOREIGN KEY (TicketNo) REFERENCES Tickets(TicketNo)
);

-- Tickets Table
CREATE TABLE Tickets (
    TicketNo NVARCHAR(50) PRIMARY KEY,
    PolicyNo NVARCHAR(50) NOT NULL,
    Sponsor NVARCHAR(200),
    BrokerEmail NVARCHAR(100),
    RequestType NVARCHAR(20), -- Addition, Deletion
    Status NVARCHAR(50), -- ReceivedFromBroker, ProcessingCensus, etc.
    EffectiveDate DATE,
    CreatedAt DATETIME DEFAULT GETDATE(),
    UpdatedAt DATETIME
);

-- Certificates Table
CREATE TABLE Certificates (
    CertificateId NVARCHAR(50) PRIMARY KEY,
    TicketNo NVARCHAR(50) NOT NULL,
    CertificateType NVARCHAR(50), -- COC, COI, GroupCOI, JAFZA, DAFZA
    CertificateScope NVARCHAR(20), -- Individual, Group
    SharePointUrl NVARCHAR(MAX),
    Status NVARCHAR(20), -- Generated, Attached, Sent
    GeneratedAt DATETIME,
    CreatedAt DATETIME DEFAULT GETDATE(),
    FOREIGN KEY (TicketNo) REFERENCES Tickets(TicketNo)
);

-- Processing Files Table
CREATE TABLE ProcessingFiles (
    Id INT PRIMARY KEY IDENTITY,
    TicketNo NVARCHAR(50) NOT NULL,
    FileType NVARCHAR(20), -- Excel, PDF, Document
    FileName NVARCHAR(255),
    FilePath NVARCHAR(MAX),
    FileSize BIGINT,
    ProcessingStatus NVARCHAR(20), -- Pending, Extracted, Processed
    ProcessedAt DATETIME,
    CreatedAt DATETIME DEFAULT GETDATE(),
    FOREIGN KEY (TicketNo) REFERENCES Tickets(TicketNo)
);
```

### Database Indexing Strategy

```sql
-- Performance Indexes
CREATE INDEX IX_CensusRecords_TicketNo ON CensusRecords(TicketNo);
CREATE INDEX IX_CensusRecords_ValidationStatus ON CensusRecords(ValidationStatus);
CREATE INDEX IX_EcardRecords_TicketNo ON EcardRecords(TicketNo);
CREATE INDEX IX_Tickets_Status ON Tickets(Status);
CREATE INDEX IX_Certificates_TicketNo ON Certificates(TicketNo);
```

---

## 6. Deployment & DevOps

### Environment Configuration

| Environment | Server | Branch | Database | SDP Integration |
|-------------|--------|--------|----------|-----------------|
| Development | Azure VM | development | MSSQL (Local) | Mocked |
| UAT | Azure VM | development* | MSSQL | SDP Integrated |
| Production | On-Premise VM | main | MSSQL | SDP Integrated |

*Note: Development branch is published to UAT since SDP is only available in UAT

### Deployment Process

#### Manual Deployment Steps

1. **Build Generation (Visual Studio)**
   ```
   Right-click Project → Publish → Folder → Finish → Publish
   ```

2. **Pre-Deployment Checklist**
   ```
   ☐ All code merged to target branch
   ☐ Unit tests passed
   ☐ Connection strings updated
   ☐ Configuration files reviewed
   ☐ Database migrations prepared
   ☐ Web & API sites stopped on VM
   ```

3. **File Deployment**
   ```
   Copy build artifacts to VM configured site folder:
   - API: C:\inetpub\wwwroot\QICEndorsementAPI\
   - Web: C:\inetpub\wwwroot\QICEndorsementWeb\
   ```

4. **Post-Deployment**
   ```
   ☐ Start Web & API sites
   ☐ Verify application startup
   ☐ Test key endpoints
   ☐ Monitor logs for errors
   ☐ Notify stakeholders
   ```

### Branch Strategy

```
main (Production)
  ├── Deploy to: On-Premise VM
  ├── Database: Production MSSQL
  └── Deployment: Manual via CI/CD team

development (UAT & Development)
  ├── Deploy to: Azure VM
  ├── Database: UAT MSSQL
  └── Deploy to: Development environment

Feature Branch
  └── → PR → Code Review → Merge to development
```

### Environment Variable Management

```
Development:
  - Local connection strings
  - Mock Azure services
  - Debug logging enabled

UAT:
  - UAT connection strings
  - Real Azure Document Intelligence
  - SharePoint test tenant
  - SDP webhook URLs

Production:
  - Production connection strings
  - Production Azure services
  - Production SharePoint
  - SDP production URLs
```

---

## 7. Configuration Management

### appsettings.json Structure

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning"
    }
  },
  "ConnectionStrings": {
    "DefaultConnection": "Server=.;Database=EndorsementDB;Trusted_Connection=true;"
  },
  "AzureDocumentIntelligence": {
    "Endpoint": "https://<region>.api.cognitive.microsoft.com/",
    "ApiKey": "YOUR_API_KEY",
    "ModelId": "prebuilt-document"
  },
  "AzureStorage": {
    "ConnectionString": "DefaultEndpointsProtocol=https;...",
    "ContainerName": "endorsement-files"
  },
  "SharePoint": {
    "TenantId": "YOUR_TENANT_ID",
    "ClientId": "YOUR_CLIENT_ID",
    "ClientSecret": "YOUR_CLIENT_SECRET",
    "SiteUrl": "https://<tenant>.sharepoint.com/sites/EndorsementPortal",
    "CertificateLibrary": "Certificates"
  },
  "SdpIntegration": {
    "ApiUrl": "https://sdp.qicuae.com/api/v3/",
    "ApiKey": "YOUR_API_KEY",
    "TechnicianiId": "YOUR_TECHNICIAN_ID",
    "WebhookSecret": "YOUR_WEBHOOK_SECRET"
  },
  "RabbitMq": {
    "HostName": "localhost",
    "Port": 5672,
    "UserName": "guest",
    "Password": "guest",
    "VirtualHost": "/",
    "QueueName": "endorsement-requests",
    "PrefetchCount": 5
  },
  "FileStorage": {
    "PolicyFilesPath": "C:\\QICEndorsementPortal\\PolicyFiles\\",
    "LogsPath": "C:\\QICLogs\\Logs\\",
    "TempProcessingPath": "C:\\QICEndorsementPortal\\Temp\\"
  },
  "Serilog": {
    "MinimumLevel": "Information",
    "WriteTo": [
      {
        "Name": "File",
        "Args": {
          "path": "C:\\QICLogs\\Logs\\log-{Date}.txt",
          "rollingInterval": "Day",
          "outputTemplate": "{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} [{Level:u3}] {Message:lj}{NewLine}{Exception}"
        }
      }
    ]
  },
  "ValidationRules": {
    "MaxExcelFileSize": 5242880,
    "MaxPdfFileSize": 10485760,
    "AllowedDocumentTypes": ["Passport", "Visa", "LabourCard", "Emirates_ID"],
    "RequiredCensusColumns": ["MemberId", "Name", "DOB", "EmployeeId", "Category"]
  },
  "TpaConfiguration": {
    "RiskAssumedTpas": ["TPA001", "TPA002"],
    "StandardTpas": ["TPA003", "TPA004"]
  }
}
```

### Configuration Management Best Practices

```
✓ Secrets stored in Azure Key Vault (Production)
✓ Sensitive data encrypted in transit
✓ Environment-specific config files
✓ No hardcoded credentials in code
✓ Configuration validation at startup
✓ Audit logging for configuration changes
```

---

## 8. Error Handling & Logging

### Custom Exception Hierarchy

```csharp
Exception
├── EndorsementException (Base)
│   ├── ValidationException
│   │   ├── ExcelValidationException
│   │   ├── DocumentValidationException
│   │   └── BusinessRuleViolationException
│   ├── DocumentProcessingException
│   │   ├── ExcelExtractionException
│   │   ├── PdfExtractionException
│   │   └── AzureDocumentIntelligenceException
│   ├── SdpIntegrationException
│   │   ├── TicketFetchException
│   │   ├── AttachmentDownloadException
│   │   └── NotificationSendException
│   ├── CertificateGenerationException
│   │   ├── SharePointUploadException
│   │   └── GraphApiException
│   └── ConfigurationException
```

### Logging Strategy

#### Log Levels & Usage

```
FATAL    - Critical system failures (app restart needed)
ERROR    - Unhandled exceptions, failed validations
WARNING  - Non-critical issues, retryable failures
INFO     - Process milestones, request/response summaries
DEBUG    - Detailed execution flow, variable values
VERBOSE  - Extremely detailed, useful for troubleshooting
```

#### Log File Structure

```
Location: C:\QICLogs\Logs\log-{date}.txt

Example Entry:
2024-07-09 10:30:45.123 +04:00 [INF] Validation started - TicketNo: TKT-2024-001, RecordCount: 19
2024-07-09 10:30:46.456 +04:00 [DBG] Processing record: EMP-005, DOB: 1990-05-15
2024-07-09 10:30:47.789 +04:00 [ERR] DOB mismatch found - Census: 1990-05-15, Document: 1990-05-16
2024-07-09 10:30:48.901 +04:00 [INF] Validation completed - Valid: 18, Invalid: 1
```

#### Structured Logging Properties

```csharp
LogContext.PushProperty("TicketNo", ticketNo);
LogContext.PushProperty("UserId", userId);
LogContext.PushProperty("RecordCount", recordCount);
LogContext.PushProperty("ProcessingTime", stopwatch.ElapsedMilliseconds);

_logger.Information("Validation completed successfully");
// Output includes: TicketNo, UserId, RecordCount, ProcessingTime
```

#### Correlation IDs

```csharp
// Each request gets unique correlation ID for tracing
public class RequestLoggingMiddleware
{
    public async Task InvokeAsync(HttpContext context)
    {
        var correlationId = context.Request.Headers
            .FirstOrDefault(x => x.Key == "X-Correlation-ID").Value
            .FirstOrDefault() ?? Guid.NewGuid().ToString();
            
        LogContext.PushProperty("CorrelationId", correlationId);
        // All logs in this request include CorrelationId
    }
}
```

---

## 9. Integration Points

### Zoho SDP Integration

#### Authentication
```
API Method: API Key based authentication
Header: Authorization: Zoho-Authtoken {API_KEY}
```

#### Key APIs Used

1. **Fetch Ticket Details**
   ```
   GET /api/v3/tickets/{ticketId}
   ```

2. **Download Attachments**
   ```
   GET /api/v3/tickets/{ticketId}/attachments/{attachmentId}
   ```

3. **Add Note to Ticket**
   ```
   POST /api/v3/tickets/{ticketId}/conversations
   {
     "responseType": "note",
     "body": "Validation findings from system..."
   }
   ```

4. **Update Ticket Status**
   ```
   PATCH /api/v3/tickets/{ticketId}
   {
     "status": "ReceivedFromBroker"
   }
   ```

#### Webhook Receiving
```
Endpoint: POST /api/v1/webhooks/sdp
Authorization: Bearer {WEBHOOK_SECRET}
Content-Type: application/json

Event Types:
- ticket.created
- ticket.updated
- ticket.conversation.added
```

### Azure Document Intelligence Integration

#### Document Processing Workflow
```csharp
public async Task<ExtractedDocumentData> ExtractDocumentAsync(Stream pdfStream)
{
    var client = new DocumentAnalysisClient(endpoint, credential);
    
    using (pdfStream)
    {
        var operation = await client.AnalyzeDocumentAsync(
            WaitUntil.Completed, 
            "prebuilt-document", 
            pdfStream
        );
        
        var result = operation.Value;
        
        return new ExtractedDocumentData
        {
            Text = result.Content,
            Tables = result.Tables,
            KeyValuePairs = result.KeyValuePairs,
            Confidence = result.Confidence
        };
    }
}
```

#### Supported Document Types
- Passports
- Visas
- Labour Cards
- Emirates ID
- Custom forms

### SharePoint & Graph API Integration

#### Certificate Upload & Download
```csharp
public async Task<string> UploadCertificateAsync(
    string fileName, 
    Stream fileStream, 
    string certificateType)
{
    var graphClient = new GraphServiceClient(authProvider);
    
    var driveItem = await graphClient.Sites["site-id"]
        .Drive.Root.Children[certificateType]
        .ItemWithPath(fileName)
        .Content
        .PutAsync<DriveItem>(fileStream);
    
    return driveItem.WebUrl;
}
```

#### Folder Structure
```
SharePoint/Certificates/
├── COC/
├── COI_Individual/
├── COI_Group/
├── JAFZA/
└── DAFZA/
```

### RabbitMQ Integration

#### Message Queue Architecture

```csharp
public interface IMessageQueueService
{
    Task PublishEndorsementRequestAsync(EndorsementRequestMessage request);
    Task SubscribeToEndorsementRequestsAsync();
}

public class EndorsementRequestMessage
{
    public string TicketNo { get; set; }
    public string PolicyNo { get; set; }
    public RequestType Type { get; set; } // Census or Ecard
    public byte[] CensusData { get; set; }
    public List<byte[]> Attachments { get; set; }
    public DateTime PublishedAt { get; set; }
}
```

#### Queue Configuration
```
Queue Name: endorsement-requests
Exchange: endorsement-exchange
Routing Key: endorsement.validation
Prefetch Count: 5 (process 5 items concurrently)
Dead Letter Queue: endorsement-dlq (for failed messages)
```

#### Message Processing Flow
```
Message Published
    ↓
[RabbitMQ Queue]
    ↓
Consumer 1, Consumer 2, Consumer 3 (Parallel Processing)
    ↓
Process Document
    ↓
Send Notification to SDP
    ↓
Acknowledge to Queue
    ↓
Delete from Queue
```

---

## 10. Performance & Scalability

### Scalability Measures

#### RabbitMQ Queue System
```
Problem: System overload when multiple tickets arrive simultaneously
Solution: Implemented RabbitMQ for asynchronous processing

Benefits:
✓ Prevents thread exhaustion
✓ Queue backpressure management
✓ Graceful degradation
✓ Dead letter queue for failed messages
✓ Horizontal scaling capability
```

#### Connection Pooling
```
MSSQL Connection Pool:
- Min Pool Size: 5
- Max Pool Size: 100
- Connection Lifetime: 300 seconds

Azure Document Intelligence:
- Reuse client instance
- Connection pooling at HTTP layer
```

#### Caching Strategy
```
Cached Items:
- TPA Configuration (rarely changes)
- Broker/TPA email mappings
- Validation rules
- Document type definitions

Cache Duration: 1 hour
Invalidation: Manual trigger or time-based
```

### Performance Optimization

#### Database Query Optimization
```sql
-- Good: Indexed query
SELECT * FROM CensusRecords 
WHERE TicketNo = @ticketNo 
AND ValidationStatus = 'Valid'

-- Execution Time: <100ms

-- Bad: Full table scan
SELECT * FROM CensusRecords 
WHERE MemberName LIKE '%John%'

-- Execution Time: >5000ms
```

#### Batch Processing
```csharp
// Process census records in batches
const int batchSize = 100;
for (int i = 0; i < records.Count; i += batchSize)
{
    var batch = records.Skip(i).Take(batchSize);
    await ProcessBatchAsync(batch);
}
```

#### Async/Await Usage
```csharp
// All I/O operations are async
public async Task<ValidationResult> ValidateAsync(...)
{
    var censusData = await _excelService.ExtractAsync(...);
    var documentData = await _documentService.ExtractAsync(...);
    var result = await ValidateBusinessRulesAsync(censusData, documentData);
    return result;
}
```

### Load Testing Recommendations

```
Test Scenario 1: High Volume Concurrent Requests
- 100 concurrent census validation requests
- Expected: Queue processes at max throughput

Test Scenario 2: Large File Processing
- 50MB Excel file with 10,000 records
- Expected: Completes within SLA

Test Scenario 3: Document Extraction Performance
- 100-page PDF with complex tables
- Expected: Azure Doc Intel completes within 60s

Test Scenario 4: Database Load
- 1000 concurrent queries
- Expected: Query response <200ms
```

---

## 11. Security Considerations

### Data Security

#### Encryption in Transit
```
✓ HTTPS/TLS 1.3 for all API communication
✓ API key rotation every 90 days
✓ Webhook secret validation for SDP events
✓ Encrypted RabbitMQ connections
```

#### Encryption at Rest
```
✓ MSSQL Transparent Data Encryption (TDE)
✓ Azure Key Vault for secrets management
✓ SharePoint encryption for certificates
✓ File-level encryption for processed documents
```

#### Data Retention & Deletion
```
Retention Policy:
- Census Records: 7 years (regulatory requirement)
- Processed Files: 2 years
- Logs: 90 days
- Cache: As per TTL

Deletion Process:
- Mark as deleted (soft delete)
- Permanent deletion after retention period
- Audit trail for all deletions
```

### Access Control

#### Role-Based Access Control (RBAC)
```
Role: Endorsement Team Lead
- View all tickets
- Approve validations
- Generate reports

Role: Endorsement Team Member
- View assigned tickets
- Manual override findings
- Add notes

Role: Endorsement Manager
- View analytics
- Configure validation rules
- System administration
```

#### API Security

```csharp
[Authorize(Roles = "EndorsementTeam")]
[HttpPost("api/v1/census-validation/validate")]
public async Task<IActionResult> ValidateCensus(...)
{
    // Protected endpoint
}
```

### Audit & Compliance

#### Audit Logging
```
Logged Events:
- Census validation start/completion
- Findings discovered
- Manual overrides
- Certificate generation
- File downloads
- Configuration changes

Audit Details:
- User ID / Service Account
- Timestamp
- Action performed
- Before/After values
- IP Address
```

#### Regulatory Compliance

```
✓ GDPR: Personal data handling & right to be forgotten
✓ UAE Insurance Regulations: Data accuracy requirements
✓ SOP Compliance: Process adherence tracking
✓ PCI DSS: If handling payment-related data
```

---

## 12. Troubleshooting Guide

### Common Issues & Solutions

#### Issue 1: "Task was cancelled" Error

**Symptoms:**
```
Error: A task was canceled
Context: Multiple large file uploads simultaneously
```

**Root Cause:**
- Default API timeout (300 seconds) exceeded
- Thread starvation due to synchronous processing

**Solution:**
```
✓ RabbitMQ queue system implemented
✓ Async processing pipeline
✓ Increased timeout to 600 seconds
✓ Connection pooling optimization
✓ Batch processing of large files

Verification:
- Monitor queue depth
- Check thread pool statistics
- Review performance logs
```

#### Issue 2: Azure Document Intelligence Timeout

**Symptoms:**
```
Error: Request to service failed with status code 408 (Request Timeout)
```

**Solution:**
```csharp
// Increase timeout for large PDFs
var client = new DocumentAnalysisClient(endpoint, credential)
{
    Timeout = TimeSpan.FromSeconds(120)
};

// Or implement polling pattern
var operation = await client.AnalyzeDocumentAsync(
    WaitUntil.Started,  // Return immediately
    "prebuilt-document",
    stream
);

while (!operation.HasCompleted)
{
    await Task.Delay(1000);
    await operation.UpdateStatusAsync();
}
```

#### Issue 3: Data Type Mismatch Between UAT & Production

**Symptoms:**
```
Data validation passes in UAT but fails in Production
Values change after database save/retrieve
```

**Root Cause:**
- UAT and Production databases have different schemas
- Collation differences
- Data type precision differences

**Solution:**
```sql
-- Verify collation consistency
SELECT name, collation_name FROM sys.databases;

-- Ensure consistent data types
-- Use: NVARCHAR instead of VARCHAR
-- Use: DATETIME2 instead of DATETIME
-- Use: DECIMAL(18,2) for precise numbers

-- Test data migration
-- Deploy schema changes to both environments
```

#### Issue 4: SharePoint Certificate Upload Fails

**Symptoms:**
```
Error: 401 Unauthorized when uploading to SharePoint
```

**Solution:**
```
Checklist:
☐ Verify Graph API permissions in Azure AD
☐ Check app registration client credentials
☐ Verify SharePoint site URL is correct
☐ Ensure service account has site contributor role
☐ Check Graph API token expiration
☐ Verify TLS certificate chain

Testing:
1. Test Graph API connection directly
2. Verify token generation
3. Test file upload with minimal payload
4. Check SharePoint audit logs for permission errors
```

#### Issue 5: SDP Webhook Not Triggering

**Symptoms:**
```
API endpoints not called when tickets created/updated in SDP
```

**Solution:**
```
Checklist:
☐ Verify webhook URL is publicly accessible
☐ Check webhook secret matches SDP configuration
☐ Verify SDP API key has permissions
☐ Test webhook with Postman/curl
☐ Check firewall rules allow inbound traffic
☐ Review SDP webhook delivery logs

Testing Command:
curl -X POST https://yourapi.com/api/v1/webhooks/sdp \
  -H "Authorization: Bearer {SECRET}" \
  -H "Content-Type: application/json" \
  -d '{"event": "ticket.created", "ticket_id": "123"}'
```

### Debug Mode Activation

#### Enable Detailed Logging

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
      "Microsoft": "Debug"
    }
  },
  "DetailedErrorMessages": true,
  "IncludeStackTraceInResponse": true
}
```

#### Performance Profiling

```csharp
using var activity = new Activity("ValidationProcess").Start();

var stopwatch = Stopwatch.StartNew();
// ... validation logic
stopwatch.Stop();

_logger.Information(
    "Validation completed in {ElapsedMs}ms",
    stopwatch.ElapsedMilliseconds
);
```

### Log Analysis Tools

```bash
# Search for errors in logs
grep -i "error" C:\QICLogs\Logs\*.txt

# Find specific ticket
grep "TKT-2024-001" C:\QICLogs\Logs\*.txt

# Count validation findings
grep -c "FindingType" C:\QICLogs\Logs\*.txt

# Monitor live logs
tail -f C:\QICLogs\Logs\log-*.txt
```

### Health Check Endpoints

```
GET /api/v1/health

Response:
{
  "status": "Healthy",
  "database": "Connected",
  "azureDocIntel": "Connected",
  "sharePoint": "Connected",
  "rabbitMq": "Connected",
  "timestamp": "2024-07-09T10:30:00Z"
}
```

---

## Appendix A: Email Templates

### Broker Acknowledgement (Automatically Generated)

```
Subject: Acknowledgement: {Request Type} - {Category} - {Policy No}

Dear {Broker Name},

Thank you for submitting your {Addition/Deletion} request.

Details:
- Ticket Number: {Ticket No}
- Policy Number: {Policy No}
- Sponsor: {Sponsor}
- Category: {Category}
- Effective Date: {Effective Date}
- Total Members: {Count}

Status: Received and under processing

Our team will validate the provided documents and data. You will receive 
further communication once processing is completed.

Regards,
QIC Endorsement Team
dxbmedicalendorsement@qicuae.com
```

### Validation Findings Notification

```
Subject: Clarification Required: {Request Type} - {Policy No} - {Ticket No}

Dear {Broker Name},

While processing your request {Ticket No}, our validation system identified 
the following discrepancies:

Member: {Member Name}
Issue: {Finding Description}
Required Action: {Suggested Action}

Please provide clarification or updated documents within 5 business days.

Regards,
QIC Endorsement Team
```

### TPA Mail

```
Subject: {Request Type} - {Category} - {Policy No}

Dear TPA {TPA Name},

Please find attached the census file for processing.

Attachment: {Census File Name}
Total Members: {Count}
Effective Date: {Date}

For risk-assumed policies, supporting documents are also attached.

Regards,
{Team Member Name}
QIC Endorsement Team
```

---

## Appendix B: Validation Rules Matrix

| Category | Age Range | Mandatory Docs | Business Rules |
|----------|-----------|-----------------|-----------------|
| Employee | 18-65 | Passport, Labour Card | Active visa status required |
| Dependent | 0-75 | Birth Cert/Passport | Relationship proof required |
| Spouse | 18-75 | Passport, Marriage Cert | Valid marriage certificate |
| Parent | 50+ | Passport, ID | Dependency proof required |

---

## Appendix C: RabbitMQ Setup Guide

### Installation on Windows

```powershell
# Install Erlang (prerequisite)
# Download from: https://www.erlang.org/downloads

# Install RabbitMQ
choco install rabbitmq

# Enable Management Plugin
rabbitmq-plugins enable rabbitmq_management

# Access Management UI
# http://localhost:15672
# Default credentials: guest/guest

# Configure as Windows Service
# Already configured during installation
```

### Queue Configuration

```powershell
# Create Queue
rabbitmqctl add_vhost endorsement_vhost
rabbitmqctl add_user endorsement_user endorsement_password
rabbitmqctl set_permissions -p endorsement_vhost endorsement_user ".*" ".*" ".*"

# Declare Queue in Code
var factory = new ConnectionFactory()
{
    HostName = "localhost",
    UserName = "endorsement_user",
    Password = "endorsement_password",
    VirtualHost = "endorsement_vhost"
};

using var connection = factory.CreateConnection();
using var channel = connection.CreateModel();

channel.QueueDeclare(
    queue: "endorsement-requests",
    durable: true,
    exclusive: false,
    autoDelete: false
);

channel.BasicQos(0, 5, false); // Prefetch 5 messages
```

---

## Appendix D: Database Backup & Recovery

### Backup Strategy

```sql
-- Full backup
BACKUP DATABASE EndorsementDB 
TO DISK = 'C:\Backups\EndorsementDB_Full.bak' 
WITH COMPRESSION;

-- Transaction log backup (every 15 mins)
BACKUP LOG EndorsementDB 
TO DISK = 'C:\Backups\EndorsementDB_TLog.trn'
WITH COMPRESSION;

-- Differential backup (daily)
BACKUP DATABASE EndorsementDB 
TO DISK = 'C:\Backups\EndorsementDB_Diff.bak'
WITH DIFFERENTIAL, COMPRESSION;
```

### Recovery Procedure

```sql
-- Restore latest full backup
RESTORE DATABASE EndorsementDB 
FROM DISK = 'C:\Backups\EndorsementDB_Full.bak' 
WITH NORECOVERY;

-- Restore differential backup
RESTORE DATABASE EndorsementDB 
FROM DISK = 'C:\Backups\EndorsementDB_Diff.bak' 
WITH NORECOVERY;

-- Restore transaction log to point in time
RESTORE LOG EndorsementDB 
FROM DISK = 'C:\Backups\EndorsementDB_TLog.trn' 
WITH RECOVERY, STOPAT = '2024-07-09 10:30:00';
```

---

## Document Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2024-07-09 | System Documentation | Initial creation |

---

**Last Updated:** July 9, 2024  
**Document Status:** FINAL  
**Classification:** INTERNAL
