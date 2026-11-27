# AI sandbox

Isolate AI agents using docker sandbox

## Get Started

```bash
git clone https://github.com/danlooo/ai-sandbox.git
cd ai-sandbox
export ANTHROPIC_API_KEY=0ffffffffffffffff # API key from https://saia.gwdg.de/keys
sbx env create -f
```

The host `ai-sandbox.sbx` can be used as a VSCOde SSH remote or directly in Bash with `ssh ai-sandbox.sbx`.


## Update VM

Update sandbox.yml or sbxenv.yaml and re-create the VM:

```bashs
sbx env rm
sbx env create
```