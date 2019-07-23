





To run in bash:

`node --inspect index.js`

`node --inspect-brk index.js`

Url in chrome instead of the messy link (or In the inspector there is a new button near inspect/mobile mode)

`about:inspect`

blackbox function - you won't step in again there, also in stack trace it looks like blackbox

debug a process without flags, this command add the --inspect flag retroactively

```node
process._debugProcess(pid)
```
# Tracing

`node --trace-events-enabled index.js`
`about:tracing`