# Fineliox Enterprise installer (public)

Cloudflare may block `curl` to fineliox.com from AWS IP ranges. Use this public GitHub mirror from EC2 / CI.

```bash
curl -fsSL https://raw.githubusercontent.com/fineliox/enterprise-installer/main/install.sh | bash
cd fineliox-enterprise-*
./install.sh --license ./fineliox-license.lic
```

Package release assets: https://github.com/fineliox/enterprise-installer/releases/latest

Docs: https://fineliox.com/enterprise-downloads
