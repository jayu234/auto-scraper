# Auto-Scraper Quick Reference Guide

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ 
- npm or yarn
- PostgreSQL database

### Installation
```bash
npm install
npm run dev
```

### Environment Variables
```env
# Database
DATABASE_URL="postgresql://..."

# Authentication (Clerk)
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="pk_..."
CLERK_SECRET_KEY="sk_..."

# API
API_SECRET="your-api-secret"

# OpenAI (for AI tasks)
OPENAI_API_KEY="sk-..."

# Stripe (for billing)
STRIPE_SECRET_KEY="sk_..."
STRIPE_WEBHOOK_SECRET="whsec_..."
```

## 📁 Project Structure

```
auto-scraper/
├── app/                    # Next.js app directory
│   ├── api/               # API routes
│   ├── dashboard/         # Dashboard pages
│   ├── workflow/          # Workflow pages
│   └── (auth)/           # Authentication pages
├── components/            # React components
│   ├── ui/               # Core UI components
│   └── ...               # Custom components
├── actions/              # Server actions
├── lib/                  # Utility functions
├── types/                # TypeScript types
├── schema/               # Zod schemas
└── prisma/               # Database schema
```

## 🔧 Core Concepts

### Workflow System
- **Workflow**: A sequence of tasks that automate browser actions
- **Task**: Individual action (navigate, click, extract, etc.)
- **Execution**: A single run of a workflow
- **Phase**: A step in workflow execution

### Task Types
```typescript
enum TaskType {
  LAUNCH_BROWSER = 'LAUNCH_BROWSER',
  NAVIGATE_URL = 'NAVIGATE_URL',
  PAGE_TO_HTML = 'PAGE_TO_HTML',
  EXTRACT_TEXT_FROM_ELEMENT = 'EXTRACT_TEXT_FROM_ELEMENT',
  FILL_INPUT = 'FILL_INPUT',
  CLICK_ELEMENT = 'CLICK_ELEMENT',
  WAIT_FOR_ELEMENT = 'WAIT_FOR_ELEMENT',
  SCROLL_TO_ELEMENT = 'SCROLL_TO_ELEMENT',
  EXTRACT_TEXT_WITH_AI = 'EXTRACT_TEXT_WITH_AI',
  READ_PROPERTY_FROM_JSON = 'READ_PROPERTY_FROM_JSON',
  ADD_PROPERTY_TO_JSON = 'ADD_PROPERTY_TO_JSON',
  DELIVER_VIA_WEBHOOK = 'DELIVER_VIA_WEBHOOK',
}
```

## 🛠️ Common Operations

### Create a Workflow
```typescript
import { CreateWorkflow } from '@/actions/workflows/createWorkflow';

await CreateWorkflow({
  name: "My Workflow",
  description: "Description"
});
```

### Run a Workflow
```typescript
import { RunWorkflow } from '@/actions/workflows/runWorkflow';

await RunWorkflow({
  workflowId: "workflow-123",
  flowDefinition: JSON.stringify(flow) // Optional for published workflows
});
```

### Get User Workflows
```typescript
import { GetUserWorkflows } from '@/actions/workflows/getUserWorkflows';

const workflows = await GetUserWorkflows();
```

### Publish/Unpublish Workflow
```typescript
import { PublishWorkflow, UnpublishWorkflow } from '@/actions/workflows';

await PublishWorkflow({
  workflowId: "workflow-123",
  flowDefinition: JSON.stringify(flow)
});

await UnpublishWorkflow("workflow-123");
```

### Schedule Workflow
```typescript
import { UpdateWorkflowCron } from '@/actions/workflows/updateWorkflowCron';

// Daily at 9 AM
await UpdateWorkflowCron({
  workflowId: "workflow-123",
  cron: "0 9 * * *"
});
```

## 🎨 UI Components

### Button
```tsx
import { Button } from '@/components/ui/button';

<Button variant="default" size="lg" onClick={handleClick}>
  Click Me
</Button>
```

### Form
```tsx
import { Form, FormField, FormItem, FormLabel, FormControl } from '@/components/ui/form';
import { Input } from '@/components/ui/input';

<Form {...form}>
  <form onSubmit={form.handleSubmit(onSubmit)}>
    <FormField
      control={form.control}
      name="field"
      render={({ field }) => (
        <FormItem>
          <FormLabel>Label</FormLabel>
          <FormControl>
            <Input {...field} />
          </FormControl>
        </FormItem>
      )}
    />
  </form>
</Form>
```

### Dialog
```tsx
import { Dialog, DialogContent, DialogHeader, DialogTitle } from '@/components/ui/dialog';

<Dialog>
  <DialogTrigger>Open</DialogTrigger>
  <DialogContent>
    <DialogHeader>
      <DialogTitle>Title</DialogTitle>
    </DialogHeader>
    Content
  </DialogContent>
</Dialog>
```

### Table
```tsx
import { Table, TableBody, TableCell, TableHead, TableHeader, TableRow } from '@/components/ui/table';

<Table>
  <TableHeader>
    <TableRow>
      <TableHead>Name</TableHead>
    </TableRow>
  </TableHeader>
  <TableBody>
    <TableRow>
      <TableCell>Value</TableCell>
    </TableRow>
  </TableBody>
</Table>
```

## 🔌 API Endpoints

### Execute Workflow
```bash
POST /api/workflows/execute?workflowId=workflow-123
Authorization: Bearer API_SECRET
```

