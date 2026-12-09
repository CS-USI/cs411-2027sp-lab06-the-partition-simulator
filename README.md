# CS411 Spring 2027 · Lab 6: The Partition Simulator

Read the included handout. Complete the CP/AP read policies in `policies.go` and clockwise node selection in `hashring.go`. The replica update and healing model is included in `simulator.go`; explain its version tie rule in your trace.

```sh
go test ./...
go test -race ./...
```

The unchanged starter compiles but fails public policy and hash-ring checks. The included tests don't cover every case, so try a few of your own.

## Getting your own copy

Make your own copy with **Use this template** (create it under your own account), clone it, and do all your work there. Before you push, run `git remote -v` and make sure `origin` is your repo, not this one.

No template button? Create an empty repo on your account and run:

```sh
git clone https://github.com/CS-USI/cs411-2027sp-lab06-the-partition-simulator.git
cd cs411-2027sp-lab06-the-partition-simulator
git remote rename origin upstream
git remote add origin <your-empty-repo-url>
git push -u origin HEAD
```

Submit your repo URL and everything the handout asks for on Blackboard.

