# Todo — lsp-pi improvements

## Задачи

- [x] Проверка LSP-серверов при старте сессии (startup health check)
  - [x] Написать health check: при session_start проверять все LSP_SERVERS которые нужны для текущего проекта
  - [x] Если бинарник не найден (spawn returns undefined) — показать warning notification с инструкцией
  - [x] Если сервер не инициализируется — показать error с причиной
  - [x] Добавлен public метод `explainNoLsp()` в LSPManager (был private)
  - [x] Интегрирован health check в session_start hook (lsp.ts)
  - [x] Удалён старый private explainNoLsp (duplicate)
- [x] Авто-ретрай с прогресс-баром при таймауте
  - [x] В lsp-tool.ts: при "Timeout" результате сделать авто-ретрай (sleep 30s → повторить)
  - [x] Показать промежуточный статус через onUpdate callback
  - [x] Протестировано через tmux + test-pi (Cron.tsx: первый вызов timeout → авто-ретрай → No diagnostics)
- [x] Улучшить explainNoLsp() — более точные сообщения
  - [x] Для TypeScript: конкретное сообщение с path к project root
  - [x] Для Python: инструкция по установке pyright-langserver
  - [x] Для Kotlin: детализация project root поиска
  - [x] Для Dart: dart binary not found + инструкция по установке Flutter/Dart SDK
  - [x] Для Go: gopls not found + инструкция по установке
  - [x] Протестировано через tmux + pi (Cron.tsx clean, dummy.py/dummy.tsx/dummy.kt — корректные сообщения)

---

## Подробности

### Проверка LSP-серверов при старте сессии (startup health check)
**Файл**: `lsp/lsp.ts`
**Контекст**: `session_start` хук

В `session_start` уже есть WARMUP_MAP логика, но она не проверяет результат и не информирует пользователя.

**Что делать:**
- После `getClientsForFile` проверить `clients.length === 0`
- Если сервер не найден — показать `ctx.ui.notify()` с инструкцией
- Проверять не только по WARMUP_MAP, но и по реальным файлам в проекте

### Авто-ретрай с прогресс-баром при таймауте
**Файл**: `lsp/lsp-tool.ts`
**Контекст**: `execute` → `case "diagnostics"`

Теперь при таймауте возвращается: `"Timeout: LSP server did not respond. Try again."`

Нужно:
1. Если результат — timeout — показать `onUpdate({ content: [{ type: "text", text: "Warming up LSP server..." }] })`
2. Подождать 30s (sleep)
3. Повторить запрос
4. Вернуть результат

### Улучшить explainNoLsp() — более точные сообщения
**Файл**: `lsp/lsp-core.ts`
**Функция**: `explainNoLsp()`

Текущее сообщение: `No LSP for .tsx`

Нужно добавить конкретные инструкции:
```ts
if (ext === ".ts" || ext === ".tsx") {
  const cmd = which("typescript-language-server");
  if (!cmd) return "typescript-language-server not found. Install: npm install -g typescript-language-server";
  const root = findRoot(absPath, this.cwd, ["package.json", "tsconfig.json", "jsconfig.json"]);
  if (!root) return "No TypeScript project root (package.json, tsconfig.json) detected under cwd";
  return "TypeScript LSP failed to initialize";
}
```
