# Mycelium Atlas

**See your organisation the way an attacker does.**

Every organisation knows its assets and the controls that protect them.
What is far harder to see is how those pieces fit together once an
attacker gets in: which systems lead to which, where a single weakness
opens the way to everything behind it, and which defences actually stand
in the way. Like the mycelium beneath a forest floor, these connections
are hidden until you map them.

Mycelium Atlas is a threat modelling and attack path simulation tool
that maps them. Build a model of your organisation, let thousands of
simulated attacks propagate through it, and see where the critical paths
run and which mitigations reduce the risk most.

> **The Beta is out.** Mycelium Atlas is under active development towards
> version 1.0; the Beta is available here under **Releases**.

![A model of a fictional retail company on the canvas, with the most common attack route highlighted step by step from the IT administrator to the backup storage](images/hero.png)

## Why it matters

- **Understand how attacks unfold.** Follow an intrusion step by step,
  from the first foothold to the assets that matter, and see how one
  compromise leads to the next.
- **Investigate how far an attacker could spread.** Start from a
  realistic entry point, such as a phished account or a planted device,
  and see which systems are within reach, and how quickly.
- **Justify where to act.** Compare mitigations on the same model and
  show which ones cut the critical paths, with results that can be
  repeated and checked.
- **Decide with a clear picture.** Turn a complex environment into a few
  plain answers: what is most at risk, how it would be reached, and what
  would stop it.

## From model to mitigation

**Model your environment.** Describe your networks, devices, software and
people with ready-made templates, then mark the assets that matter most,
with their confidentiality, integrity and availability importance. Every
connection is checked as you build, so the model stays valid as it
grows. If you would rather not start from a blank page, realistic use
cases, some based on publicly reported incidents, give you a model to
explore and adapt.

![Connectors on a workstation, each lettered by what it joins: N for a network, S for a user's sign-in, A for an administrator's sign-in](images/handles.png)

**Simulate the attacker.** Place an attacker at realistic entry points
and run thousands of simulated attacks. Each one propagates through your
systems step by step, showing how likely every critical asset is to be
compromised, and how quickly.

**Find the critical paths.** Follow the routes attackers take most often,
directly on your model, and identify the bottlenecks and critical points
they depend on. These are often where defence pays off most.

**Explore the alternatives.** Attacks do not all take the same way in.
Step through every route the simulated attacks took to an asset, see how
often each was used and where it parts from the most common one, and
replay any of them step by step on the model.

![Results for a fictional retail company: the routes the simulated attacks took to one asset, each with its share of the attacks, its median time and where it first differs from the most common route](images/routes.png)

**Reduce the risk.** Evaluate different mitigation techniques by changing
a control and comparing the outcome with the earlier run. You can see
which measures cut the attacker off, and apply mitigations where they
are most effective. When the most common route changes, the comparison
says where it now goes instead, and every change says whether it is
beyond the noise of the sampling or within it.

**Ask what if.** For any outcome, try each defence on its routes against
the same simulated attacks, and see in one chart which ones change it
most. Apply the one you choose to the model in a single step.

![What if for the backup storage of a fictional retail company: a chart and a table rank the defences on its routes. Four change the outcome beyond the noise; removing SSH from the backup storage cuts the share of simulated attacks reaching it within a year from 3.7 % to 0.0 %](images/whatif.png)

**Weigh the risks.** For each high-value asset, see how likely an attack
is to succeed and what it would cost in confidentiality, integrity and
availability, on a heat map and a likelihood and impact matrix, and see
how a change moves them.

**See the whole attack.** The attack view lays out every step an attacker
could take, grouped by the asset it targets. It opens on an overview of
which assets lead to which; open an asset, and its attack steps appear,
grouped by **MITRE ATT&CK®** tactic and technique where they have been
mapped. A route found by the simulation can be laid over it, numbered in
the order the attacker took it.

**Read it in ATT&CK terms.** Attack steps carry ATT&CK Enterprise labels,
reviewed by hand, so a simulated path can be read in the terms used to
describe real incidents. Only reviewed labels are shown, and the mapping
grows with each release.

![The attack view at the tactics level: a help-desk user's attack steps grouped into ATT&CK tactics, from Initial Access to Impact, with the tactic on the simulated route highlighted](images/attack.png)

![Results after tightening one firewall rule, compared with the earlier run: the share of simulated attacks reaching the backup storage within a year falls from 8.9 % to 3.7 %](images/compare.png)

**Share what you found.** Export a run as an HTML report that opens in
any browser and prints to PDF: the model, the routes, the results, the
comparison with an earlier run, the ATT&CK techniques and every setting
needed to repeat it. Routes can also be exported as layers for the
MITRE ATT&CK Navigator.

![Part of an HTML report of a run for a fictional retail company: the attack in ATT&CK tactics, from Initial Access to Impact, with the tactics on the most common routes outlined, and a table of the attack steps by tactic](images/report.png)

## Transparent by design

Every default value in the models is a documented assumption, listed
with its meaning and where it comes from, and can be changed to match your own
environment. Simulations are seeded, so the same model and settings give
the same results, and a comparison can be repeated by anyone who has the
model. Results describe the model you built: they show how its parts
interact, rather than predict a real incident.

## Built on existing research

Mycelium Atlas builds on the open-source
[Meta Attack Language (MAL)](https://mal-lang.org) and its coreLang,
developed through research at KTH Royal Institute of Technology, which
define how attacks progress across common IT systems. Everything runs on
your own machine, with no accounts, no cloud service and no network
access, so your models never leave your hands.

## Looking ahead

Next on the way are **attackers of different skill and resources**, a
**Template Editor** to describe your own devices and systems, and
**MITRE D3FEND™** information on defensive techniques. Further ahead,
mitigations will be mapped to **NIST SP 800-53** security controls, and
attackers will be modelled from both outside and inside the
organisation. See the [roadmap](ROADMAP.md) for the full picture.

## Releases

The Beta and the earlier previews are available under
[Releases](../../releases) as portable packages: extract and run, with no
installation required. Each release lists the platforms it supports.
Features and files may change before version 1.0.

## Acknowledgements

With thanks to KTH Royal Institute of Technology for the research and
open-source work around MAL on which this project builds. MITRE ATT&CK®
is a registered trademark and MITRE D3FEND™ a trademark of The MITRE
Corporation.
