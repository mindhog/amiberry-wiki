# IPC Socket Support

Amiberry supports cross-platform Inter-Process Communication (IPC) via Unix domain sockets. This allows external applications to control a running Amiberry instance on Linux, macOS, and FreeBSD.

> **Note:** For Linux-only D-Bus support, see [D-Bus Support](DBUS-support).

## Enabling Support

IPC Socket support is enabled at build time with the `USE_IPC_SOCKET` CMake option:

```bash
cmake -DUSE_IPC_SOCKET=ON ..
```

This works on all Unix-like platforms (Linux, macOS, FreeBSD).

## Socket Path

The socket is created at:
- **Linux**: `$XDG_RUNTIME_DIR/amiberry.sock` (falls back to `/tmp/amiberry.sock`)
- **macOS/FreeBSD**: `/tmp/amiberry.sock`

### Multiple Instances

If you run multiple Amiberry instances, each will use a different socket:
- First instance: `amiberry.sock`
- Second instance: `amiberry_1.sock`
- Third instance: `amiberry_2.sock`
- ...and so on (up to 10 instances)

### Stale Socket Cleanup

If Amiberry crashes or is killed without proper cleanup, a stale socket file may remain. On the next startup, Amiberry automatically detects and removes stale sockets by checking if any process is actually listening.

## Protocol

The IPC protocol is text-based and simple:

**Request format:**
```
COMMAND\tARG1\tARG2\n
```

**Response format:**
```
OK\tRESULT1\tRESULT2\n
ERROR\tMESSAGE\n
```

Commands and arguments are separated by tabs (`\t`), and each message ends with a newline (`\n`).

## Supported Commands

### Basic Control
| Command | Arguments | Description |
|---------|-----------|-------------|
| `QUIT` | - | Exit Amiberry |
| `PAUSE` | - | Pause emulation |
| `RESUME` | - | Resume emulation |
| `RESET` | `[HARD\|SOFT]` | Reset emulation (default: SOFT) |

### State Management
| Command | Arguments | Description |
|---------|-----------|-------------|
| `SAVESTATE` | `<state_file>` `<config_file>` | Save state and config |
| `LOADSTATE` | `<state_file>` | Load a savestate |
| `SCREENSHOT` | `<filename>` | Take a screenshot |

### Configuration
| Command | Arguments | Description |
|---------|-----------|-------------|
| `LOAD_CONFIG` | `<config_path>` | Load a .uae config file |
| `GET_CONFIG` | `<option>` | Get a config value |
| `SET_CONFIG` | `<option>` `<value>` | Set a config value |

### Media Control
| Command | Arguments | Description |
|---------|-----------|-------------|
| `INSERTFLOPPY` | `<path>` `<drive>` | Insert floppy (drive: 0-3) |
| `INSERTCD` | `<path>` | Insert CD image |
| `DISKSWAP` | `<disk_num>` `<drive_num>` | Swap disk from swapper list |
| `QUERYDISKSWAP` | `<drive_num>` | Query disk in drive |

### Status
| Command | Arguments | Description |
|---------|-----------|-------------|
| `GET_STATUS` | - | Get emulation status |

### Advanced
| Command | Arguments | Description |
|---------|-----------|-------------|
| `SEND_KEY` | `<keycode>` `<state>` | Send key (state: 0=up, 1=down) |
| `READ_MEM` | `<address>` `<width>` | Read memory (width: 1, 2, or 4) |
| `WRITE_MEM` | `<address>` `<width>` `<value>` | Write memory |

## GET_CONFIG / SET_CONFIG Options

### Readable Options (GET_CONFIG)
| Option | Description |
|--------|-------------|
| `chipmem_size` | Chip RAM size in bytes |
| `fastmem_size` | Fast RAM size in bytes |
| `bogomem_size` | Slow RAM size in bytes |
| `z3fastmem_size` | Zorro III Fast RAM size |
| `cpu_model` | CPU model (68000, 68010, etc.) |
| `cpu_speed` | CPU speed setting |
| `cpu_compatible` | CPU compatibility mode (true/false) |
| `cpu_24bit_addressing` | 24-bit addressing mode (true/false) |
| `chipset` | Chipset mask value |
| `ntsc` | NTSC mode (true/false) |
| `floppy_speed` | Floppy drive speed |
| `nr_floppies` | Number of floppy drives |
| `gfx_width` | Display width |
| `gfx_height` | Display height |
| `gfx_fullscreen` | Fullscreen mode (true/false) |
| `sound_output` | Sound output mode |
| `sound_stereo` | Stereo mode |
| `joyport0` | Joystick port 0 ID |
| `joyport1` | Joystick port 1 ID |
| `description` | Configuration description |

