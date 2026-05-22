# Pomodoro Timer Desktop App Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a desktop Pomodoro timer app with task list using Electron + React + Vite.

**Architecture:** Single-window Electron app with React frontend. Timer state managed via custom hooks, task persistence via localStorage. No backend needed.

**Tech Stack:** Electron 28+, React 18, Vite 5, vite-plugin-electron, electron-builder

---

### File Structure

```
pomodoro-app/
├── package.json              # Dependencies and scripts
├── vite.config.js            # Vite + Electron plugin config
├── index.html                # HTML entry point
├── electron/
│   ├── main.js               # Electron main process (window, notifications)
│   └── preload.js            # Preload script (context bridge)
├── src/
│   ├── main.jsx              # React DOM entry
│   ├── App.jsx               # Root component, coordinates hooks
│   ├── App.css               # Global styles and layout
│   ├── components/
│   │   ├── Timer.jsx         # Timer display, controls, progress ring
│   │   ├── Timer.css         # Timer styles
│   │   ├── TaskList.jsx      # Task list sidebar
│   │   ├── TaskList.css      # Task list styles
│   │   └── TaskItem.jsx      # Single task row
│   └── hooks/
│       ├── useTimer.js       # Timer state machine
│       └── useTasks.js       # Task CRUD with localStorage
```

---

### Task 1: Project Scaffolding (package.json, vite config, electron main)

**Files:**
- Create: `pomodoro-app/package.json`
- Create: `pomodoro-app/vite.config.js`
- Create: `pomodoro-app/index.html`
- Create: `pomodoro-app/electron/main.js`
- Create: `pomodoro-app/electron/preload.js`

- [ ] **Step 1: Create package.json**

```json
{
  "name": "pomodoro-app",
  "version": "1.0.0",
  "description": "Desktop Pomodoro Timer with Task List",
  "main": "electron/main.js",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.3.1",
    "react-dom": "^18.3.1"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.3.4",
    "electron": "^33.2.0",
    "vite": "^6.0.0",
    "vite-plugin-electron": "^0.28.8",
    "vite-plugin-electron-renderer": "^0.14.6"
  }
}
```

- [ ] **Step 2: Create vite.config.js**

```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import electron from 'vite-plugin-electron'
import renderer from 'vite-plugin-electron-renderer'

export default defineConfig({
  plugins: [
    react(),
    electron([
      {
        entry: 'electron/main.js',
      },
      {
        entry: 'electron/preload.js',
        onstart(options) {
          options.reload()
        },
      },
    ]),
    renderer(),
  ],
})
```

- [ ] **Step 3: Create index.html**

```html
<!DOCTYPE html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>番茄钟</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

- [ ] **Step 4: Create electron/main.js**

```js
const { app, BrowserWindow, Notification } = require('electron')
const path = require('path')

let mainWindow

function createWindow() {
  mainWindow = new BrowserWindow({
    width: 800,
    height: 600,
    minWidth: 700,
    minHeight: 500,
    webPreferences: {
      preload: path.join(__dirname, 'preload.js'),
      contextIsolation: true,
      nodeIntegration: false,
    },
    titleBarStyle: 'hiddenInset',
    frame: process.platform === 'darwin',
  })

  if (process.env.VITE_DEV_SERVER_URL) {
    mainWindow.loadURL(process.env.VITE_DEV_SERVER_URL)
  } else {
    mainWindow.loadFile(path.join(__dirname, '../dist/index.html'))
  }
}

app.whenReady().then(createWindow)

app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') app.quit()
})

app.on('activate', () => {
  if (BrowserWindow.getAllWindows().length === 0) createWindow()
})
```

- [ ] **Step 5: Create electron/preload.js**

```js
const { contextBridge } = require('electron')

contextBridge.exposeInMainWorld('electronAPI', {
  platform: process.platform,
})
```

- [ ] **Step 6: Install dependencies**

Run: `cd pomodoro-app && npm install`
Expected: All dependencies downloaded, no errors.

- [ ] **Step 7: Verify scaffold runs**

Run: `cd pomodoro-app && npx vite --port 5173`
Expected: Vite dev server starts, Electron window opens.

---

### Task 2: Timer Hook (useTimer)

**Files:**
- Create: `pomodoro-app/src/hooks/useTimer.js`

- [ ] **Step 1: Create useTimer hook with state machine**

```js
import { useState, useEffect, useRef, useCallback } from 'react'

