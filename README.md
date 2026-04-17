# Splunk TA Attack Coverage Advisor

A community-ready Splunk TA for **Data Source Assessment** workshops.

It helps technical teams answer three concrete questions:

1. What telemetry is really visible in Splunk now?
2. What would Splunk Enterprise Security unlock from that existing data?
3. Which collection gaps should be prioritized next?

The repository is structured so the packaged Splunk app remains under:

- `TA-attack-coverage-advisor/`

Additional documentation is provided under:

- `docs/dsa-assessment-guide-technique-fr.md`
- `TA-attack-coverage-advisor/INSTALLATION.md`

## Repository layout

- `TA-attack-coverage-advisor/`
  - the Splunk app itself
- `docs/`
  - technical usage guide and screenshots

## Packaging

From the repository root:

```bash
tar -czf TA-attack-coverage-advisor.tgz TA-attack-coverage-advisor
```

## Highlights

- generating command `attackcoverageadvisor`
- Dashboard Studio assessment cockpit
- degraded `DSA++ classique` mode when ES is not detected
- distinction between **observed now** and **projected with ES**
- explicit collection backlog and activation backlog

## Documentation

- Technical usage guide: `docs/dsa-assessment-guide-technique-fr.md`
- Installation guide: `TA-attack-coverage-advisor/INSTALLATION.md`
- App README: `TA-attack-coverage-advisor/README.md`

## Intended audience

- Splunk SE teams
- partners
- consulting teams
- ES pre-POC workshops

