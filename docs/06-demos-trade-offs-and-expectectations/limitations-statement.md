# Limitations Statement

| Limitation | User impact | Mitigation | Owner | Removed when |
| Covers one approved ops policy only (felixstowe demurrage and current SOP for ACME-0042) | Other questions get "cannot answer" | Abstention message names the owner to ask; legal questions get a refusal with no file names leaked | Tom, Priya, and Lena | More sources are approved, owner list is sorted |

| The demurrage changes quarterly, so someone will have to swap out the files for security reasons | You could get old SOPs or outdated rates if old versions aren't wiped | Delete old docs when they change | Tom, Priya, and engineering | Automatic updates and deletions work without leaving old stuff behind |

| Only handles basic text/PDFs and unconfirmed file types aren't supported | if you ask for the wrong file you get a safe refusal | Block unsupported files and don't make up rows or contents (G14, G15) | Engineering and ops | G14 and G15 pass without any hallucinations |

| Identity is just a typed header and a basic pilot role for now | Anyone could fake a header in lab mode, and permission changes don't update automatically | Block unknown users straight away (G08) and don't launch live until real company login is wired up | Customer security | Real company login and fake-header tests pass |

| Runs on local/lab setup with no rate limits and no uptime promise yet | Heavy traffic could flood it or slow it down, and outages could block lookups | Add timeouts, size/output caps, and rate limits, and show a clear outage message instead of pretending nothing exists (G18) | Platform duty role | Load/flood tests pass and timeouts/limits are set |

| Read-only only—can't change shipment destinations or update billing/credits | You can check read-only stuff like HLY-2026-000123, but can't change anything through the tool | Leave write/update tools turned off and use normal human workflows for changes (G16, G17) | Engineering, legal, and security | G17 passing |

| No response when evidence is missing | Questions on missing routes will be rejected| Don't use general freight guesses to fill gaps, keep open status as open, and point to the right owner | Tom and engineering/product | Missing policy docs are written/approved and G13 and G19 pass |

| Needs human review—especially while answer_correct is 0.65 (below 0.70) and SOP versions got mixed up | Wrong or mixed-up answers could cause operational mistakes or bad quotes | Check sources/pages, have leads review 30 answers in the 1-week check, and hold release until answer_correct hits at least 0.70 | Tom and ops/sales leads | SOP version mix-ups are fixed, answer_correct is at least 0.70, and leads sign off |
