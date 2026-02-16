# Debugging a PSX Decomp Project in PCSX-Redux via WSL + VS Code

This guide explains how to:

- Run the **retail disc** in PCSX-Redux  
- Attach **GDB from WSL**
- Use your **matching ELF with debug info**
- Set breakpoints and step through decompiled C

This assumes:
- Windows host
- WSL (Ubuntu or similar)
- VS Code
- A Splat-based PSX decomp project
- A matching build

---

# Windows Setup

## 1. Enable the Redux GDB Server

In **PCSX-Redux**:

1. Open **Settings → Emulation**
2. Enable the **GDB server**
3. Leave it on the default port (usually `3333`)

---

## 2. Make Port 3333 Reachable From WSL

Open **Admin PowerShell** and run:

```powershell
netsh interface portproxy add v4tov4 listenaddress=0.0.0.0 listenport=3333 connectaddress=127.0.0.1 connectport=3333
netsh advfirewall firewall add rule name="PCSX-Redux GDB 3333" dir=in action=allow protocol=TCP localport=3333
```

This forwards Windows localhost:3333 to a port WSL can reach.

---

# WSL Setup

## 1. Install Required Packages

```bash
sudo apt update
sudo apt install -y gdb-multiarch netcat-openbsd
```

---

## 2. Verify Connectivity to Windows Host

Get Windows host IP:

```bash
WIN_HOST=$(grep -m1 nameserver /etc/resolv.conf | awk '{print $2}')
echo $WIN_HOST
```

Test the port:

```bash
nc -vz $WIN_HOST 3333
```

You should see:

```
Connection to <ip> 3333 port [tcp/*] succeeded!
```

---

# VS Code Setup

## Required Extensions (Install in WSL)

On Windows:
- Install **WSL Extension**
- Install **C/C++ (ms-vscode.cpptools)**

Then:
- Open your project in WSL (`code .` from WSL)
- Install the C/C++ extension inside the WSL environment

---

# Splat Configuration (Critical)

Your final ELF must preserve debug sections.

In your `config/slps_023.64.yaml`:

```yaml
options:
  ld_sections_allowlist:
    - .debug_line
    - .debug_info
    - .debug_abbrev
    - .debug_aranges
    - .debug_str
    - .debug_ranges
    - .debug_loc
    - .debug_frame
    - .debug_line_str
    - .debug_rnglists
    - .debug_loclists
    - .symtab
    - .strtab
    - .shstrtab
```

⚠️ Do NOT disable `ld_discard_section` globally unless you want your binary to stop matching.

Rebuild:

```bash
python3 -m splat split config/slps_023.64.yaml
make clean-check
```

Verify debug sections exist:

```bash
readelf -S build/out/extracted/prog/slps_023.64.elf | grep debug
```

You should see `.debug_*` sections.

---

# VS Code launch.json

Create `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "PCSX-Redux",
      "type": "cppdbg",
      "request": "launch",
      "MIMode": "gdb",

      "miDebuggerPath": "/usr/bin/gdb-multiarch",
      "miDebuggerServerAddress": "172.28.64.1:3333",

      "program": "${workspaceFolder}/build/out/extracted/prog/slps_023.64.elf",
      "cwd": "${workspaceFolder}",

      "setupCommands": [
        { "text": "set pagination off", "ignoreFailures": true },
        { "text": "set endian little", "ignoreFailures": true },
        { "text": "set architecture mips:3000", "ignoreFailures": true },
        { "text": "set architecture mips", "ignoreFailures": true },
        { "text": "set disassemble-next-line on", "ignoreFailures": true }
      ]
    }
  ]
}
```

Replace the IP with your actual Windows host IP.

---

# Debugging Workflow

1. Start PCSX-Redux
2. Load the retail disc
3. Make sure GDB server is enabled
4. In VS Code, press **F5**
5. Set breakpoints in C files
6. Use Function Breakpoints if line breakpoints are unreliable under `-O2`

---

# Useful GDB Commands in VS Code Debug Console

Prefix with `-exec`:

```
-exec bt
-exec info args
-exec info locals
-exec p g_CdVolume
-exec x/16wx 0x80092AA8
```

---

# Common Issues

## Breakpoints Are Grey
- ELF missing `.debug_*` sections
- Wrong Windows host IP
- Architecture not set to `mips:3000`

## "No debugging symbols found"
Your linker script is discarding debug sections.

Fix `ld_sections_allowlist`.

## Only Registers Visible
This is expected with:
- `-O2`
- Old PSYQ-style toolchain
- maspsx not preserving variable debug

Line stepping and function names will still work.

---

# What This Setup Gives You

✔ Source-level breakpoints  
✔ Backtraces with file:line  
✔ Symbol resolution  
✔ Ability to debug the retail disc without rebuilding it 