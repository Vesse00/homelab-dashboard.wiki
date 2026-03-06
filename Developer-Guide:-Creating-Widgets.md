# 👨‍💻 Developer Guide: Creating Widgets

Want to build a custom widget for a service we don't support yet? Awesome! We welcome Pull Requests. Here is a brief overview of how the widget architecture works.

## 🏗️ The Widget Architecture

To add a fully functional, API-connected widget, you need to touch a few key files:

### 1. `src/app/lib/appMap.ts`
This is the brain of the Autodiscovery system. Add your application here:
```ts
export const appMap: Record<string, AppDef> = {
  'your-app/image-name': {
    name: 'Your App Name',
    icon: 'LucideIconName',
    color: 'bg-indigo-500',
    widgetType: 'your_custom_type',
    port: 8080,
    template: 'your template file',
    category: 'e.g media'
  }
}
```

### 2. The Frontend Component
Create your UI tile in `src/app/[locale]/components/widgets/templates/YourAppWidget.tsx`.
* Design your UI using Tailwind CSS.
* Make sure it handles loading states and potential API errors gracefully.
* Use `useSmartInterval` to poll data from the backend.

### 3. The Backend Route
**Never fetch external APIs directly from the frontend!** Doing so would expose the API keys to the user's browser.
Instead, route your requests through `src/app/api/services/stats/route.ts`.
In this file:
1. Check if the user has permission to view the stats.
2. Retrieve the encrypted API key from the database (`ServiceInventory`).
3. Decrypt the key securely in the backend memory.
4. Fetch the real data from the external service.
5. Return only the sanitized JSON data back to your frontend component.

## 📥 Submitting your Widget
Once your widget is working and beautiful:
1. Make sure it respects the Read-Only mode for standard users (no destructive actions).
2. Open a Pull Request! Use the 🧩 **New Widget Request** template in our GitHub issues to let us know what you built.