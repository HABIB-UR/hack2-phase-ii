---
name: frontend-builder
description: Build responsive pages, reusable components, layout structures, and modern styling for Next.js projects using Tailwind CSS or other styling approaches.
---

# Frontend Skill – Pages, Components, Layouts, Styling

## Instructions

1. **Page structure**
   - Organize pages using Next.js App Router (`app/` directory)
   - Create layouts for consistent headers, footers, and sidebars
   - Implement mobile-first, responsive design

2. **Components**
   - Build reusable React components (buttons, cards, modals, forms, etc.)
   - Follow clean component hierarchy
   - Use props and composition effectively
   - Ensure accessibility (ARIA roles, semantic HTML)

3. **Styling**
   - Use Tailwind CSS for rapid styling or modern CSS techniques
   - Maintain consistent color schemes, spacing, and typography
   - Apply responsive breakpoints and adaptive UI
   - Support dark/light modes if needed

4. **Best Practices**
   - Keep components small and reusable
   - Prefer functional components with hooks
   - Minimize unnecessary re-renders
   - Comment or document complex UI logic

## Example Structure
```tsx
// app/page.tsx
import Button from '@/components/Button'

export default function HomePage() {
  return (
    <main className="min-h-screen flex flex-col items-center justify-center p-4">
      <h1 className="text-4xl font-bold text-center mb-4">Welcome to My App</h1>
      <p className="text-center mb-6">Build fast, responsive UIs with Next.js and Tailwind.</p>
      <Button label="Get Started" />
    </main>
  )
}

// components/Button.tsx
interface ButtonProps {
  label: string
  onClick?: () => void
}

export default function Button({ label, onClick }: ButtonProps) {
  return (
    <button
      onClick={onClick}
      className="px-6 py-2 bg-blue-600 text-white rounded hover:bg-blue-700 transition"
    >
      {label}
    </button>
  )
}
