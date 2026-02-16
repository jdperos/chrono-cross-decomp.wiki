launch.json
```
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "PCSX-Redux",
      "type": "cppdbg",
      "request": "launch",
      "MIMode": "gdb",
    
      "miDebuggerPath": "/usr/bin/gdb-multiarch",
      "miDebuggerServerAddress": "172.25.0.1:3333",
    
      "program": "${workspaceFolder}/build/out/extracted/prog/slps_023.64.elf",

      "cwd": "${workspaceFolder}",
    
      "setupCommands": [
        { "text": "set pagination off", "ignoreFailures": true },
    
        { "text": "set endian little", "ignoreFailures": true },
        { "text": "set architecture mips:3000", "ignoreFailures": true },
        { "text": "set architecture mips", "ignoreFailures": true },
    
        { "text": "set disassemble-next-line on", "ignoreFailures": true },
    
        { "text": "symbol-file ${workspaceFolder}/build/out/extracted/prog/slps_023.64.elf", "ignoreFailures": false }
      ]
    }
  ],
  "inputs": [
    {
      "id": "winHost",
      "type": "command",
      "command": "workbench.action.terminal.sendSequence",
      "args": { "text": "" }
    }
  ]
}
```