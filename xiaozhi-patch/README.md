# XiaoZhi for Cardputer ADV: all MCP tools open + microSD read/write

Build recipe used by `.github/workflows/build-xiaozhi-sd.yml`.

## What it changes on top of upstream xiaozhi-esp32 v2.6.0

1. `main/mcp_server.cc` — the 7 tools registered with `AddUserOnlyTool()` inside
   `McpServer::AddUserOnlyTools()` are rewritten to `AddTool()`, so the model can
   see and call them too (reboot / upgrade_firmware / screen.snapshot /
   screen.preview_image / screen.get_info / get_system_info / assets.set_download_url).
   Applied by `patch_mcp.py`.
2. `main/boards/m5stack/cardputer-adv/m5stack_cardputer_adv.cc` — adds a microSD
   section: SPI2 host, CS=G12, MOSI=G14, CLK=G40, MISO=G39 (official Cardputer-Adv
   pinmap), mounted lazily on first tool call, plus 7 model-visible tools:
   `self.sdcard.info|list|read|write|mkdir|delete|move`.

## Pinmap note

The LCD sits on SPI3 (MOSI 35 / SCLK 36 / CS 37), the microSD slot has its own
SPI pins (14/40/39, CS 12), so the two buses never conflict.

## Artifacts

`build/merged-binary.bin` from `python scripts/build.py m5stack-cardputer-adv`,
flash at 0x0.
