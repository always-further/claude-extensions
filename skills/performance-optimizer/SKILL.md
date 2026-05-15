---
name: performance-optimizer
description: "Profiles code execution, identifies performance bottlenecks, and suggests targeted optimizations for CPU, memory, I/O, and database queries. Analyzes algorithm complexity, detects N+1 queries, finds memory leaks, and recommends caching strategies. Use when asked to optimize performance, make code faster, reduce memory usage, profile an application, fix slow queries, or improve response times. Triggers on 'make this faster', 'slow code', 'profile this', 'reduce memory', 'optimize query', 'performance issues'."
allowed-tools: Read, Grep, Glob, Bash
---

# Performance Optimizer

Identify bottlenecks and optimize code through measurement-driven profiling. Always measure before and after changes — never optimize blind.

## Optimization Workflow

Follow this cycle for every optimization request:

1. **Profile** — Run the appropriate profiler to identify the actual hotspot
2. **Analyze** — Read profiler output to find the top 3 bottlenecks by time/memory
3. **Optimize** — Fix one bottleneck at a time, starting with the highest-impact
4. **Verify** — Re-run the profiler to confirm improvement; revert if no gain
5. **Repeat** — Move to the next bottleneck only after verifying the previous fix

### Validation Checkpoints

- Before optimizing: have profiler output showing the specific hotspot
- After each change: profiler output shows measurable improvement
- If no improvement after a change: revert it immediately
- Final check: run the full benchmark/test suite to catch regressions

## Profiling Commands

### Python

```bash
# CPU profiling — sorted by cumulative time
python -m cProfile -s cumulative script.py

# Line-by-line CPU profiling
pip install line_profiler && kernprof -l -v script.py

# Memory profiling
pip install memory_profiler && python -m memory_profiler script.py

# Live sampling profiler (attach to running process)
pip install py-spy && py-spy top --pid <PID>
```

### JavaScript / Node.js

```bash
# CPU profiling with V8
node --prof app.js && node --prof-process isolate-*.log > profile.txt

# Heap snapshot
node --inspect app.js
# Then open Chrome DevTools > Memory > Take Snapshot

# Quick micro-benchmark
node -e "console.time('op'); for(let i=0;i<1e6;i++){/* code */}; console.timeEnd('op')"
```

### Go

```bash
# CPU profile
go test -cpuprofile cpu.prof -bench .
go tool pprof cpu.prof

# Memory profile
go test -memprofile mem.prof -bench .
go tool pprof -alloc_space mem.prof

# Execution trace
go test -trace trace.out && go tool trace trace.out
```

## Common Bottleneck Patterns

### O(n²) Loop → Hash Map Lookup

```javascript
// Before: O(n²) — nested scan
for (const item of items) {
  for (const other of items) { /* match */ }
}

// After: O(n) — index once, lookup per item
const index = new Map(items.map(i => [i.id, i]));
for (const item of items) {
  const other = index.get(item.otherId);
}
```

### N+1 Queries → Eager Loading

```python
# Before: N+1 — one query per iteration
users = User.objects.all()
for user in users:
    print(user.profile.name)  # Extra query each time

# After: single JOIN
users = User.objects.select_related('profile').all()
```

### Memory Leak → Cleanup

```javascript
// Before: listener never removed
useEffect(() => {
  window.addEventListener('resize', handler);
}, []);

// After: cleanup on unmount
useEffect(() => {
  window.addEventListener('resize', handler);
  return () => window.removeEventListener('resize', handler);
}, []);
```

### Unnecessary Re-renders → Memoization

```javascript
// Before: new object every render triggers child re-render
<Component style={{ color: 'red' }} />

// After: stable reference
const style = useMemo(() => ({ color: 'red' }), []);
<Component style={style} />
```
