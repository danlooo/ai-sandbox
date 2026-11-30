# AI sandbox

> [!WARNING]
> This project is experimental. Expect security vulnerabilities, breaking changes and use at your own risk.

Isolate AI agents using a [docker sandbox](https://docs.docker.com/ai/sandboxes/).
Agents live inside a small virtual machine that can be customized using [kits](https://docs.docker.com/ai/sandboxes/customize/).
Only the project directory is accessible inside the VM.
Secrets are handled by an external keyring.
A firewall blocks all traffic except an allowlist.
The goal of this sandbox is to control what the agent *must not* see (security) and *should* see (context control).
In addition, it serves also as a reproducible development environment for humans.

## Get Started

Go to your project directory and create file `sbxenv.yaml`:

```yaml
schemaVersion: "1"
name: ai-sandbox
agent: shell
workspace: .

# Do not put actual secret values here. This file will be shared with others and the VM.
secrets:
  academiccloud:
    command: printenv ANTHROPIC_API_KEY
  anthropic:
    command: printenv ANTHROPIC_API_KEY

bindings:
  academiccloud:
    apiKey:
      domains:
        - chat-ai.academiccloud.de

kits:
  - source: docker.io/sbx/claude-mixin
  - source: docker.io/danlooo/sbx-academiccloud
  - source: docker.io/danlooo/sbx-allowlist
  - source: docker.io/danlooo/sbx-vscode
```

Create the sandbox:

```bash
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

## Background

The internet was primarily designed for responsible humans.
Now we have AI agents with only little control.
We don't want to upload sensitive information to any server and we don't want to download malicious code from compromised repositories.
However, AI agents need permissions like execution and internet access to generate and validate their output.

There is always a trade off between safety and convenience.
Sandboxes provide a way to restrict access to only required data.
Agents run inside their own virtual machine with a separate filesystem, processes and operating system.

Docker sandboxes provide a keyring and a proxy/firewall outside a modular micro virtual machine.

## Alternatives
See [sandbox environments](https://code.claude.com/docs/en/sandbox-environments) for further info.

- Just run `/sandbox` inside claude code to isolate. But: Permissions are not enforced by the operating system.
- Just run `sbx run claude` to get a docker sandbox of the current working directory. But: Need manual setup of firewall and LLM provider.
- Use claude inside a [docker container](https://github.com/anthropics/devcontainer-features) But: No full isolation, no external keyring / firewall, complex docker-in-docker
