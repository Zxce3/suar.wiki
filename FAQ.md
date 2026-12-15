# FAQ

**Is it really one binary?**
Yes. Dashboard, API, worker, agent and installer are all `suar`. The database is a SQLite file it creates.

**How big is it?**
The v0.1.0 binaries are about 6.1 MB (x86_64), 5.5 MB (aarch64) and 5.2 MB (armv7).

**Why rewrite SIMPEDA?**
To ship dashboard, API, worker, agent and installer as one static binary, starting from behaviour that was already well understood. See [Design Notes](Design-Notes).

**Can I migrate from SIMPEDA?**
Agents keep working (the report API is the same). PocketBase data is not imported.

**Windows or macOS?**
No. It targets Linux.

**Has it run on ARM?**
The aarch64 and armv7 binaries are built and checked as static, but have not been run on ARM hardware.

**Which browsers?**
The interface was checked in Chrome only.

**Are alerts sent if the dashboard is down?**
No. Watch the dashboard from outside.

**Can I add more admins?**
No. There is exactly one.
