# msvc-crash-trace

Runs a command on a Windows runner. If it fails (non-zero exit code), it is run again under `cdb`
and the stack is printed to the log: the faulting stack for crashes (access violation, `__fastfail`,
stack overflow, `abort`), the call stack of the exit for processes that end themselves. After the
stack come the last error code and the last 64 handle opens/closes with their stacks (handle
tracing is on during the re-run), e.g. to find who closed a handle that was still in use. The exit
code of the first run is passed through unchanged.

```yaml
- name: Run Tests
  uses: motis-project/msvc-crash-trace@v1
  with:
    run: .\build\osr-test.exe
```

Optional `commands`: extra `cdb` commands run at the stop, right after the stack, e.g.
`commands: .frame 0x12; dx -r1 *this` to print the members of the object in frame 0x12 (no single
quotes inside).

Function names and source lines need PDBs next to the binaries (Debug builds; for Release
`/Zi` + `/DEBUG`).
