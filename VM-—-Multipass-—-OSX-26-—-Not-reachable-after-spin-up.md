# VM — Multipass — OSX 26 — Not reachable after spin up

### Update
- Don't forget to add e.g. your browser and multipass to connect to also to application installed with mlox on VMs.
- Don't forget your local firewall settings.


Summary
- Multipass VM starts but is not reachable from the host (Terminal / VS Code) on macOS "OSX 26" due to macOS privacy blocking local network access for the app you used to launch/communicate with the VM.

Symptoms
- Multipass instance appears as running (multipass list) but attempts to shell/ssh and even ping fail or hang.
- VS Code Remote / Remote - SSH cannot connect to the instance.
- ping from host to the VM IP times out (or no route to host).
- No obvious errors from Multipass logs indicating networking failure on the multipass side.

Environment
- Host OS: OSX 26
- VM manager: Multipass
- Apps used to access VM: Terminal.app, iTerm, or VS Code (Remote extensions)
- Multipass version: (fill in if known)
- Network: default Multipass networking

Steps to reproduce
1. Launch a new instance: `multipass launch --name test-vm`
2. Confirm it's running: `multipass list`
3. Try to connect: `multipass shell test-vm` or use VS Code Remote to connect
4. Connection fails / times out

Root cause
- On macOS (OSX 26), system privacy settings can block an app (Terminal, iTerm, or VS Code) from communicating with local network devices. When the terminal/editor doesn't have permission to "Find and communicate with local devices," it cannot reach Multipass-hosted VMs on the host's local network interface.

Solution / Workaround
1. Open System Settings on macOS.
2. Go to Privacy (or Privacy & Security) → Local Network.
3. Find and enable the app you use to access the VM:
   - Terminal.app (if using the macOS Terminal)
   - iTerm (if using iTerm)
   - Visual Studio Code (if connecting from VS Code)
4. After toggling the permission, restart the app (quit and re-open Terminal/iTerm/VS Code).
5. (If needed) Restart the Multipass instance:
   - `multipass stop <instance-name>`
   - `multipass start <instance-name>`
6. Re-attempt connection: `multipass shell <instance-name>` or connect from VS Code.

Verification
- `multipass shell <instance-name>` successfully opens a shell in the VM.
- `ping <vm-ip>` from host returns responses.
- VS Code Remote connects successfully and opens a workspace inside the VM.

Notes
- If you use multiple terminals/editors, ensure each one has Local Network permission as needed.
- On first toggle, macOS may prompt you; enabling the permission and restarting the app is required.
- If issues persist after granting permission and restarting, try restarting the multipass service or the host as a last resort.
- Consider documenting which terminal/editor you use so other team members know which app to enable.

Related
- (link to any internal issue, CI run, or discussion that tracked this problem)

Date: 2025-11-23
Author: @nicococo
Status: fixed