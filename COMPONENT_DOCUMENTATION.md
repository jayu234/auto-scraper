# Auto-Scraper Component Documentation

## Table of Contents

1. [Overview](#overview)
2. [Core UI Components](#core-ui-components)
3. [Custom Components](#custom-components)
4. [Component Patterns](#component-patterns)
5. [Styling and Theming](#styling-and-theming)

## Overview

This document provides comprehensive documentation for all UI components used in the Auto-Scraper application. The components are built using React, TypeScript, and Tailwind CSS, with Radix UI primitives for accessibility and functionality.

## Core UI Components

### Button Component

The Button component is a versatile, accessible button with multiple variants and sizes.

```typescript
interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'default' | 'destructive' | 'outline' | 'secondary' | 'ghost' | 'link' | 'sidebarItem' | 'sidebarActiveItem';
  size?: 'default' | 'sm' | 'lg' | 'icon';
  asChild?: boolean;
}
```

#### Variants

- **default**: Primary button with solid background
- **destructive**: Red button for destructive actions
- **outline**: Button with border and transparent background
- **secondary**: Secondary button with muted background
- **ghost**: Transparent button that shows background on hover
- **link**: Link-style button with underline
- **sidebarItem**: Styled for sidebar navigation items
- **sidebarActiveItem**: Styled for active sidebar items

#### Sizes

- **default**: Standard size (h-9 px-4 py-2)
- **sm**: Small size (h-8 px-3 text-xs)
- **lg**: Large size (h-10 px-8)
- **icon**: Square icon button (h-9 w-9)

#### Examples

```tsx
import { Button } from '@/components/ui/button';

// Primary button
<Button variant="default" size="lg" onClick={handleClick}>
  Click Me
</Button>

// Destructive button
<Button variant="destructive" size="sm">
  Delete
</Button>

// Icon button
<Button variant="ghost" size="icon">
  <Plus className="h-4 w-4" />
</Button>

// Sidebar item
<Button variant="sidebarItem" className="w-full justify-start">
  <Home className="h-4 w-4" />
  Dashboard
</Button>
```

### Form Components

The Form components provide a complete form solution using React Hook Form and Radix UI.

#### Form Provider
```typescript
const Form = FormProvider;
```

#### Form Field
```typescript
const FormField = <TFieldValues, TName>(props: ControllerProps<TFieldValues, TName>);
```

#### Form Item
```typescript
const FormItem = React.forwardRef<HTMLDivElement, React.HTMLAttributes<HTMLDivElement>>;
```

#### Form Label
```typescript
const FormLabel = React.forwardRef<LabelPrimitive.Root, React.ComponentPropsWithoutRef<LabelPrimitive.Root>>;
```

#### Form Control
```typescript
const FormControl = React.forwardRef<Slot, React.ComponentPropsWithoutRef<Slot>>;
```

#### Form Description
```typescript
const FormDescription = React.forwardRef<HTMLParagraphElement, React.HTMLAttributes<HTMLParagraphElement>>;
```

#### Form Message
```typescript
const FormMessage = React.forwardRef<HTMLParagraphElement, React.HTMLAttributes<HTMLParagraphElement>>;
```

#### Complete Form Example

```tsx
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';
import { Form, FormField, FormItem, FormLabel, FormControl, FormDescription, FormMessage } from '@/components/ui/form';
import { Input } from '@/components/ui/input';
import { Button } from '@/components/ui/button';

const formSchema = z.object({
  name: z.string().min(1, 'Name is required'),
  email: z.string().email('Invalid email address'),
  description: z.string().optional(),
});

type FormData = z.infer<typeof formSchema>;

export function WorkflowForm() {
  const form = useForm<FormData>({
    resolver: zodResolver(formSchema),
    defaultValues: {
      name: '',
      email: '',
      description: '',
    },
  });

  function onSubmit(data: FormData) {
    console.log(data);
  }

  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-6">
        <FormField
          control={form.control}
          name="name"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Workflow Name</FormLabel>
              <FormControl>
                <Input placeholder="Enter workflow name" {...field} />
              </FormControl>
              <FormDescription>
                Give your workflow a descriptive name.
              </FormDescription>
              <FormMessage />
            </FormItem>
          )}
        />

        <FormField
          control={form.control}
          name="email"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Email</FormLabel>
              <FormControl>
                <Input type="email" placeholder="Enter email" {...field} />
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />

        <FormField
          control={form.control}
          name="description"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Description</FormLabel>
              <FormControl>
                <Textarea placeholder="Enter description" {...field} />
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />

        <Button type="submit">Create Workflow</Button>
      </form>
    </Form>
  );
}
```

### Dialog Component

The Dialog component provides modal dialogs with proper focus management and accessibility.

```typescript
interface DialogProps {
  open?: boolean;
  onOpenChange?: (open: boolean) => void;
}
```

#### Dialog Components

- `Dialog`: Main dialog container
- `DialogTrigger`: Element that triggers the dialog
- `DialogContent`: Dialog content container
- `DialogHeader`: Dialog header section
- `DialogTitle`: Dialog title
- `DialogDescription`: Dialog description
- `DialogFooter`: Dialog footer section

#### Example

```tsx
import { Dialog, DialogContent, DialogHeader, DialogTitle, DialogDescription, DialogFooter, DialogTrigger } from '@/components/ui/dialog';
import { Button } from '@/components/ui/button';

export function DeleteWorkflowDialog({ workflowId, onDelete }: { workflowId: string; onDelete: () => void }) {
  return (
    <Dialog>
      <DialogTrigger asChild>
        <Button variant="destructive" size="sm">
          Delete Workflow
        </Button>
      </DialogTrigger>
      <DialogContent>
        <DialogHeader>
          <DialogTitle>Delete Workflow</DialogTitle>
          <DialogDescription>
            Are you sure you want to delete this workflow? This action cannot be undone.
          </DialogDescription>
        </DialogHeader>
        <DialogFooter>
          <Button variant="outline">Cancel</Button>
          <Button variant="destructive" onClick={onDelete}>
            Delete
          </Button>
        </DialogFooter>
      </DialogContent>
    </Dialog>
  );
}
```

### Select Component

The Select component provides a customizable select dropdown with keyboard navigation.

```typescript
interface SelectProps {
  value?: string;
  onValueChange?: (value: string) => void;
  disabled?: boolean;
}
```

#### Select Components

- `Select`: Main select container
- `SelectTrigger`: Select trigger button
- `SelectValue`: Displayed value
- `SelectContent`: Dropdown content
- `SelectItem`: Individual option
- `SelectGroup`: Group of options
- `SelectLabel`: Group label
- `SelectSeparator`: Visual separator

#### Example

```tsx
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from '@/components/ui/select';

export function WorkflowStatusSelect({ value, onValueChange }: { value?: string; onValueChange: (value: string) => void }) {
  return (
    <Select value={value} onValueChange={onValueChange}>
      <SelectTrigger>
        <SelectValue placeholder="Select status" />
      </SelectTrigger>
      <SelectContent>
        <SelectItem value="draft">Draft</SelectItem>
        <SelectItem value="published">Published</SelectItem>
        <SelectItem value="archived">Archived</SelectItem>
      </SelectContent>
    </Select>
  );
}
```

### Table Component

The Table component provides a structured way to display tabular data.

```typescript
interface TableProps extends React.HTMLAttributes<HTMLTableElement> {}
```

#### Table Components

- `Table`: Main table container
- `TableHeader`: Table header section
- `TableBody`: Table body section
- `TableFooter`: Table footer section
- `TableRow`: Table row
- `TableHead`: Table header cell
- `TableCell`: Table data cell
- `TableCaption`: Table caption

#### Example

```tsx
import { Table, TableBody, TableCell, TableHead, TableHeader, TableRow } from '@/components/ui/table';

export function WorkflowsTable({ workflows }: { workflows: Workflow[] }) {
  return (
    <Table>
      <TableHeader>
        <TableRow>
          <TableHead>Name</TableHead>
          <TableHead>Status</TableHead>
          <TableHead>Created</TableHead>
          <TableHead>Actions</TableHead>
        </TableRow>
      </TableHeader>
      <TableBody>
        {workflows.map((workflow) => (
          <TableRow key={workflow.id}>
            <TableCell>{workflow.name}</TableCell>
            <TableCell>{workflow.status}</TableCell>
            <TableCell>{new Date(workflow.createdAt).toLocaleDateString()}</TableCell>
            <TableCell>
              <Button variant="ghost" size="sm">
                Edit
              </Button>
            </TableCell>
          </TableRow>
        ))}
      </TableBody>
    </Table>
  );
}
```

### Input Components

#### Input
```typescript
interface InputProps extends React.InputHTMLAttributes<HTMLInputElement> {}
```

#### Textarea
```typescript
interface TextareaProps extends React.TextareaHTMLAttributes<HTMLTextAreaElement> {}
```

#### Examples

```tsx
import { Input } from '@/components/ui/input';
import { Textarea } from '@/components/ui/textarea';

// Basic input
<Input placeholder="Enter text" />

// Input with type
<Input type="email" placeholder="Enter email" />

// Textarea
<Textarea placeholder="Enter description" rows={4} />
```

### Card Component

The Card component provides a container for content with consistent styling.

```typescript
interface CardProps extends React.HTMLAttributes<HTMLDivElement> {}
```

#### Card Components

- `Card`: Main card container
- `CardHeader`: Card header section
- `CardTitle`: Card title
- `CardDescription`: Card description
- `CardContent`: Card content section
- `CardFooter`: Card footer section

#### Example

```tsx
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from '@/components/ui/card';

export function WorkflowCard({ workflow }: { workflow: Workflow }) {
  return (
    <Card>
      <CardHeader>
        <CardTitle>{workflow.name}</CardTitle>
        <CardDescription>{workflow.description}</CardDescription>
      </CardHeader>
      <CardContent>
        <p>Status: {workflow.status}</p>
        <p>Created: {new Date(workflow.createdAt).toLocaleDateString()}</p>
      </CardContent>
    </Card>
  );
}
```

### Tabs Component

The Tabs component provides tabbed navigation.

```typescript
interface TabsProps {
  value?: string;
  onValueChange?: (value: string) => void;
  defaultValue?: string;
}
```

#### Tabs Components

- `Tabs`: Main tabs container
- `TabsList`: Container for tab triggers
- `TabsTrigger`: Individual tab trigger
- `TabsContent`: Content for each tab

#### Example

```tsx
import { Tabs, TabsContent, TabsList, TabsTrigger } from '@/components/ui/tabs';

export function WorkflowTabs() {
  return (
    <Tabs defaultValue="overview">
      <TabsList>
        <TabsTrigger value="overview">Overview</TabsTrigger>
        <TabsTrigger value="executions">Executions</TabsTrigger>
        <TabsTrigger value="settings">Settings</TabsTrigger>
      </TabsList>
      <TabsContent value="overview">
        <p>Workflow overview content</p>
      </TabsContent>
      <TabsContent value="executions">
        <p>Execution history</p>
      </TabsContent>
      <TabsContent value="settings">
        <p>Workflow settings</p>
      </TabsContent>
    </Tabs>
  );
}
```

### Badge Component

The Badge component provides small status indicators.

```typescript
interface BadgeProps extends React.HTMLAttributes<HTMLDivElement> {
  variant?: 'default' | 'secondary' | 'destructive' | 'outline';
}
```

#### Example

```tsx
import { Badge } from '@/components/ui/badge';

<Badge variant="default">Active</Badge>
<Badge variant="secondary">Draft</Badge>
<Badge variant="destructive">Failed</Badge>
<Badge variant="outline">Completed</Badge>
```

### Alert Component

The Alert component provides contextual feedback messages.

```typescript
interface AlertProps extends React.HTMLAttributes<HTMLDivElement> {}
```

#### Alert Components

- `Alert`: Main alert container
- `AlertTitle`: Alert title
- `AlertDescription`: Alert description

#### Example

```tsx
import { Alert, AlertDescription, AlertTitle } from '@/components/ui/alert';
import { AlertCircle, CheckCircle } from 'lucide-react';

// Error alert
<Alert variant="destructive">
  <AlertCircle className="h-4 w-4" />
  <AlertTitle>Error</AlertTitle>
  <AlertDescription>
    There was an error processing your request.
  </AlertDescription>
</Alert>

// Success alert
<Alert>
  <CheckCircle className="h-4 w-4" />
  <AlertTitle>Success</AlertTitle>
  <AlertDescription>
    Your workflow has been created successfully.
  </AlertDescription>
</Alert>
```

### Toast Component

The Toast component provides non-intrusive notifications.

```typescript
interface ToastProps {
  title?: string;
  description?: string;
  action?: React.ReactNode;
}
```

#### Example

```tsx
import { toast } from 'sonner';

// Show a toast
toast('Workflow created successfully');

// Show a toast with title and description
toast('Success', {
  description: 'Your workflow has been created successfully.',
});

// Show an error toast
toast.error('Error', {
  description: 'Failed to create workflow.',
});
```

## Custom Components

### Sidebar Component

The Sidebar component provides navigation for the application.

```typescript
interface SidebarProps {
  children: React.ReactNode;
}
```

#### Example

```tsx
import { Sidebar } from '@/components/Sidebar';
import { SidebarItem } from '@/components/ui/sidebar';
import { Home, Workflow, Settings, BarChart3 } from 'lucide-react';

export function AppSidebar() {
  return (
    <Sidebar>
      <SidebarItem href="/dashboard" icon={Home}>
        Dashboard
      </SidebarItem>
      <SidebarItem href="/workflows" icon={Workflow}>
        Workflows
      </SidebarItem>
      <SidebarItem href="/analytics" icon={BarChart3}>
        Analytics
      </SidebarItem>
      <SidebarItem href="/settings" icon={Settings}>
        Settings
      </SidebarItem>
    </Sidebar>
  );
}
```

### ModeToggle Component

The ModeToggle component provides theme switching functionality.

```typescript
interface ModeToggleProps {}
```

#### Example

```tsx
import { ModeToggle } from '@/components/ModeToggle';

export function Header() {
  return (
    <header className="flex items-center justify-between p-4">
      <h1>Auto-Scraper</h1>
      <ModeToggle />
    </header>
  );
}
```

### UserAvailableCreditsBadge Component

The UserAvailableCreditsBadge component displays user credits.

```typescript
interface UserAvailableCreditsBadgeProps {
  credits: number;
}
```

#### Example

```tsx
import { UserAvailableCreditsBadge } from '@/components/UserAvailableCreditsBadge';

export function UserProfile({ user }: { user: User }) {
  return (
    <div className="flex items-center gap-4">
      <span>{user.name}</span>
      <UserAvailableCreditsBadge credits={user.credits} />
    </div>
  );
}
```

### Logo Component

The Logo component displays the application logo.

```typescript
interface LogoProps {
  className?: string;
}
```

#### Example

```tsx
import { Logo } from '@/components/Logo';

export function Header() {
  return (
    <header className="flex items-center gap-4 p-4">
      <Logo className="h-8 w-8" />
      <h1>Auto-Scraper</h1>
    </header>
  );
}
```

### BreadcrumbHeader Component

The BreadcrumbHeader component provides navigation breadcrumbs.

```typescript
interface BreadcrumbHeaderProps {
  items: { label: string; href?: string }[];
}
```

#### Example

```tsx
import { BreadcrumbHeader } from '@/components/BreadcrumbHeader';

export function WorkflowPage({ workflow }: { workflow: Workflow }) {
  const breadcrumbItems = [
    { label: 'Workflows', href: '/workflows' },
    { label: workflow.name },
  ];

  return (
    <div>
      <BreadcrumbHeader items={breadcrumbItems} />
      {/* Page content */}
    </div>
  );
}
```

### TooltipWrapper Component

The TooltipWrapper component provides tooltip functionality.

```typescript
interface TooltipWrapperProps {
  children: React.ReactNode;
  content: string;
  side?: 'top' | 'right' | 'bottom' | 'left';
}
```

#### Example

```tsx
import { TooltipWrapper } from '@/components/TooltipWrapper';
import { Button } from '@/components/ui/button';
import { Info } from 'lucide-react';

export function InfoButton() {
  return (
    <TooltipWrapper content="This button provides additional information">
      <Button variant="ghost" size="icon">
        <Info className="h-4 w-4" />
      </Button>
    </TooltipWrapper>
  );
}
```

### ReactCountUpWrapper Component

The ReactCountUpWrapper component provides animated number counting.

```typescript
interface ReactCountUpWrapperProps {
  end: number;
  duration?: number;
  className?: string;
}
```

#### Example

```tsx
import { ReactCountUpWrapper } from '@/components/ReactCountUpWrapper';

export function StatsCard({ title, value }: { title: string; value: number }) {
  return (
    <div className="p-4 border rounded-lg">
      <h3 className="text-sm font-medium text-muted-foreground">{title}</h3>
      <ReactCountUpWrapper end={value} className="text-2xl font-bold" />
    </div>
  );
}
```

## Component Patterns

### Form Pattern

The standard form pattern using React Hook Form and Zod validation:

```tsx
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';
import { Form, FormField, FormItem, FormLabel, FormControl, FormMessage } from '@/components/ui/form';
import { Input } from '@/components/ui/input';
import { Button } from '@/components/ui/button';

const schema = z.object({
  field: z.string().min(1, 'Field is required'),
});

type FormData = z.infer<typeof schema>;

export function StandardForm() {
  const form = useForm<FormData>({
    resolver: zodResolver(schema),
    defaultValues: { field: '' },
  });

  function onSubmit(data: FormData) {
    // Handle form submission
  }

  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)}>
        <FormField
          control={form.control}
          name="field"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Field Label</FormLabel>
              <FormControl>
                <Input {...field} />
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />
        <Button type="submit">Submit</Button>
      </form>
    </Form>
  );
}
```

### Dialog Pattern

The standard dialog pattern for confirmations and forms:

```tsx
import { Dialog, DialogContent, DialogHeader, DialogTitle, DialogTrigger } from '@/components/ui/dialog';
import { Button } from '@/components/ui/button';

export function StandardDialog() {
  return (
    <Dialog>
      <DialogTrigger asChild>
        <Button>Open Dialog</Button>
      </DialogTrigger>
      <DialogContent>
        <DialogHeader>
          <DialogTitle>Dialog Title</DialogTitle>
        </DialogHeader>
        <div className="space-y-4">
          {/* Dialog content */}
        </div>
      </DialogContent>
    </Dialog>
  );
}
```

### Table Pattern

The standard table pattern with actions:

```tsx
import { Table, TableBody, TableCell, TableHead, TableHeader, TableRow } from '@/components/ui/table';
import { Button } from '@/components/ui/button';
import { MoreHorizontal, Edit, Trash2 } from 'lucide-react';
import { DropdownMenu, DropdownMenuContent, DropdownMenuItem, DropdownMenuTrigger } from '@/components/ui/dropdown-menu';

export function StandardTable({ data }: { data: any[] }) {
  return (
    <Table>
      <TableHeader>
        <TableRow>
          <TableHead>Name</TableHead>
          <TableHead>Status</TableHead>
          <TableHead>Actions</TableHead>
        </TableRow>
      </TableHeader>
      <TableBody>
        {data.map((item) => (
          <TableRow key={item.id}>
            <TableCell>{item.name}</TableCell>
            <TableCell>{item.status}</TableCell>
            <TableCell>
              <DropdownMenu>
                <DropdownMenuTrigger asChild>
                  <Button variant="ghost" size="icon">
                    <MoreHorizontal className="h-4 w-4" />
                  </Button>
                </DropdownMenuTrigger>
                <DropdownMenuContent>
                  <DropdownMenuItem>
                    <Edit className="h-4 w-4 mr-2" />
                    Edit
                  </DropdownMenuItem>
                  <DropdownMenuItem className="text-destructive">
                    <Trash2 className="h-4 w-4 mr-2" />
                    Delete
                  </DropdownMenuItem>
                </DropdownMenuContent>
              </DropdownMenu>
            </TableCell>
          </TableRow>
        ))}
      </TableBody>
    </Table>
  );
}
```

## Styling and Theming

### CSS Classes

The application uses Tailwind CSS for styling. Common utility classes:

- **Layout**: `flex`, `grid`, `space-x-4`, `space-y-4`
- **Spacing**: `p-4`, `m-2`, `gap-4`
- **Typography**: `text-sm`, `font-medium`, `text-muted-foreground`
- **Colors**: `bg-primary`, `text-destructive`, `border-input`
- **States**: `hover:bg-accent`, `focus:ring-2`, `disabled:opacity-50`

### Theme Variables

The application uses CSS custom properties for theming:

```css
:root {
  --background: 0 0% 100%;
  --foreground: 222.2 84% 4.9%;
  --primary: 222.2 47.4% 11.2%;
  --primary-foreground: 210 40% 98%;
  --secondary: 210 40% 96%;
  --secondary-foreground: 222.2 84% 4.9%;
  --muted: 210 40% 96%;
  --muted-foreground: 215.4 16.3% 46.9%;
  --accent: 210 40% 96%;
  --accent-foreground: 222.2 84% 4.9%;
  --destructive: 0 84.2% 60.2%;
  --destructive-foreground: 210 40% 98%;
  --border: 214.3 31.8% 91.4%;
  --input: 214.3 31.8% 91.4%;
  --ring: 222.2 84% 4.9%;
  --radius: 0.5rem;
}
```

### Dark Mode

The application supports dark mode using the `next-themes` library:

```tsx
import { useTheme } from 'next-themes';

export function ThemeToggle() {
  const { theme, setTheme } = useTheme();

  return (
    <Button
      variant="ghost"
      size="icon"
      onClick={() => setTheme(theme === 'dark' ? 'light' : 'dark')}
    >
      <Sun className="h-4 w-4 rotate-0 scale-100 transition-all dark:-rotate-90 dark:scale-0" />
      <Moon className="absolute h-4 w-4 rotate-90 scale-0 transition-all dark:rotate-0 dark:scale-100" />
    </Button>
  );
}
```

### Responsive Design

Components are designed to be responsive using Tailwind's responsive prefixes:

```tsx
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
  {/* Responsive grid */}
</div>

<div className="flex flex-col sm:flex-row gap-4">
  {/* Responsive flex layout */}
</div>
```

### Accessibility

All components follow accessibility best practices:

- Proper ARIA labels and descriptions
- Keyboard navigation support
- Focus management
- Screen reader compatibility
- Color contrast compliance

### Performance

Components are optimized for performance:

- React.memo for expensive components
- Lazy loading for large components
- Efficient re-renders
- Minimal bundle size
- Tree shaking support