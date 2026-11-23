# ec2-sim documentation

Guides for using ec2-sim, the local EC2 simulator where instances are Docker
containers and AMIs are Docker images. The [main README](https://github.com/danztensai/ec2-sim) is the
reference: every feature, command and setting in one page. These guides walk
through tasks end to end.

| Guide | Read it when you want to… |
|---|---|
| [Why ec2-sim](Why-ec2-sim) | decide whether it fits your team, and what it saves |
| [Getting started](Getting-started) | install it and launch, connect to and bake your first instance |
| [Desktop app](Desktop-app) | do all of that from the GUI (Windows, macOS, Linux) |
| [Baking AMIs](Baking-AMIs) | build AMIs by hand, with Packer, or by running your existing build script unmodified |
| [Networking](Networking) | connect instances to each other, and reach them from your computer by name |
| [Stacks](Stacks) | describe a whole environment (VPCs, security groups, instances, readiness) in one file and bring it up with one command |
| [Multi-tier testing](Multi-tier-testing) | run an app and its databases together in a VPC that mirrors production |
| [Troubleshooting](Troubleshooting) | fix something that doesn't work |
| [Architecture](Architecture) | understand how it works, or contribute |

![The desktop app: Instances](https://raw.githubusercontent.com/danztensai/ec2-sim/main/docs/images/instances.png)
