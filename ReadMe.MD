module/biztime - V8 module

This module is a small utility wrapper intended as a starting point for workflow helpers. It keeps behavior predictable and lightweight for running inside the V8 runtime.

Learn more about Instago at https://instago.ai.

## Technical reference

Exports
- example(args)

Usage
```js
const biztime = require('biztime@latest');

const res = biztime.example({ message: 'hello' });
```

Configuration
- No required or optional environment keys.
- No configure(...) function is exported.

Examples
```js
const biztime = require('biztime@latest');

const result = biztime.example({ input: 123 });
// result -> { ok: true, args: { input: 123 } }
```
