# Test Docker Sandbox


## Get Started

### Initialize

1. Install [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/install/)
2. Clone this git repository
3. Create sandbox environment
4. SSH into the sandbox

```bash
git clone ...
cd ...
sbx env create
ssh ....sbx
```


### Update VM

Update sandbox.yml or sbxenv.yaml and re-create the VM:

```bashs
sbx env rm
sbx env create
```