### Writable Options (SET_CONFIG)
| Option | Description |
|--------|-------------|
| `floppy_speed` | Floppy drive speed (0=turbo, 100=normal) |
| `cpu_speed` | CPU speed setting |
| `turbo_emulation` | Turbo mode (true/false or 1/0) |
| `gfx_fullscreen` | Fullscreen mode (true/false or 1/0) |
| `sound_output` | Sound output mode (0-3) |
| `sound_stereo` | Stereo mode |
| `sound_volume` | Master volume |
| `ntsc` | NTSC mode (true/false or 1/0) |

## Example Usage

### Using netcat

```bash
# Pause emulation
echo "PAUSE" | nc -U /tmp/amiberry.sock

# Resume emulation
echo "RESUME" | nc -U /tmp/amiberry.sock

# Hard reset
echo -e "RESET\tHARD" | nc -U /tmp/amiberry.sock

# Get status
echo "GET_STATUS" | nc -U /tmp/amiberry.sock

# Get chip RAM size
echo -e "GET_CONFIG\tchipmem_size" | nc -U /tmp/amiberry.sock

# Set floppy speed to turbo
echo -e "SET_CONFIG\tfloppy_speed\t0" | nc -U /tmp/amiberry.sock

# Insert floppy in DF0
echo -e "INSERTFLOPPY\t/path/to/disk.adf\t0" | nc -U /tmp/amiberry.sock

# Take screenshot
echo -e "SCREENSHOT\t/tmp/screenshot.png" | nc -U /tmp/amiberry.sock

# Load a savestate
echo -e "LOADSTATE\t/path/to/save.uss" | nc -U /tmp/amiberry.sock
```

### Using the Test Client

Amiberry includes a Python test client in `tools/ipc_client.py`:

```bash
# Interactive mode
python tools/ipc_client.py

# Single command mode
python tools/ipc_client.py PAUSE
python tools/ipc_client.py GET_STATUS
python tools/ipc_client.py SET_CONFIG floppy_speed 0
python tools/ipc_client.py INSERTFLOPPY /path/to/disk.adf 0
```

### Using Python

```python
import socket

def send_command(command, *args):
    sock_path = "/tmp/amiberry.sock"
    message = "\t".join([command] + list(args)) + "\n"

    with socket.socket(socket.AF_UNIX, socket.SOCK_STREAM) as sock:
        sock.connect(sock_path)
        sock.sendall(message.encode())
        response = sock.recv(4096).decode().strip()

    parts = response.split("\t")
    success = parts[0] == "OK"
    data = parts[1:] if len(parts) > 1 else []
    return success, data

# Examples
send_command("PAUSE")
send_command("RESUME")
send_command("GET_STATUS")
send_command("SET_CONFIG", "floppy_speed", "0")
send_command("INSERTFLOPPY", "/path/to/disk.adf", "0")
```

## MCP Server Integration

The [Amiberry MCP Server](https://github.com/midwan/amiberry-mcp-server) provides runtime control tools that use this IPC interface. This enables Claude AI to control a running Amiberry instance.

Available MCP tools:
- `pause_emulation`, `resume_emulation`, `reset_emulation`
- `runtime_screenshot`, `runtime_save_state`, `runtime_load_state`
- `runtime_insert_floppy`, `runtime_insert_cd`
- `get_runtime_status`, `runtime_get_config`, `runtime_set_config`
- `check_ipc_connection`

The MCP server also provides HTTP endpoints under `/runtime/` for integration with automation tools like Siri Shortcuts, Home Assistant, etc.

## Response Examples

### GET_STATUS Response
```
OK	Paused=false	Config=A500	Floppy0=/path/to/disk1.adf	Floppy1=/path/to/disk2.adf
```

### GET_CONFIG Response
```
OK	2097152
```

### Error Response
```
ERROR	Unknown option: invalid_option
```

## Implementation Details

The IPC socket implementation is in:
- `src/osdep/amiberry_ipc.h` - Interface definitions
- `src/osdep/amiberry_ipc_socket.cpp` - Socket implementation

The socket is created during Amiberry initialization (via `IPCSetup()`) and polled in the main event loop (via `IPCHandle()`). Each client connection is handled synchronously with a short timeout to avoid blocking the emulation.

## Comparison: IPC Socket vs D-Bus

| Feature | IPC Socket | D-Bus |
|---------|------------|-------|
| **Platforms** | Linux, macOS, FreeBSD | Linux only |
| **Dependencies** | None | libdbus |
| **Protocol** | Simple text | D-Bus wire protocol |
| **Discovery** | Fixed socket path | D-Bus service name |
| **Use case** | Cross-platform, automation | Linux desktop integration |

Both options support the same set of commands. Choose based on your platform and integration needs.
