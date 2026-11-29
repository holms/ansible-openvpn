# Agent notes

Validate this role with:

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/ansible-galaxy collection install -r molecule/default/requirements.yml
.venv/bin/ansible-lint
MOLECULE_PLATFORM=molecule-debian12 .venv/bin/molecule test
```

On macOS, start the Podman machine first with `podman machine start`.
