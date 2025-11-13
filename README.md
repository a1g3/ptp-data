# PTP Source Authentication with High Speed Digital Signatures Data

The data provided pertains to the "PTP Source Authentication with High Speed Digital Signatures" experiment and is organized into folders, each representing a 6-hour run interval. The structure of each folder is as follows:

- **heaptrack**: Contains memory analysis data for each machine during the run.
- **logs**: Includes the LinuxPTP logs, which capture detailed timing and synchronization data for the Precision Time Protocol (PTP).
- **tshark**: Contains packet capture files (PCAPs) that provide network traffic data for the test runs.
- **perf-data**: Includes performance data gathered by the `perf` tool, which provides insights into system performance.

Each folder is associated with specific machines, identified by their IP addresses. The mappings are as follows:

- **Alpha**: 172.22.0.239
- **Beta**: 172.22.0.238
- **Charlie**: 172.22.0.237
- **Delta**: 172.22.0.236
- **Echo**: 172.22.0.235
