# AMAZON 2023 Syver config

## Overview

### Based on CIS Benchmark for Amazon Linux 2023 Benchmark v2.0.0

[Center for Internet Security]

This repository is set of configuration files and directories to run the audit of the relevant benchmark of Amazon Linux 2023 servers

This is configured in a directory structure level.

## variables

file: vars/{benchmark_type}.yml

Please refer to the file for all options and their meanings

The listed variable for every control/benchmark can be turned on/off or section

- Other controls
  - amzn2023cis_selinux_enforce
  - run_heavy_tests

- Bespoke options

  If a site has specific options e.g. password complexity these can also be set.

## Requirements

syver >= 0.16.0 - the continuation of goss, reading the same goss file format. Syver replaces goss as it is a signed fork that is regularly updated.
root privileges

## Branches

If running as part of the ansible playbook, this will pull in the relevant branch for the version of benchmark you are remediating.

- e.g. v2.0.0 will pull in branch benchmark_v2.0.0

Devel is normally the latest benchmark version, so maybe different from the version of benchmark you wish to test.
Details will show in the README as part of the remediation as to the benchmark for the version it is written for.

## Usage

For the latest information on audit and how it can be used please visit

[Read the Docs - Audit]

## Extra settings

Ability to add your own requirements is available in several sections

## Support

[Discord Community Discussions]

[Enterprise Support]

[MindPoint Group]

## Contributing

Bug reports and feature requests are welcome from everyone, please raise an issue.

Pull requests are accepted from approved contributors only. To be onboarded, join the [Discord Server](https://www.lockdownenterprise.com/discord) and request contributor access. See [CONTRIBUTING.rst](CONTRIBUTING.rst) for the full process.

## Links and Further information

- [Syver]
  - [Syver documentation]
  - [goss vs Syver]
- [Center for Internet Security]

<!----
README Links
---->

[benchmark-type]: CIS
[OS-VERSION]: AMAZON2023
[os-type]: Linux
[Center for Internet Security]: https://www.cisecurity.org
[Read the Docs - Audit]: https://ansible-lockdown.readthedocs.io/en/latest/audit/getting-started-audit.html

[Syver documentation]: https://github.com/krameff/syver/blob/main/docs/index.md

[goss vs Syver]: https://github.com/krameff/syver/blob/main/docs/goss-vs-syver.md

[Syver]: https://github.com/krameff/syver

[MindPoint Group]: https://mindpointgroup.com/cybersecurity-consulting/automate/baseline-modernization#GH_LockdownReadMe
[Discord Community Discussions]: https://www.lockdownenterprise.com/discord
[Enterprise Support]: https://lockdownenterprise.com#GH_LockdownReadMe
