# Frontend - User Relationship Network UI

A **React + TypeScript** frontend that visualizes user relationships and hobbies through an **interactive graph** powered by React Flow.

---

## 🧰 Tech Stack

- **Framework:** React 18.3+
- **Language:** TypeScript 5.5+
- **Build Tool:** Vite 7.0+
- **Graph Library:** React Flow 12.0+
- **HTTP Client:** Axios 1.7+
- **Styling:** External CSS modules

---

## 📂 Project Structure

```
frontend/
├── src/
│   ├── components/
│   │   ├── HobbyManagement.tsx      # Left panel - hobby CRUD
│   │   ├── UserManagement.tsx       # Right panel - user CRUD
│   │   ├── GraphCanvas.tsx          # Central graph visualization
│   │   ├── CustomNode.tsx           # Custom user node
│   │   ├── EditUserModal.tsx        # User edit modal
│   │   ├── Toast.tsx                # Notification component
│   │   └── ToastContainer.tsx       # Toast wrapper
│   ├── services/
│   │   └── api.ts                   # Axios API client
│   ├── hooks/
│   │   └── useToast.ts              # Toast hook
│   ├── types/
│   │   └── index.ts                 # Type definitions
│   ├── styles/
│   │   ├── App.css
│   │   ├── HobbyManagement.css
│   │   ├── UserManagement.css
│   │   ├── GraphCanvas.css
│   │   ├── CustomNode.css
│   │   ├── EditUserModal.css
│   │   ├── Toast.css
│   │   └── index.css
│   ├── App.tsx                      # Main component
│   ├── main.tsx                     # Entry point
│   └── index.css                    # Global styles
├── public/
├── package.json
├── tsconfig.json
├── vite.config.ts
└── README.md
```

---

## ⚙️ Setup & Installation

### 1. Create Project (Optional)
```bash
npm create vite@latest frontend -- --template react-ts
cd frontend
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Start Development Server
```bash
npm run dev
```

App available at: `http://localhost:5173`

---

## ✨ Features

### 🧩 Hobby Management (Left Panel)
- Create and delete hobbies  
- Search and filter list  
- Drag-and-drop to assign to users  
- Confirmation for deletions  
- Built-in usage instructions  

### 🕸️ Graph Canvas (Center)
- Dynamic user graph visualization  
- Drag to connect or rearrange nodes  
- Click edges to unlink friends  
- Node color based on popularity  
- Smooth animations and zoom controls  
- Integrated minimap and legend  

### 👤 User Management (Right Panel)
- Add, update, and delete users  
- Form validation for input fields  
- View and edit user hobbies  
- Modal for editing user info  
- Display user’s friends and unlink options  

### 🔔 Toast Notifications
- Success (green): successful actions  
- Error (red): failed API calls  
- Warning (orange): duplicate or invalid  
- Info (blue): general updates  
- Auto-dismiss (3s) or manual close  

---

## 📦 Dependencies

```json
{
  "dependencies": {
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "@xyflow/react": "^12.0.0",
    "axios": "^1.7.0"
  },
  "devDependencies": {
    "@types/react": "^18.3.0",
    "@types/react-dom": "^18.3.0",
    "@vitejs/plugin-react": "^4.3.0",
    "typescript": "^5.5.0",
    "vite": "^7.0.0"
  }
}
```

---

## 🔌 API Integration

### `src/services/api.ts`

```ts
const API_BASE_URL = 'http://localhost:8000';

export const userApi = {
  getAllUsers: () => Promise<User[]>,
  createUser: (data: UserCreate) => Promise<User>,
  updateUser: (id: string, data: Partial<UserCreate>) => Promise<User>,
  deleteUser: (id: string) => Promise<void>,
  linkUsers: (id: string, friendId: string) => Promise<void>,
  unlinkUsers: (id: string, friendId: string) => Promise<void>,
  getGraphData: () => Promise<GraphData>
};
```

---

## 🧱 Component Overview

### `HobbyManagement`
Manages all hobby-related actions: create, filter, drag, and delete.

### `UserManagement`
Displays all users with create/edit/delete options and friend management.

### `GraphCanvas`
Main visualization panel showing users as nodes and friendships as edges.

### `CustomNode`
Styled node component showing username, age, and popularity score.

### `EditUserModal`
Modal window to update user information with real-time validation.

### `Toast` & `ToastContainer`
Reusable toast notification components with animation and auto-dismiss.

---

## 🎨 Styling

### Color Palette

```css
/* Node Colors */
--blue: #3b82f6;    /* Low popularity (≤5) */
--orange: #f59e0b;  /* High popularity (>5) */

/* UI Colors */
--green: #10b981;   /* Success */
--red: #ef4444;     /* Error */
--dark: #1a1a1a;    /* Text */
--light: #fafafa;   /* Background */
--border: #e5e5e5;  /* Divider lines */
```

### Layout Metrics
- Sidebar width: **260px**  
- Font size: **0.72rem–1.5rem**  
- Spacing range: **0.3rem–1.5rem**  
- Responsive three-panel layout  

---

## 🧪 Development Commands

### Build Production Bundle
```bash
npm run build
```

Output folder: `dist/`

### Preview Build
```bash
npm run preview
```

### Type Checking
```bash
npx tsc --noEmit
```

---

## 📱 Responsive Layout

- Dual sidebars (260px fixed width)
- Adaptive central graph
- Scrollable, compact side content
- Optimized for laptop screens and larger devices

---

## ⚙️ Config Files

### `vite.config.ts`
```ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  server: {
    port: 5173
  }
});
```

### `tsconfig.json`
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "jsx": "react-jsx",
    "strict": true,
    "moduleResolution": "bundler"
  },
  "include": ["src"]
}
```

---

## 🧰 Troubleshooting

**CORS Problems:**  
Ensure backend has CORS enabled and API base URL matches in `api.ts`.

**Graph Not Visible:**  
Install React Flow dependency:
```bash
npm install @xyflow/react
```

**Toast Missing:**  
Confirm `<ToastContainer />` is rendered in `App.tsx`.

**TypeScript Errors:**  
Clear cache and reinstall:
```bash
rm -rf node_modules package-lock.json
npm install
```

---

## 🚀 Deployment Options

### Vercel (Recommended)
```bash
npm run build
```
Link GitHub repository and deploy automatically.

### Netlify
```bash
npm run build
```
Drag and drop `dist/` to Netlify dashboard.

### Environment Setup
Create `.env.production`:
```
VITE_API_URL=https://your-api-domain.com
```

Then update `api.ts`:
```ts
const API_BASE_URL = import.meta.env.VITE_API_URL || 'http://localhost:8000';
```

---

## 🧭 Usage Guide

1. **Add Users** → Fill out the “New User” form.  
2. **Create Hobbies** → Add hobbies from the left sidebar.  
3. **Connect Users** → Drag between nodes to create friendships.  
4. **Edit User** → Click the ✏️ icon to update details.  
5. **Assign Hobbies** → Drag hobbies into user panels.  
6. **Unlink Friends** → Click edge or unlink button.  
7. **Delete User** → Unlink all friendships first.

---

## 📚 Helpful Resources

- [React Official Docs](https://react.dev)  
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)  
- [React Flow Documentation](https://reactflow.dev)  
- [Vite Guide](https://vitejs.dev/guide/)  
- [Axios Docs](https://axios-http.com/docs/intro)
````
