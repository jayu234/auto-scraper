# Auto-Scraper API Documentation

## Table of Contents

1. [Overview](#overview)
2. [Types and Interfaces](#types-and-interfaces)
3. [Workflow System](#workflow-system)
4. [Task System](#task-system)
5. [Server Actions](#server-actions)
6. [API Routes](#api-routes)
7. [UI Components](#ui-components)
8. [Utility Functions](#utility-functions)
9. [Database Schema](#database-schema)

## Overview

Auto-Scraper is a Next.js application that provides automated web scraping capabilities through a visual workflow editor. The system allows users to create, manage, and execute workflows that automate browser-based tasks.

### Key Features
- Visual workflow editor with drag-and-drop interface
- Browser automation tasks (navigation, form filling, data extraction)
- AI-powered text extraction
- Webhook delivery
- Cron-based scheduling
- Real-time execution monitoring

## Types and Interfaces

### Core Types

#### WorkflowStatus
```typescript
enum WorkflowStatus {
  "DRAFT" = "DRAFT",
  "PUBLISHED" = "PUBLISHED",
}
```

#### WorkflowExecutionStatus
```typescript
enum WorkflowExecutionStatus {
  PENDING = "PENDING",
  RUNNING = "RUNNING",
  COMPLETED = "COMPLETED",
  FAILED = "FAILED",
}
```

#### WorkflowTrigger
```typescript
enum WorkflowTrigger {
  MANUAL = "MANUAL",
  CRON = "CRON",
}
```

#### TaskType
```typescript
enum TaskType {
  LAUNCH_BROWSER = 'LAUNCH_BROWSER',
  PAGE_TO_HTML = 'PAGE_TO_HTML',
  EXTRACT_TEXT_FROM_ELEMENT = 'EXTRACT_TEXT_FROM_ELEMENT',
  FILL_INPUT = 'FILL_INPUT',
  CLICK_ELEMENT = 'CLICK_ELEMENT',
  WAIT_FOR_ELEMENT = 'WAIT_FOR_ELEMENT',
  DELIVER_VIA_WEBHOOK = 'DELIVER_VIA_WEBHOOK',
  EXTRACT_TEXT_WITH_AI = 'EXTRACT_TEXT_WITH_AI',
  READ_PROPERTY_FROM_JSON = 'READ_PROPERTY_FROM_JSON',
  ADD_PROPERTY_TO_JSON = 'ADD_PROPERTY_TO_JSON',
  NAVIGATE_URL = 'NAVIGATE_URL',
  SCROLL_TO_ELEMENT = 'SCROLL_TO_ELEMENT',
}
```

#### TaskParamTypes
```typescript
enum TaskParamTypes {
  STRING = 'STRING',
  BROWSER_INSTANCE = 'BROWSER_INSTANCE',
  SELECT = 'SELECT',
  CREDENTIAL = 'CREDENTIAL',
}
```

### Interface Definitions

#### WorkflowTaskType
```typescript
type WorkflowTaskType = {
  type: TaskType;
  label: string;
  icon: React.FC<LucideProps>;
  isEntryPoint?: boolean;
  credits: number;
  inputs: TaskParam[];
  outputs: TaskParam[];
}
```

#### TaskParam
```typescript
interface TaskParam {
  name: string;
  type: TaskParamTypes;
  helperText?: string;
  required?: boolean;
  hideHandle?: boolean;
  [key: string]: any;
}
```

#### AppNode
```typescript
interface AppNode extends Node {
  data: AppNodeData;
}

interface AppNodeData {
  type: TaskType;
  inputs: Record<string, string>;
  [key: string]: any;
}
```

#### WorkflowExecutionPlan
```typescript
type WorkflowExecutionPlanPhase = {
  phase: number;
  nodes: AppNode[];
};

type WorkflowExecutionPlan = WorkflowExecutionPlanPhase[];
```

## Workflow System

### Core Workflow Functions

#### CreateFlowNode
```typescript
function CreateFlowNode(type: TaskType): AppNode
```
Creates a new flow node with the specified task type.

**Parameters:**
- `type`: The task type for the node

**Returns:** An AppNode with default configuration

**Example:**
```typescript
import { CreateFlowNode } from '@/lib/workflow/createFlowNode';
import { TaskType } from '@/types/task';

const browserNode = CreateFlowNode(TaskType.LAUNCH_BROWSER);
```

#### FlowToExecutionPlan
```typescript
function FlowToExecutionPlan(nodes: AppNode[], edges: Edge[]): {
  executionPlan?: WorkflowExecutionPlan;
  errors?: string[];
}
```
Converts a flow definition (nodes and edges) into an execution plan.

**Parameters:**
- `nodes`: Array of workflow nodes
- `edges`: Array of connections between nodes

**Returns:** Object containing execution plan or errors

**Example:**
```typescript
import { FlowToExecutionPlan } from '@/lib/workflow/executionPlan';

const result = FlowToExecutionPlan(flow.nodes, flow.edges);
if (result.errors) {
  console.error('Flow validation errors:', result.errors);
} else {
  const executionPlan = result.executionPlan;
}
```

#### ExecuteWorkflow
```typescript
function ExecuteWorkflow(executionId: string, nextRunAt?: Date): Promise<void>
```
Executes a workflow with the given execution ID.

**Parameters:**
- `executionId`: The ID of the workflow execution
- `nextRunAt`: Optional next run time for scheduled executions

**Example:**
```typescript
import { ExecuteWorkflow } from '@/lib/workflow/executeWorkflow';

await ExecuteWorkflow('execution-123');
```

## Task System

### Task Registry

The task registry contains all available workflow tasks with their configurations:

```typescript
const TaskRegistry: Registry = {
  LAUNCH_BROWSER: LaunchBrowserTask,
  PAGE_TO_HTML: PageToHtmlTask,
  EXTRACT_TEXT_FROM_ELEMENT: ExtractTextFromElementTask,
  FILL_INPUT: FillInputTask,
  CLICK_ELEMENT: ClickElementTask,
  WAIT_FOR_ELEMENT: WaitForElementTask,
  DELIVER_VIA_WEBHOOK: DeliverViaWebhookTask,
  EXTRACT_TEXT_WITH_AI: ExtractTextWithAITask,
  READ_PROPERTY_FROM_JSON: ReadPropertyFromJsonTask,
  ADD_PROPERTY_TO_JSON: AddPropertyToJsonTask,
  NAVIGATE_URL: NavigateUrlTask,
  SCROLL_TO_ELEMENT: ScrollToElementTask,
}
```

### Available Tasks

#### 1. Launch Browser
- **Type:** `LAUNCH_BROWSER`
- **Purpose:** Initializes a browser instance
- **Credits:** 1
- **Inputs:** None
- **Outputs:** Browser instance

#### 2. Navigate URL
- **Type:** `NAVIGATE_URL`
- **Purpose:** Navigates to a specific URL
- **Credits:** 1
- **Inputs:** 
  - `url` (string, required): Target URL
  - `browserInstance` (browser instance, required)

#### 3. Page to HTML
- **Type:** `PAGE_TO_HTML`
- **Purpose:** Converts current page to HTML
- **Credits:** 1
- **Inputs:** Browser instance
- **Outputs:** HTML content

#### 4. Extract Text from Element
- **Type:** `EXTRACT_TEXT_FROM_ELEMENT`
- **Purpose:** Extracts text from a specific DOM element
- **Credits:** 1
- **Inputs:**
  - `selector` (string, required): CSS selector
  - `browserInstance` (browser instance, required)
- **Outputs:** Extracted text

#### 5. Fill Input
- **Type:** `FILL_INPUT`
- **Purpose:** Fills form inputs
- **Credits:** 1
- **Inputs:**
  - `selector` (string, required): CSS selector
  - `value` (string, required): Value to fill
  - `browserInstance` (browser instance, required)

#### 6. Click Element
- **Type:** `CLICK_ELEMENT`
- **Purpose:** Clicks on a DOM element
- **Credits:** 1
- **Inputs:**
  - `selector` (string, required): CSS selector
  - `browserInstance` (browser instance, required)

#### 7. Wait for Element
- **Type:** `WAIT_FOR_ELEMENT`
- **Purpose:** Waits for an element to appear
- **Credits:** 1
- **Inputs:**
  - `selector` (string, required): CSS selector
  - `timeout` (string, optional): Timeout in milliseconds
  - `browserInstance` (browser instance, required)

#### 8. Scroll to Element
- **Type:** `SCROLL_TO_ELEMENT`
- **Purpose:** Scrolls to a specific element
- **Credits:** 1
- **Inputs:**
  - `selector` (string, required): CSS selector
  - `browserInstance` (browser instance, required)

#### 9. Extract Text with AI
- **Type:** `EXTRACT_TEXT_WITH_AI`
- **Purpose:** Uses AI to extract specific information from text
- **Credits:** 5
- **Inputs:**
  - `text` (string, required): Text to analyze
  - `prompt` (string, required): AI prompt for extraction
- **Outputs:** AI-extracted information

#### 10. Read Property from JSON
- **Type:** `READ_PROPERTY_FROM_JSON`
- **Purpose:** Extracts a property from JSON data
- **Credits:** 1
- **Inputs:**
  - `json` (string, required): JSON string
  - `property` (string, required): Property path (e.g., "data.items[0].name")
- **Outputs:** Property value

#### 11. Add Property to JSON
- **Type:** `ADD_PROPERTY_TO_JSON`
- **Purpose:** Adds a property to JSON data
- **Credits:** 1
- **Inputs:**
  - `json` (string, required): JSON string
  - `property` (string, required): Property path
  - `value` (string, required): Value to add
- **Outputs:** Updated JSON

#### 12. Deliver via Webhook
- **Type:** `DELIVER_VIA_WEBHOOK`
- **Purpose:** Sends data to a webhook endpoint
- **Credits:** 2
- **Inputs:**
  - `url` (string, required): Webhook URL
  - `data` (string, required): Data to send
  - `method` (select, optional): HTTP method (GET, POST, PUT, DELETE)

## Server Actions

### Workflow Management Actions

#### CreateWorkflow
```typescript
function CreateWorkflow(form: createWorkflowSchemaType): Promise<void>
```
Creates a new workflow and redirects to the editor.

**Parameters:**
- `form`: Workflow creation form data

**Schema:**
```typescript
const createWorkflowSchema = z.object({
  name: z.string().min(1),
  description: z.string().optional(),
});
```

**Example:**
```typescript
import { CreateWorkflow } from '@/actions/workflows/createWorkflow';

await CreateWorkflow({
  name: "My Scraping Workflow",
  description: "Extracts product data from e-commerce site"
});
```

#### UpdateWorkflow
```typescript
function UpdateWorkflow(form: {
  workflowId: string;
  name: string;
  description?: string;
}): Promise<void>
```
Updates an existing workflow.

**Example:**
```typescript
import { UpdateWorkflow } from '@/actions/workflows/updateWorkflow';

await UpdateWorkflow({
  workflowId: "workflow-123",
  name: "Updated Workflow Name",
  description: "Updated description"
});
```

#### DeleteWorkflow
```typescript
function DeleteWorkflow(workflowId: string): Promise<void>
```
Deletes a workflow.

**Example:**
```typescript
import { DeleteWorkflow } from '@/actions/workflows/deleteWorkflow';

await DeleteWorkflow("workflow-123");
```

#### DuplicateWorkflow
```typescript
function DuplicateWorkflow(workflowId: string): Promise<void>
```
Creates a copy of an existing workflow.

**Example:**
```typescript
import { DuplicateWorkflow } from '@/actions/workflows/duplicateWorkflow';

await DuplicateWorkflow("workflow-123");
```

#### PublishWorkflow
```typescript
function PublishWorkflow(form: {
  workflowId: string;
  flowDefinition: string;
}): Promise<void>
```
Publishes a workflow, making it available for execution.

**Example:**
```typescript
import { PublishWorkflow } from '@/actions/workflows/publishWorkflow';

await PublishWorkflow({
  workflowId: "workflow-123",
  flowDefinition: JSON.stringify(flow)
});
```

#### UnpublishWorkflow
```typescript
function UnpublishWorkflow(workflowId: string): Promise<void>
```
Unpublishes a workflow, making it unavailable for execution.

**Example:**
```typescript
import { UnpublishWorkflow } from '@/actions/workflows/unpublishWorkflow';

await UnpublishWorkflow("workflow-123");
```

#### RunWorkflow
```typescript
function RunWorkflow(form: {
  workflowId: string;
  flowDefinition?: string;
}): Promise<void>
```
Executes a workflow manually.

**Example:**
```typescript
import { RunWorkflow } from '@/actions/workflows/runWorkflow';

await RunWorkflow({
  workflowId: "workflow-123",
  flowDefinition: JSON.stringify(flow) // Optional for published workflows
});
```

#### UpdateWorkflowCron
```typescript
function UpdateWorkflowCron(form: {
  workflowId: string;
  cron: string;
}): Promise<void>
```
Updates the cron schedule for a workflow.

**Example:**
```typescript
import { UpdateWorkflowCron } from '@/actions/workflows/updateWorkflowCron';

await UpdateWorkflowCron({
  workflowId: "workflow-123",
  cron: "0 9 * * *" // Daily at 9 AM
});
```

#### RemoveWorkflowSchedule
```typescript
function RemoveWorkflowSchedule(workflowId: string): Promise<void>
```
Removes the cron schedule from a workflow.

**Example:**
```typescript
import { RemoveWorkflowSchedule } from '@/actions/workflows/removeWorkflowSchedule';

await RemoveWorkflowSchedule("workflow-123");
```

### Data Retrieval Actions

#### GetUserWorkflows
```typescript
function GetUserWorkflows(): Promise<Workflow[]>
```
Retrieves all workflows for the current user.

**Example:**
```typescript
import { GetUserWorkflows } from '@/actions/workflows/getUserWorkflows';

const workflows = await GetUserWorkflows();
```

#### GetWorkflowExecutions
```typescript
function GetWorkflowExecutions(workflowId: string): Promise<WorkflowExecution[]>
```
Retrieves execution history for a workflow.

**Example:**
```typescript
import { GetWorkflowExecutions } from '@/actions/workflows/getWorkflowExecutions';

const executions = await GetWorkflowExecutions("workflow-123");
```

#### GetWorkflowExecutionWithPhases
```typescript
function GetWorkflowExecutionWithPhases(executionId: string): Promise<WorkflowExecution & { phases: ExecutionPhase[] }>
```
Retrieves a workflow execution with its phases.

**Example:**
```typescript
import { GetWorkflowExecutionWithPhases } from '@/actions/workflows/getWorkflowExecutionWithPhases';

const execution = await GetWorkflowExecutionWithPhases("execution-123");
```

#### GetPhaseDetails
```typescript
function GetPhaseDetails(phaseId: string): Promise<ExecutionPhase & { logs: ExecutionLog[] }>
```
Retrieves detailed information about an execution phase.

**Example:**
```typescript
import { GetPhaseDetails } from '@/actions/workflows/getPhaseDetails';

const phaseDetails = await GetPhaseDetails("phase-123");
```

## API Routes

### Workflow Execution API

#### POST /api/workflows/execute
Executes a workflow via API call.

**Headers:**
- `Authorization: Bearer <API_SECRET>`

**Query Parameters:**
- `workflowId` (string, required): ID of the workflow to execute

**Response:**
```json
{
  "success": true,
  "message": "Workflow executed successfully!"
}
```

**Example:**
```bash
curl -X POST "https://your-domain.com/api/workflows/execute?workflowId=workflow-123" \
  -H "Authorization: Bearer your-api-secret"
```

### Webhook APIs

#### POST /api/webhooks/stripe
Handles Stripe webhook events for billing.

**Headers:**
- `stripe-signature`: Stripe webhook signature

**Body:** Stripe webhook event data

## UI Components

### Core UI Components

#### Button
```typescript
interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'default' | 'destructive' | 'outline' | 'secondary' | 'ghost' | 'link' | 'sidebarItem' | 'sidebarActiveItem';
  size?: 'default' | 'sm' | 'lg' | 'icon';
  asChild?: boolean;
}
```

**Variants:**
- `default`: Primary button with background
- `destructive`: Red button for destructive actions
- `outline`: Button with border
- `secondary`: Secondary button
- `ghost`: Transparent button
- `link`: Link-style button
- `sidebarItem`: Sidebar navigation item
- `sidebarActiveItem`: Active sidebar item

**Sizes:**
- `default`: Standard size
- `sm`: Small size
- `lg`: Large size
- `icon`: Square icon button

**Example:**
```tsx
import { Button } from '@/components/ui/button';

<Button variant="default" size="lg" onClick={handleClick}>
  Click Me
</Button>

<Button variant="destructive" size="sm">
  Delete
</Button>
```

#### Form Components
```typescript
// Form Provider
const Form = FormProvider;

// Form Field
const FormField = <TFieldValues, TName>(props: ControllerProps<TFieldValues, TName>);

// Form Item
const FormItem = React.forwardRef<HTMLDivElement, React.HTMLAttributes<HTMLDivElement>>;

// Form Label
const FormLabel = React.forwardRef<LabelPrimitive.Root, React.ComponentPropsWithoutRef<LabelPrimitive.Root>>;

// Form Control
const FormControl = React.forwardRef<Slot, React.ComponentPropsWithoutRef<Slot>>;

// Form Description
const FormDescription = React.forwardRef<HTMLParagraphElement, React.HTMLAttributes<HTMLParagraphElement>>;

// Form Message
const FormMessage = React.forwardRef<HTMLParagraphElement, React.HTMLAttributes<HTMLParagraphElement>>;
```

**Example:**
```tsx
import { useForm } from 'react-hook-form';
import { Form, FormField, FormItem, FormLabel, FormControl, FormMessage } from '@/components/ui/form';
import { Input } from '@/components/ui/input';

const form = useForm({
  defaultValues: {
    name: '',
  },
});

<Form {...form}>
  <form onSubmit={form.handleSubmit(onSubmit)}>
    <FormField
      control={form.control}
      name="name"
      render={({ field }) => (
        <FormItem>
          <FormLabel>Name</FormLabel>
          <FormControl>
            <Input placeholder="Enter name" {...field} />
          </FormControl>
          <FormMessage />
        </FormItem>
      )}
    />
  </form>
</Form>
```

#### Dialog
```typescript
interface DialogProps {
  open?: boolean;
  onOpenChange?: (open: boolean) => void;
}
```

**Components:**
- `Dialog`: Main dialog container
- `DialogTrigger`: Element that triggers the dialog
- `DialogContent`: Dialog content container
- `DialogHeader`: Dialog header section
- `DialogTitle`: Dialog title
- `DialogDescription`: Dialog description
- `DialogFooter`: Dialog footer section

**Example:**
```tsx
import { Dialog, DialogContent, DialogHeader, DialogTitle, DialogTrigger } from '@/components/ui/dialog';

<Dialog>
  <DialogTrigger asChild>
    <Button>Open Dialog</Button>
  </DialogTrigger>
  <DialogContent>
    <DialogHeader>
      <DialogTitle>Dialog Title</DialogTitle>
    </DialogHeader>
    <p>Dialog content goes here</p>
  </DialogContent>
</Dialog>
```

#### Select
```typescript
interface SelectProps {
  value?: string;
  onValueChange?: (value: string) => void;
  disabled?: boolean;
}
```

**Components:**
- `Select`: Main select container
- `SelectTrigger`: Select trigger button
- `SelectValue`: Displayed value
- `SelectContent`: Dropdown content
- `SelectItem`: Individual option
- `SelectGroup`: Group of options
- `SelectLabel`: Group label
- `SelectSeparator`: Visual separator

**Example:**
```tsx
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from '@/components/ui/select';

<Select onValueChange={setValue}>
  <SelectTrigger>
    <SelectValue placeholder="Select an option" />
  </SelectTrigger>
  <SelectContent>
    <SelectItem value="option1">Option 1</SelectItem>
    <SelectItem value="option2">Option 2</SelectItem>
  </SelectContent>
</Select>
```

#### Table
```typescript
interface TableProps extends React.HTMLAttributes<HTMLTableElement> {}
```

**Components:**
- `Table`: Main table container
- `TableHeader`: Table header section
- `TableBody`: Table body section
- `TableFooter`: Table footer section
- `TableRow`: Table row
- `TableHead`: Table header cell
- `TableCell`: Table data cell
- `TableCaption`: Table caption

**Example:**
```tsx
import { Table, TableBody, TableCell, TableHead, TableHeader, TableRow } from '@/components/ui/table';

<Table>
  <TableHeader>
    <TableRow>
      <TableHead>Name</TableHead>
      <TableHead>Email</TableHead>
    </TableRow>
  </TableHeader>
  <TableBody>
    <TableRow>
      <TableCell>John Doe</TableCell>
      <TableCell>john@example.com</TableCell>
    </TableRow>
  </TableBody>
</Table>
```

### Custom Components

#### Sidebar
```typescript
interface SidebarProps {
  children: React.ReactNode;
}
```

**Example:**
```tsx
import { Sidebar } from '@/components/Sidebar';

<Sidebar>
  <SidebarItem href="/dashboard" icon={Home}>
    Dashboard
  </SidebarItem>
  <SidebarItem href="/workflows" icon={Workflow}>
    Workflows
  </SidebarItem>
</Sidebar>
```

#### ModeToggle
```typescript
interface ModeToggleProps {}
```

**Example:**
```tsx
import { ModeToggle } from '@/components/ModeToggle';

<ModeToggle />
```

#### UserAvailableCreditsBadge
```typescript
interface UserAvailableCreditsBadgeProps {
  credits: number;
}
```

**Example:**
```tsx
import { UserAvailableCreditsBadge } from '@/components/UserAvailableCreditsBadge';

<UserAvailableCreditsBadge credits={100} />
```

## Utility Functions

### Database Utilities

#### Prisma Client
```typescript
import prisma from '@/lib/prisma';
```
Singleton Prisma client instance for database operations.

**Example:**
```typescript
// Get all workflows for a user
const workflows = await prisma.workflow.findMany({
  where: { userId },
  include: { executions: true }
});

// Create a new workflow
const workflow = await prisma.workflow.create({
  data: {
    userId,
    name: "My Workflow",
    status: WorkflowStatus.DRAFT
  }
});
```

### Encryption Utilities

#### Encryption Functions
```typescript
// Encrypt data
function encrypt(data: string): string;

// Decrypt data
function decrypt(encryptedData: string): string;
```

**Example:**
```typescript
import { encrypt, decrypt } from '@/lib/encryption';

const encrypted = encrypt("sensitive data");
const decrypted = decrypt(encrypted);
```

### Logging Utilities

#### Log Functions
```typescript
// Log information
function logInfo(message: string, data?: any): void;

// Log error
function logError(message: string, error?: any): void;

// Log warning
function logWarning(message: string, data?: any): void;
```

**Example:**
```typescript
import { logInfo, logError } from '@/lib/log';

logInfo("Workflow started", { workflowId: "123" });
logError("Workflow failed", new Error("Something went wrong"));
```

### Wait Utility

#### Wait Function
```typescript
function wait(ms: number): Promise<void>
```
Utility function to pause execution for a specified number of milliseconds.

**Example:**
```typescript
import { wait } from '@/lib/wait';

await wait(1000); // Wait for 1 second
```

## Database Schema

### Core Tables

#### Workflow
```sql
model Workflow {
  id            String   @id @default(cuid())
  name          String
  description   String?
  status        WorkflowStatus
  defination    String?  // JSON string of flow definition
  executionPlan String?  // JSON string of execution plan
  cron          String?  // Cron expression for scheduling
  userId        String
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt
  
  executions    WorkflowExecution[]
  user          User     @relation(fields: [userId], references: [id], onDelete: Cascade)
}
```

#### WorkflowExecution
```sql
model WorkflowExecution {
  id         String                @id @default(cuid())
  workflowId String
  userId     String
  status     WorkflowExecutionStatus
  startedAt  DateTime
  completedAt DateTime?
  trigger    WorkflowTrigger
  defination String? // JSON string of flow definition
  
  workflow   Workflow              @relation(fields: [workflowId], references: [id], onDelete: Cascade)
  user       User                  @relation(fields: [userId], references: [id], onDelete: Cascade)
  phases     ExecutionPhase[]
}
```

#### ExecutionPhase
```sql
model ExecutionPhase {
  id       String              @id @default(cuid())
  executionId String
  userId   String
  status   ExecutionPhaseStatus
  number   Int
  node     String // JSON string of node data
  name     String
  startedAt DateTime?
  completedAt DateTime?
  
  execution WorkflowExecution @relation(fields: [executionId], references: [id], onDelete: Cascade)
  user      User              @relation(fields: [userId], references: [id], onDelete: Cascade)
  logs      ExecutionLog[]
}
```

#### ExecutionLog
```sql
model ExecutionLog {
  id        String   @id @default(cuid())
  phaseId   String
  level     String   // INFO, ERROR, WARNING
  message   String
  data      String?  // JSON string of additional data
  createdAt DateTime @default(now())
  
  phase     ExecutionPhase @relation(fields: [phaseId], references: [id], onDelete: Cascade)
}
```

### Enums

```sql
enum WorkflowStatus {
  DRAFT
  PUBLISHED
}

enum WorkflowExecutionStatus {
  PENDING
  RUNNING
  COMPLETED
  FAILED
}

enum ExecutionPhaseStatus {
  CREATED
  PENDING
  RUNNING
  COMPLETED
  FAILED
}

enum WorkflowTrigger {
  MANUAL
  CRON
}
```

## Usage Examples

### Creating a Simple Scraping Workflow

```typescript
// 1. Create a new workflow
const workflow = await CreateWorkflow({
  name: "Product Scraper",
  description: "Scrapes product information from e-commerce site"
});

// 2. Build the workflow definition
const flowDefinition = {
  nodes: [
    CreateFlowNode(TaskType.LAUNCH_BROWSER),
    CreateFlowNode(TaskType.NAVIGATE_URL),
    CreateFlowNode(TaskType.EXTRACT_TEXT_FROM_ELEMENT),
    CreateFlowNode(TaskType.DELIVER_VIA_WEBHOOK)
  ],
  edges: [
    // Connect nodes in sequence
  ]
};

// 3. Publish the workflow
await PublishWorkflow({
  workflowId: workflow.id,
  flowDefinition: JSON.stringify(flowDefinition)
});

// 4. Run the workflow
await RunWorkflow({
  workflowId: workflow.id
});
```

### Setting up Scheduled Execution

```typescript
// Set up daily execution at 9 AM
await UpdateWorkflowCron({
  workflowId: "workflow-123",
  cron: "0 9 * * *"
});

// Remove schedule
await RemoveWorkflowSchedule("workflow-123");
```

### Monitoring Workflow Execution

```typescript
// Get execution history
const executions = await GetWorkflowExecutions("workflow-123");

// Get detailed execution information
const execution = await GetWorkflowExecutionWithPhases("execution-123");

// Get phase details with logs
const phaseDetails = await GetPhaseDetails("phase-123");
```

## Error Handling

### Common Error Types

1. **Authentication Errors**: User not authenticated
2. **Authorization Errors**: User not authorized to access resource
3. **Validation Errors**: Invalid input data
4. **Workflow Errors**: Issues with workflow definition or execution
5. **Database Errors**: Database connection or query issues

### Error Handling Best Practices

```typescript
try {
  await RunWorkflow({ workflowId: "workflow-123" });
} catch (error) {
  if (error.message === "Unauthenticated") {
    // Handle authentication error
  } else if (error.message === "Workflow not found") {
    // Handle not found error
  } else {
    // Handle generic error
    console.error("Unexpected error:", error);
  }
}
```

## Security Considerations

1. **API Authentication**: All API routes require valid authentication
2. **User Isolation**: Users can only access their own workflows and executions
3. **Input Validation**: All inputs are validated using Zod schemas
4. **SQL Injection Protection**: Using Prisma ORM for safe database queries
5. **XSS Protection**: React components automatically escape user input
6. **Rate Limiting**: Consider implementing rate limiting for API endpoints

## Performance Considerations

1. **Database Indexing**: Ensure proper indexes on frequently queried fields
2. **Pagination**: Use pagination for large result sets
3. **Caching**: Consider caching frequently accessed data
4. **Background Processing**: Long-running workflows are processed in the background
5. **Resource Cleanup**: Browser instances are properly cleaned up after execution

## Troubleshooting

### Common Issues

1. **Workflow Execution Fails**: Check execution logs for detailed error information
2. **Browser Automation Issues**: Ensure target elements exist and selectors are correct
3. **Webhook Delivery Fails**: Verify webhook URL is accessible and accepts the data format
4. **Scheduled Execution Not Working**: Check cron expression syntax and server timezone

### Debugging Tips

1. Use execution logs to trace workflow execution
2. Test individual tasks before combining them
3. Verify all required inputs are provided
4. Check browser console for client-side errors
5. Monitor server logs for backend issues