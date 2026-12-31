# Roadmap

Where Mycelium Atlas is heading. This roadmap describes direction, not
commitments: priorities may change as the work and its feedback evolve,
and items can move between stages.

## Alpha — complete

The foundation: a verified simulation engine and a first working
modeller.

- A simulation engine built on MAL and coreLang, with its attack graphs
  checked against the MAL reference tools.
- Monte Carlo and deterministic time-to-compromise simulation.
- A modelling canvas with ready-made templates for networks, devices,
  software and people.
- High-value assets, attackers and entry points; results per asset and
  the critical attack path.

## Beta — features complete, being finished

Making results easier to explore, explain and compare. Everything below
is in the latest preview; the Beta itself follows after final testing.

- **Realistic use cases**, including larger models based on publicly
  reported incidents.
- **Clearer modelling**, with connectors that show what they can join.
- **Comparing runs** over time, to see how a change to a control moves
  the outcome.
- **Exploring attack paths in depth**: the attack graph itself, the
  alternative routes, and a step-by-step replay.
- **MITRE ATT&CK® labels** on attack steps, so simulated paths can be
  read in the terms used for real incidents.
- **Risk by confidentiality, integrity and availability**, for each
  high-value asset.
- **What if**: which defences change an outcome most, tried on the
  same simulated attacks.

Some Version 1.0 features have arrived early and are in the latest
preview too: reports, export to the ATT&CK Navigator, and organisation-wide
assumptions.

## Version 1.0

A complete tool for everyday threat modelling work.

- **Outsider and insider attackers**, with configurable skill and
  resources.
- **Organisation-wide assumptions**, set in one place and adjusted per
  object (in the latest preview).
- **Reports** to share findings, and export of attack paths to the
  ATT&CK Navigator (in the latest preview).
- **MITRE D3FEND™ information** on defensive techniques, alongside the
  attack steps they affect.
- **A Template Editor**, to describe your own devices and systems.
- **Larger models**, tested for performance at scale.
- **Sensitivity of results** to the values assumed in a model.

## Beyond 1.0

Directions under consideration.

- **Security controls:** mitigations mapped to **NIST SP 800-53**, so
  their effect on attack paths can be assessed in the language of an
  established control framework.
- **The defender in the loop:** detection, response and containment
  modelled alongside the attacker.
- **Industrial and mobile systems:** operational technology and mobile
  devices, with their own attack techniques.
- **Live data:** models that follow events from a real environment.

---

MITRE ATT&CK® is a registered trademark and MITRE D3FEND™ a trademark of
The MITRE Corporation.
