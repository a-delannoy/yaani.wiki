# Configuration

The configuration file can be broken down into 4 sections.

| Section | Necessity | Type | Description |
| ------- | --------- | ---- | ----------- |
| data_sources | Required | dict | Describes data sources that can later be used to create data sets |
| data_sets | Required | list | Describes the data subsets and how to create them |
| render | Required | dict | Describes how the inventory should be structured : hostvars, group hierarchy, etc. |
| transform | Optional | lict | Describes a possible post treatment to be achieved by the provided custom python module. |

The process is the following.