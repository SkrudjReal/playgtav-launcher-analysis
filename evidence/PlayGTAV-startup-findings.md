# Startup branch evidence

Six synthetic main-entry replays were captured in PlayGTAV-startup-matrix.json and asserted by test-startup-matrix.py.

The launcher parses the WinMain argument tail with CommandLineToArgvW and rejoins tokens into the child command line. In the tested input `"two words" -scOnlineOnly`, quoting is lost: the output begins `two words -scOnlineOnly`. This may change argument grouping for the child. No child process was created.

User switches are retained and the fixed suffix is appended. Supplying `-rglLanguage=fr-FR` without the INI results in two language switches, the appended one being en-US. Supplying `-scOnlineOnly` still appends -scOfflineOnly. Which duplicate the real game honors was not tested.

[Settings] Language=fr-FR changes the appended language to fr-FR. Unknown xx-YY falls back to en-US. Language=de-DE in [Other] is ignored. Offline=false in [Settings] did not remove -scOfflineOnly. This only proves the supplied cases, not that Offline is never read anywhere.

The baseline is the previously initialized private CRT checkpoint with main replayed at 0x140002150 and a fresh stack. The default replay was previously matched against the full loader-to-main trace. Heap/API/timing models remain synthetic; no conclusion about unvisited branches or absence of malware follows from these tests.

Static reconstruction identifies a 13-element accepted-language array constructed in main around 0x140002652..0x14000286f, compared by length and bytes at 0x140002870..0x1400028b0. All 13 values were confirmed in isolated main-entry replays: en-US, es-ES, fr-FR, de-DE, it-IT, ja-JP, ru-RU, pt-PT, pl-PL, ko-KR, zh-CHT, zh-CN, es-MX. FR-fr, fr-fr and xx-YY fell back to en-US. Thus selection is case-sensitive in these paths. Evidence: PlayGTAV-language-whitelist-tests.json and PlayGTAV-main-native.asm.