const MODES = {
  focus: 25 * 60,
  shortBreak: 5 * 60,
  longBreak: 15 * 60,
}

export default function useTimer() {
  const [mode, setMode] = useState('focus')
  const [state, setState] = useState('idle') // idle | running | paused | finished
  const [timeLeft, setTimeLeft] = useState(MODES.focus)
  const [sessionCount, setSessionCount] = useState(0)
  const intervalRef = useRef(null)
  const autoAdvanceRef = useRef(null)

  const clearTimer = useCallback(() => {
    if (intervalRef.current) {
      clearInterval(intervalRef.current)
      intervalRef.current = null
    }
  }, [])

  const start = useCallback(() => {
    if (state === 'idle' || state === 'paused') {
      setState('running')
    }
  }, [state])

  const pause = useCallback(() => {
    if (state === 'running') {
      clearTimer()
      setState('paused')
    }
  }, [state, clearTimer])

  const reset = useCallback(() => {
    clearTimer()
    if (autoAdvanceRef.current) clearTimeout(autoAdvanceRef.current)
    setTimeLeft(MODES[mode])
    setState('idle')
  }, [mode, clearTimer])

  const switchMode = useCallback((newMode) => {
    clearTimer()
    if (autoAdvanceRef.current) clearTimeout(autoAdvanceRef.current)
    setMode(newMode)
    setTimeLeft(MODES[newMode])
    setState('idle')
  }, [clearTimer])

  const skip = useCallback(() => {
    // Skip the auto-advance delay and go to next mode immediately
    clearTimer()
    if (autoAdvanceRef.current) clearTimeout(autoAdvanceRef.current)

    if (mode === 'focus') {
      const newSessionCount = sessionCount + 1
      setSessionCount(newSessionCount)
      const nextMode = newSessionCount % 4 === 0 ? 'longBreak' : 'shortBreak'
      setMode(nextMode)
      setTimeLeft(MODES[nextMode])
    } else {
      setMode('focus')
      setTimeLeft(MODES.focus)
    }
    setState('idle')
  }, [mode, sessionCount, clearTimer])

  useEffect(() => {
    if (state !== 'running') return

    intervalRef.current = setInterval(() => {
      setTimeLeft((prev) => {
        if (prev <= 1) {
          clearTimer()
          setState('finished')
          return 0
        }
        return prev - 1
      })
    }, 1000)

    return clearTimer
  }, [state, clearTimer])

  // Auto-advance to next mode when finished
  useEffect(() => {
    if (state !== 'finished') return

    let nextMode
    if (mode === 'focus') {
      const newSessionCount = sessionCount + 1
      setSessionCount(newSessionCount)
      nextMode = newSessionCount % 4 === 0 ? 'longBreak' : 'shortBreak'
    } else {
      nextMode = 'focus'
    }

    autoAdvanceRef.current = setTimeout(() => {
      setMode(nextMode)
      setTimeLeft(MODES[nextMode])
      setState('idle')
    }, 2000)

    return () => {
      if (autoAdvanceRef.current) clearTimeout(autoAdvanceRef.current)
    }
  }, [state, mode, sessionCount])

  const totalTime = MODES[mode]
  const progress = 1 - timeLeft / totalTime

  return {
    mode,
    state,
    timeLeft,
    sessionCount,
    progress,
    start,
    pause,
    reset,
    switchMode,
    skip,
  }
}
```

- [ ] **Step 2: Create src/main.jsx entry point**

```jsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App'
import './App.css'

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
)
```

---

### Task 3: Tasks Hook (useTasks)

**Files:**
- Create: `pomodoro-app/src/hooks/useTasks.js`

- [ ] **Step 1: Create useTasks hook**

```js
import { useState, useEffect, useCallback } from 'react'

const STORAGE_KEY = 'pomodoro-tasks'

