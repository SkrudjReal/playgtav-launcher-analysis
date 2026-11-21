# PlayGTAV.exe behavior report

## What happens when the launcher starts?

The original x64 entry point is at `0x140210266` with an image base of `0x140000000`. A protected loader reconstructs the native code section and transfers control into the application. Two recoveries produced identical bytes for that section. A fresh run from the original entry point reached a request to exit with status zero after 720 modeled API calls across 66 distinct API names. [Startup verification](evidence/PlayGTAV-full-start-verification.json)

### Approximate pseudocode

The names below describe observed behavior. This reconstruction combines a normal startup trace with separate message-handling tests. The operating-system calls and error paths have been abbreviated.

```text
arguments = parse_windows_arguments(launcher_command_line)
language = read_ini("socialclub_emu.ini", section="Settings", key="Language")
if language is missing or language is outside the accepted set:
    language = "en-US"

command = join_with_spaces(arguments)
command += " -nobattleye -scOfflineOnly -rglLanguage=" + language
child = request_process_creation("GTA5_Enhanced.exe", command)
pipe = open_duplex_message_pipe(R"(\\.\pipe\GTAVLauncher_Pipe)")

while wait_for_child(child, timeout_ms=100) returns TIMEOUT:
    if a complete recognized initialization request is available:
        reply_to_client(pipe, "TINI:launcher:" + request_suffix)

close(pipe, child.process_handle, child.thread_handle)
exit(0)
```

### Configuration and process creation

The launcher opens an existing INI file for reading. The accepted language values are `en-US`, `es-ES`, `fr-FR`, `de-DE`, `it-IT`, `ja-JP`, `ru-RU`, `pt-PT`, `pl-PL`, `ko-KR`, `zh-CHT`, `zh-CN` and `es-MX`. Matching is case-sensitive. A missing entry, an unknown value and a language placed in the wrong section all produced the English fallback in the tested cases. [Language tests](evidence/PlayGTAV-language-whitelist-tests.json)

The executable name is supplied separately to Windows through the application-name parameter of `CreateProcessW`. The launcher retains user switches and appends its own. A supplied online or language switch can therefore coexist with a conflicting one. Setting `Offline=false` retained the offline switch in the tested configuration. Rejoining tokens also stripped the quotation marks around a two-word argument. How the real game resolves duplicate switches was outside the experiment. [Startup matrix](evidence/PlayGTAV-startup-matrix.json)

### Local communication and shutdown

The pipe uses nonblocking message mode. An ordinary initialization message begins with `INIT:`. For example, the body `INIT:game` elicited `TINI:launcher:game`. The message length is encoded as a four-byte little-endian integer. Unknown test messages returned to polling. A length-validation defect was observed when a read delivered fewer bytes than the header declared. Its impact on a real Windows process remains undetermined. After the simulated child exited, the launcher closed the handles and requested `FatalExit(0)`. [Control-run API trace](evidence/PlayGTAV-full-start-trace.json)

## Why does this file request executable memory?

A passive observer recorded ten direct system calls. On the Windows build whose ntdll was used for this analysis, all ten resolved to `NtProtectVirtualMemory`. They targeted five ranges in the launcher's own image. Two ranges were requested as writable/executable and later readable/executable. That sequence is consistent with unpacking. The observer recorded requested effects. The emulator did not forward them to the host kernel. The API trace still matched the control run. [Direct system-call evidence](evidence/PlayGTAV-raw-service-trace.json)

The protection layer contains two bytecode interpreters. All 256 opcode entries were classified using bounded checks. Of those, 178 appeared in one whole-run trace. After accounting for relocation, 254 handlers had matching instruction sequences between the interpreters. Two tail transfers had different destinations. These counts describe the interpreter and a traced path. They do not measure the percentage of application behavior recovered. [Instruction classification](evidence/PlayGTAV-vm-isa.json) · [Coverage](evidence/PlayGTAV-full-opcode-coverage.json)

## Security assessment and limits

The traced behavior is consistent with an offline launcher. The file is unsigned and the observations do not establish that it is safe. Child process creation, kernel responses, timing and pipe clients were modeled. Some unavailable DLLs selected fallback branches. The real game, adjacent DLLs, mods, alternate environments and unvisited paths could behave differently. The distribution link in the README records provider-supplied provenance. The SHA-256 identifies the exact bytes analyzed.

The evidence directory contains unpacked, machine-readable results from several stages. Earlier experiments can end at a model limit. Use the startup verification and raw service trace linked above for the completed control path.
