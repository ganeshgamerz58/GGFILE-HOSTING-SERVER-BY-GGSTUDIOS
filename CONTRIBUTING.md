# Contributing to GGShare

Thank you for taking the time to improve GGShare.

## Before proposing a change

- Search existing issues to avoid duplicates.
- Keep changes focused and explain the problem they solve.
- Do not commit passwords, tunnel tokens, private URLs, or personal files.
- Preserve compatibility with the current build process unless the change intentionally updates it.

## Testing

For changes affecting the Windows application:

1. Run `Build.bat` on a supported Windows machine.
2. Install and launch the generated installer in a test environment.
3. Check startup, tray controls, server start/stop, and uninstall behavior where relevant.

For server or web-interface changes:

1. Start the server with a test folder and test passwords.
2. Verify browsing and downloading.
3. Test authentication and administrator-only actions.
4. Test media playback if media handling changed.
5. Check that paths outside the configured shared folders cannot be accessed.

Document which tests you ran and which platforms you verified.

## Bug reports

Use the bug report issue template. Include the operating system, Node.js version, steps to reproduce, expected behavior, actual behavior, and relevant redacted logs. Never include passwords or tunnel tokens.