function loadTasks() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY)
    return raw ? JSON.parse(raw) : []
  } catch {
    return []
  }
}

export default function useTasks() {
  const [tasks, setTasks] = useState(loadTasks)
  const [selectedTaskId, setSelectedTaskId] = useState(null)

  useEffect(() => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(tasks))
  }, [tasks])

  const addTask = useCallback((name) => {
    const trimmed = name.trim()
    if (!trimmed) return
    const newTask = {
      id: Date.now().toString(),
      name: trimmed,
      done: false,
      pomodoros: 0,
    }
    setTasks((prev) => [...prev, newTask])
    setSelectedTaskId(newTask.id)
  }, [])

  const deleteTask = useCallback((id) => {
    setTasks((prev) => prev.filter((t) => t.id !== id))
    setSelectedTaskId((prev) => (prev === id ? null : prev))
  }, [])

  const toggleTask = useCallback((id) => {
    setTasks((prev) =>
      prev.map((t) => (t.id === id ? { ...t, done: !t.done } : t))
    )
  }, [])

  const incrementPomodoro = useCallback((id) => {
    if (!id) return
    setTasks((prev) =>
      prev.map((t) => (t.id === id ? { ...t, pomodoros: t.pomodoros + 1 } : t))
    )
  }, [])

  const selectTask = useCallback((id) => {
    setSelectedTaskId(id)
  }, [])

  return {
    tasks,
    selectedTaskId,
    addTask,
    deleteTask,
    toggleTask,
    incrementPomodoro,
    selectTask,
  }
}
```

---

### Task 4: Timer Component

**Files:**
- Create: `pomodoro-app/src/components/Timer.jsx`
- Create: `pomodoro-app/src/components/Timer.css`

- [ ] **Step 1: Create Timer.jsx**

```jsx
import { useEffect, useRef } from 'react'
import './Timer.css'

const MODE_LABELS = {
  focus: '专注',
  shortBreak: '短休息',
  longBreak: '长休息',
}

function formatTime(seconds) {
  const m = Math.floor(seconds / 60)
  const s = seconds % 60
  return `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`
}

export default function Timer({
  mode,
  state,
  timeLeft,
  sessionCount,
  progress,
  onStart,
  onPause,
  onReset,
  onSwitchMode,
  onComplete,
}) {
  const canvasRef = useRef(null)

  // Draw progress ring
  useEffect(() => {
    const canvas = canvasRef.current
    if (!canvas) return
    const ctx = canvas.getContext('2d')
    const size = canvas.width
    const cx = size / 2
    const cy = size / 2
    const radius = size / 2 - 10
    const lineWidth = 6

    ctx.clearRect(0, 0, size, size)

    // Background circle
    ctx.beginPath()
    ctx.arc(cx, cy, radius, 0, Math.PI * 2)
    ctx.strokeStyle = '#e8e8e8'
    ctx.lineWidth = lineWidth
    ctx.stroke()

    // Progress arc
    const startAngle = -Math.PI / 2
    const endAngle = startAngle + Math.PI * 2 * progress
    ctx.beginPath()
    ctx.arc(cx, cy, radius, startAngle, endAngle)
    ctx.strokeStyle = mode === 'focus' ? '#e74c3c' : '#27ae60'
    ctx.lineWidth = lineWidth
    ctx.lineCap = 'round'
    ctx.stroke()
  }, [progress, mode])

  const handleMainButton = () => {
    if (state === 'idle') {
      onStart()
    } else if (state === 'running') {
      onPause()
    } else if (state === 'paused') {
      onStart()
    }
  }

  const showReset = state === 'running' || state === 'paused'
  const isFinished = state === 'finished'

  return (
    <div className="timer">
      <div className="timer-mode-tabs">
        {Object.entries(MODE_LABELS).map(([key, label]) => (
          <button
            key={key}
            className={`timer-mode-tab ${mode === key ? 'active' : ''}`}
            onClick={() => onSwitchMode(key)}
          >
            {label}
          </button>
        ))}
      </div>

      <div className="timer-ring-container">
        <canvas ref={canvasRef} width="220" height="220" className="timer-ring" />
        <div className="timer-time">
          {isFinished ? (
            <span className="timer-finished-text">✓</span>
          ) : (
            <span className="timer-digits">{formatTime(timeLeft)}</span>
          )}
        </div>
      </div>

      {isFinished ? (
        <button className="timer-btn timer-btn-next" onClick={onComplete}>
          继续
        </button>
      ) : (
        <div className="timer-controls">
          <button className="timer-btn timer-btn-main" onClick={handleMainButton}>
            {state === 'idle' && '开始'}
            {state === 'running' && '暂停'}
            {state === 'paused' && '继续'}
          </button>
          {showReset && (
            <button className="timer-btn timer-btn-reset" onClick={onReset}>
              重置
            </button>
          )}
        </div>
      )}

      <div className="timer-sessions">
        {'🍅'.repeat(Math.max(sessionCount, 1))}
        <span className="timer-sessions-count">× {sessionCount}</span>
      </div>
    </div>
  )
}
```

- [ ] **Step 2: Create Timer.css**

```css
.timer {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
  padding: 40px 20px;
}