### Stripe Webhook
```bash
POST /api/webhooks/stripe
stripe-signature: signature
```

## 🗄️ Database Models

### Workflow
```typescript
interface Workflow {
  id: string;
  name: string;
  description?: string;
  status: WorkflowStatus;
  defination?: string; // JSON
  executionPlan?: string; // JSON
  cron?: string;
  userId: string;
  createdAt: Date;
  updatedAt: Date;
}
```

### WorkflowExecution
```typescript
interface WorkflowExecution {
  id: string;
  workflowId: string;
  userId: string;
  status: WorkflowExecutionStatus;
  startedAt: Date;
  completedAt?: Date;
  trigger: WorkflowTrigger;
  defination?: string; // JSON
}
```

### ExecutionPhase
```typescript
interface ExecutionPhase {
  id: string;
  executionId: string;
  userId: string;
  status: ExecutionPhaseStatus;
  number: number;
  node: string; // JSON
  name: string;
  startedAt?: Date;
  completedAt?: Date;
}
```

## 🎯 Task Configuration

### Task Parameters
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

### Task Registry
```typescript
const TaskRegistry = {
  LAUNCH_BROWSER: LaunchBrowserTask,
  NAVIGATE_URL: NavigateUrlTask,
  PAGE_TO_HTML: PageToHtmlTask,
  // ... other tasks
};
```

## 🔐 Authentication

### Clerk Integration
```typescript
import { auth } from '@clerk/nextjs/server';

const { userId } = await auth();
if (!userId) {
  throw new Error('Unauthenticated');
}
```

### Protected Routes
```typescript
import { auth } from '@clerk/nextjs';

export default function ProtectedPage() {
  const { isSignedIn, user } = useUser();
  
  if (!isSignedIn) {
    return <SignIn />;
  }
  
  return <div>Welcome {user.firstName}</div>;
}
```

## 🎨 Styling

### Tailwind Classes
```tsx
// Layout
<div className="flex items-center justify-between p-4">

// Spacing
<div className="space-y-4 gap-4">

// Colors
<div className="bg-primary text-primary-foreground">

// States
<button className="hover:bg-accent focus:ring-2 disabled:opacity-50">
```

### Theme Variables
```css
:root {
  --background: 0 0% 100%;
  --foreground: 222.2 84% 4.9%;
  --primary: 222.2 47.4% 11.2%;
  --primary-foreground: 210 40% 98%;
  /* ... more variables */
}
```

## 🚨 Error Handling

### Common Errors
```typescript
try {
  await RunWorkflow({ workflowId: "workflow-123" });
} catch (error) {
  switch (error.message) {
    case "Unauthenticated":
      // Handle auth error
      break;
    case "Workflow not found":
      // Handle not found
      break;
    default:
      // Handle generic error
      console.error(error);
  }
}
```

### Validation
```typescript
import { z } from 'zod';

const schema = z.object({
  name: z.string().min(1, 'Name is required'),
  email: z.string().email('Invalid email'),
});

const result = schema.safeParse(data);
if (!result.success) {
  console.error(result.error.errors);
}
```

## 🔧 Development Commands

```bash
# Development
npm run dev

# Build
npm run build

# Start production
npm run start

# Lint
npm run lint

# Database
npm run migrate:dev
npm run migrate:reset
npm run studio
```

## 📊 Monitoring

### Execution Logs
```typescript
import { GetPhaseDetails } from '@/actions/workflows/getPhaseDetails';

const phaseDetails = await GetPhaseDetails("phase-123");
console.log(phaseDetails.logs);
```

### Workflow Status
```typescript
enum WorkflowExecutionStatus {
  PENDING = "PENDING",
  RUNNING = "RUNNING",
  COMPLETED = "COMPLETED",
  FAILED = "FAILED",
}
```

## 🔒 Security

### API Authentication
```typescript
// Verify API secret
function isValidSecret(secret: string) {
  const validSecret = process.env.API_SECRET || '';
  return crypto.timingSafeEqual(
    Buffer.from(secret), 
    Buffer.from(validSecret)
  );
}
```

### User Isolation
```typescript
// Always filter by userId
const workflows = await prisma.workflow.findMany({
  where: { userId },
});
```

## 🚀 Deployment

### Environment Setup
1. Set up PostgreSQL database
2. Configure Clerk authentication
3. Set up Stripe for billing
4. Configure OpenAI API key
5. Set API_SECRET for webhook authentication

### Build Process
```bash
npm run build
npm run start
```

## 📚 Additional Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [Prisma Documentation](https://www.prisma.io/docs)
- [Clerk Documentation](https://clerk.com/docs)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [Radix UI](https://www.radix-ui.com/docs)
- [React Hook Form](https://react-hook-form.com/docs)
- [Zod](https://zod.dev/)

## 🆘 Troubleshooting

### Common Issues

1. **Workflow execution fails**
   - Check execution logs
   - Verify task parameters
   - Ensure browser automation is working

2. **Database connection issues**
   - Verify DATABASE_URL
   - Run migrations: `npm run migrate:dev`

3. **Authentication problems**
   - Check Clerk configuration
   - Verify environment variables

4. **Styling issues**
   - Check Tailwind configuration
   - Verify CSS imports

### Debug Tips

1. Use browser dev tools for client-side debugging
2. Check server logs for backend issues
3. Use Prisma Studio for database inspection
4. Monitor execution logs for workflow debugging