# KeyLogger-in-C
A keylogger built from C for Linux. It reads raw keyboard events from /dev/input and sends buffered keystrokes to a Discord webhook using libcurl and cJSON. Includes safe 64-byte buffering, auto-flush on Enter, backspace handling, cycling message limits, and env-based webhook config. Educational tool for low-level input and HTTP API work in pure C.