.timer-mode-tabs {
  display: flex;
  gap: 4px;
  background: #f0f0f0;
  border-radius: 8px;
  padding: 4px;
}

.timer-mode-tab {
  padding: 6px 16px;
  border: none;
  border-radius: 6px;
  background: transparent;
  color: #666;
  font-size: 14px;
  cursor: pointer;
  transition: all 0.2s;
}

.timer-mode-tab.active {
  background: white;
  color: #333;
  font-weight: 600;
  box-shadow: 0 1px 3px rgba(0,0,0,0.1);
}

.timer-mode-tab:hover:not(.active) {
  color: #333;
}

.timer-ring-container {
  position: relative;
  width: 220px;
  height: 220px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.timer-ring {
  position: absolute;
}

.timer-time {
  position: relative;
  z-index: 1;
}

.timer-digits {
  font-size: 48px;
  font-weight: 300;
  color: #333;
  letter-spacing: 2px;
  font-variant-numeric: tabular-nums;
}

.timer-finished-text {
  font-size: 48px;
  color: #27ae60;
}

.timer-controls {
  display: flex;
  gap: 12px;
  align-items: center;
}

.timer-btn {
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 16px;
  transition: all 0.2s;
}

.timer-btn-main {
  padding: 12px 40px;
  background: #e74c3c;
  color: white;
  font-weight: 600;
  min-width: 120px;
}

.timer-btn-main:hover {
  background: #c0392b;
}

.timer-btn-reset {
  padding: 12px 24px;
  background: transparent;
  color: #999;
  border: 1px solid #ddd;
}

.timer-btn-reset:hover {
  color: #666;
  border-color: #ccc;
}

.timer-btn-next {
  padding: 12px 40px;
  background: #27ae60;
  color: white;
  font-weight: 600;
}

.timer-btn-next:hover {
  background: #219a52;
}

.timer-sessions {
  font-size: 20px;
  color: #999;
}

.timer-sessions-count {
  font-size: 14px;
  margin-left: 4px;
}
```

---

### Task 5: TaskItem Component

**Files:**
- Create: `pomodoro-app/src/components/TaskItem.jsx`

- [ ] **Step 1: Create TaskItem.jsx**

```jsx
export default function TaskItem({ task, isSelected, onToggle, onDelete, onSelect }) {
  return (
    <div
      className={`task-item ${task.done ? 'task-item--done' : ''} ${isSelected ? 'task-item--selected' : ''}`}
      onClick={() => onSelect(task.id)}
    >
      <input
        type="checkbox"
        className="task-checkbox"
        checked={task.done}
        onChange={(e) => { e.stopPropagation(); onToggle(task.id) }}
      />
      <span className="task-name">{task.name}</span>
      <span className="task-pomodoros">{'🍅'.repeat(task.pomodoros)}</span>
      <button
        className="task-delete"
        onClick={(e) => { e.stopPropagation(); onDelete(task.id) }}
        title="删除任务"
      >
        ×
      </button>
    </div>
  )
}
```

---

### Task 6: TaskList Component

**Files:**
- Create: `pomodoro-app/src/components/TaskList.jsx`
- Create: `pomodoro-app/src/components/TaskList.css`

- [ ] **Step 1: Create TaskList.jsx**

```jsx
import { useState } from 'react'
import TaskItem from './TaskItem'
import './TaskList.css'

export default function TaskList({ tasks, selectedTaskId, onAddTask, onDeleteTask, onToggleTask, onSelectTask }) {
  const [input, setInput] = useState('')

  const handleSubmit = (e) => {
    e.preventDefault()
    if (!input.trim()) return
    onAddTask(input)
    setInput('')
  }

  const activeTasks = tasks.filter((t) => !t.done)
  const doneTasks = tasks.filter((t) => t.done)

  return (
    <div className="tasklist">
      <h2 className="tasklist-title">任务清单</h2>

      <form className="tasklist-input-row" onSubmit={handleSubmit}>
        <input
          className="tasklist-input"
          type="text"
          placeholder="添加新任务..."
          value={input}
          onChange={(e) => setInput(e.target.value)}
        />
        <button className="tasklist-add-btn" type="submit" disabled={!input.trim()}>
          添加
        </button>
      </form>

      {tasks.length === 0 && (
        <div className="tasklist-empty">
          添加你的第一个任务 ✏️
        </div>
      )}

      {activeTasks.length > 0 && (
        <div className="tasklist-section">
          {activeTasks.map((task) => (
            <TaskItem
              key={task.id}
              task={task}
              isSelected={task.id === selectedTaskId}
              onToggle={onToggleTask}
              onDelete={onDeleteTask}
              onSelect={onSelectTask}
            />
          ))}
        </div>
      )}

      {doneTasks.length > 0 && (
        <div className="tasklist-section">
          <div className="tasklist-section-label">已完成</div>
          {doneTasks.map((task) => (
            <TaskItem
              key={task.id}
              task={task}
              isSelected={false}
              onToggle={onToggleTask}
              onDelete={onDeleteTask}
              onSelect={onSelectTask}
            />
          ))}
        </div>
      )}
    </div>
  )
}
```

- [ ] **Step 2: Create TaskList.css**

```css
.tasklist {
  display: flex;
  flex-direction: column;
  gap: 8px;
  padding: 20px;
  border-left: 1px solid #eee;
  height: 100%;
  overflow-y: auto;
}

.tasklist-title {
  font-size: 16px;
  font-weight: 600;
  color: #333;
  margin: 0 0 8px 0;
}

.tasklist-input-row {
  display: flex;
  gap: 8px;
}

.tasklist-input {
  flex: 1;
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 14px;
  outline: none;
  transition: border-color 0.2s;
}

.tasklist-input:focus {
  border-color: #e74c3c;
}

.tasklist-add-btn {
  padding: 8px 16px;
  background: #e74c3c;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 14px;
  cursor: pointer;
  transition: background 0.2s;
}

.tasklist-add-btn:disabled {
  background: #ddd;
  cursor: not-allowed;
}

.tasklist-add-btn:hover:not(:disabled) {
  background: #c0392b;
}

.tasklist-empty {
  text-align: center;
  color: #bbb;
  font-size: 14px;
  padding: 40px 0;
}

.tasklist-section {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.tasklist-section-label {
  font-size: 12px;
  color: #aaa;
  padding: 8px 4px 4px;
  text-transform: uppercase;
  letter-spacing: 1px;
}

/* TaskItem styles (in TaskList.css for simplicity) */
.task-item {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px 8px;
  border-radius: 6px;
  cursor: pointer;
  transition: background 0.15s;
}

.task-item:hover {
  background: #f9f9f9;
}

.task-item--selected {
  background: #fef0ef;
  outline: 1px solid #f5c6c2;
}

.task-item--done .task-name {
  text-decoration: line-through;
  color: #bbb;
}

.task-checkbox {
  width: 16px;
  height: 16px;
  cursor: pointer;
  accent-color: #e74c3c;
  flex-shrink: 0;
}

.task-name {
  flex: 1;
  font-size: 14px;
  color: #333;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.task-pomodoros {
  font-size: 12px;
  flex-shrink: 0;
}

.task-delete {
  border: none;
  background: none;
  color: #ccc;
  font-size: 18px;
  cursor: pointer;
  padding: 0 4px;
  line-height: 1;
  flex-shrink: 0;
  opacity: 0;
  transition: opacity 0.15s, color 0.15s;
}

.task-item:hover .task-delete {
  opacity: 1;
}

.task-delete:hover {
  color: #e74c3c;
}
```

---

### Task 7: App Root Component + Global Styles

**Files:**
- Create: `pomodoro-app/src/App.jsx`
- Create: `pomodoro-app/src/App.css`

- [ ] **Step 1: Create App.jsx**

```jsx
import { useEffect, useCallback, useRef } from 'react'
import useTimer from './hooks/useTimer'
import useTasks from './hooks/useTasks'
import Timer from './components/Timer'
import TaskList from './components/TaskList'

export default function App() {
  const timer = useTimer()
  const tasks = useTasks()

  // When focus session finishes, increment the selected task's pomodoro count
  const hasIncremented = useRef(false)
  useEffect(() => {
    if (timer.state === 'finished' && timer.mode === 'focus' && !hasIncremented.current) {
      tasks.incrementPomodoro(tasks.selectedTaskId)
      hasIncremented.current = true
    }
    if (timer.state !== 'finished') {
      hasIncremented.current = false
    }
  }, [timer.state, timer.mode, tasks])

  const handleSkip = useCallback(() => {
    timer.skip()
  }, [timer])

  return (
    <div className="app">
      <div className="app-main">
        <Timer
          mode={timer.mode}
          state={timer.state}
          timeLeft={timer.timeLeft}
          sessionCount={timer.sessionCount}
          progress={timer.progress}
          onStart={timer.start}
          onPause={timer.pause}
          onReset={timer.reset}
          onSwitchMode={timer.switchMode}
          onComplete={handleSkip}
        />
      </div>
      <div className="app-sidebar">
        <TaskList
          tasks={tasks.tasks}
          selectedTaskId={tasks.selectedTaskId}
          onAddTask={tasks.addTask}
          onDeleteTask={tasks.deleteTask}
          onToggleTask={tasks.toggleTask}
          onSelectTask={tasks.selectTask}
        />
      </div>
    </div>
  )
}
```

- [ ] **Step 2: Create App.css**

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html, body, #root {
  height: 100%;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  background: #fff;
  color: #333;
  -webkit-font-smoothing: antialiased;
}

.app {
  display: flex;
  height: 100vh;
}

.app-main {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
}

.app-sidebar {
  width: 280px;
  flex-shrink: 0;
  background: #fafafa;
}

/* Scrollbar */
::-webkit-scrollbar {
  width: 6px;
}

::-webkit-scrollbar-track {
  background: transparent;
}

::-webkit-scrollbar-thumb {
  background: #ddd;
  border-radius: 3px;
}

::-webkit-scrollbar-thumb:hover {
  background: #ccc;
}
```

---

### Task 8: Verify App Runs End-to-End

- [ ] **Step 1: Run dev server**

Run: `cd pomodoro-app && npx vite --port 5173`
Expected: Electron window opens showing the Pomodoro timer with:
  - Mode tabs (专注/短休息/长休息)
  - Progress ring + digital timer showing 25:00
  - Start button
  - Right sidebar with task list input
  - "添加你的第一个任务" empty state

- [ ] **Step 2: Test timer functionality**
  - Click "开始" → timer counts down, button changes to "暂停"
  - Click "暂停" → timer pauses, buttons show "继续" and "重置"
  - Click "继续" → timer resumes
  - Click "重置" → timer goes back to 25:00
  - Switch mode tab → timer resets to that mode's duration

- [ ] **Step 3: Test task functionality**
  - Type a task name, click "添加" → task appears in the list
  - Click checkbox → task moves to "已完成" section with strikethrough
  - Hover task → delete button (×) appears
  - Click × → task is deleted
  - Select a task → it gets highlighted

- [ ] **Step 4: Test timer-task integration**
  - Select a task, start timer, let it reach 0
  - Verify task's 🍅 count increased by 1
  - Timer auto-switches to break mode
