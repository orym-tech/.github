<div align="center">

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/orym-logo.png">
  <img src="assets/orym-logo-animated.webp" alt="Orym - Rêver, Créer, Inspirer" height="320">
</picture>

### From the web to video games, we love building things that work, last and surprise.

<a href="https://orym.fr"><img src="assets/button-website.svg" alt="Visit orym.fr" height="40"></a> <a href="https://ko-fi.com/orym_games"><img src="assets/button-kofi.svg" alt="Support us on Ko-fi" height="40"></a> <a href="https://www.linkedin.com/company/105630221"><img src="assets/button-linkedin.svg" alt="Follow Orym on LinkedIn" height="40"></a>

</div>

## Rêver, Créer, Inspirer

*Dream, create, inspire.* Three words, in that order, behind everything we make.

- 💭 **Dream** - start from the idea that makes us curious, even when it sounds a little unreasonable.
- 🛠️ **Create** - turn it into something real, with the care that good engineering deserves.
- ✨ **Inspire** - share it, and hope it makes someone else want to build something too.

Code is one of the few materials with almost no limits, and we like to explore all of it: web platforms, mobile apps, game engines, developer tools and the infrastructure underneath. Each field feeds the others.

## What we are building

<table>
<tr><td>
<img src="assets/afterglow.png" alt="Afterglow - Die. Try again. Your past selves play along." width="100%">
</td></tr>
<tr><td>

### Afterglow

**A temporal puzzle game where dying is a strategy.** Every time you die, a new run begins and all your past runs replay beside you: solid, helpful, and deadly to touch. Hold a door open for your future self, then stack the timelines until one of you reaches the portal.

<div align="center"><img src="assets/afterglow-gameplay.gif" alt="A robot opens doors with the help of its own echoes, up to the portal" width="640"></div>

`Puzzle game` `Browser` `Android` · [Discover Afterglow](https://orym.fr/projets/afterglow) (in French)

</td></tr>
</table>

<table>
<tr><td>
<img src="assets/griboules.png" alt="Griboules - Draw it. Cut it out. Watch it come alive." width="100%">
</td></tr>
<tr><td>

### Griboules

**Your paper drawings, alive in a vivarium.** Draw a creature, cut out its pieces, photograph them and rig them with a finger. It then wanders about, meets its neighbours, eats, plays and falls asleep. Nothing is redrawn on screen: what comes alive is your own pencil line. Share a code, and your creature can move into a friend's vivarium.

`Creative game` `Browser` `Pen and paper`

</td></tr>
</table>

<table>
<tr><td>
<img src="assets/howse.png" alt="Howse - Home life, played as a team." width="100%">
</td></tr>
<tr><td>

### Howse

**Household chores, shared fairly and with a bit of fun.** A family calendar for recurring tasks, points for what each member gets done, and shared lists that stay in sync on every phone.

`Family app` `Android` `Web`

</td></tr>
</table>

## How we build

A game about time loops and a family calendar have more in common than it seems: both deserve code that is a pleasure to come back to. These are the practices we hold ourselves to, in proportion to what each project needs.

**Design**

- **Domain-driven design** - code speaks the language of its subject, and the rules live with the data they protect.
- **Clean and hexagonal architecture** - the domain depends on nothing. Frameworks, databases and screens plug in around it, and can be replaced.
- **Clean code** - names that reveal intent, small pieces, and no abstraction before it is needed.

**Quality**

- **Test-driven development** - tests come before or with the code, in Given/When/Then form, and describe behaviour rather than implementation.
- **Tests against the real thing** - adapters are tested with real databases in containers, and key journeys in a real browser.
- **Architecture under test** - dependency rules are checked automatically, so that a boundary is more than a drawing.

**Delivery**

- **Trunk-based development** - short-lived branches, small pull requests, and continuous integration on each of them.
- **Automated releases** - Conventional Commits and Semantic Versioning produce the versions and the changelogs.
- **Infrastructure as code** - deployments are described in Git, secrets are encrypted, and metrics and logs tell us how things are going.
- **Written decisions** - structural choices are recorded with their reasons, for whoever comes next.

## Join the adventure

**[Come and say hello on orym.fr](https://orym.fr/#contact)** if you would like to:

- 🤝 **join us** or **contribute** to one of our projects,
- 💡 **get help** with a project of your own.

You can also help our games see the light of day: **[a coffee on Ko-fi](https://ko-fi.com/orym_games)** goes a long way for a small studio with odd ideas.

## Contributing

> [!NOTE]
> Our repositories are private. You need to be a member of the organization to open the links below: [contact us](https://orym.fr/#contact) to join.

Once you are in, two repositories are the place to start:

| Repository | What it is for |
|---|---|
| 🧰 [**orym-workstation**](https://github.com/orym-tech/orym-workstation) | **Start here.** Sets up your development machine and keeps it up to date: tools, shared conventions and assistant configuration. |
| 🏗️ [**infra**](https://github.com/orym-tech/infra) | How our applications are deployed and run on Kubernetes, with the architecture and operations guides. |

Each project's README then explains how to run it.
