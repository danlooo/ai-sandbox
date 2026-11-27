# AI sandbox

Isolate AI agents using a [docker sandbox](https://docs.docker.com/ai/sandboxes/).
Agents live inside a small virtual machine that can be customized using [kits](https://docs.docker.com/ai/sandboxes/customize/).
Only the project directory is accessible inside the VM.
Secrets are handled by an external keyring.
A firewall blocks all traffic except an allowlist.

## Get Started

```bash
git clone https://github.com/danlooo/ai-sandbox.git
cd ai-sandbox
export ANTHROPIC_API_KEY=0ffffffffffffffff # API key from https://saia.gwdg.de/keys
sbx env create -f
```

The host `ai-sandbox.sbx` can be used as a VSCode SSH remote or directly in Bash with `ssh ai-sandbox.sbx`.

## Update VM

Update sandbox.yml or sbxenv.yaml and re-create the VM:

```bashs
sbx env rm
sbx env create
```