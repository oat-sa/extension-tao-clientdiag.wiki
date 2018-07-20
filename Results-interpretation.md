Results are stored in the `diagnostic_report` table.

# Columns description


| Column | Content | Unit |
| -- | -- | -- |
| **General info** |
| version | diagnostic tool version | |
| id | diagnostic tool execution id | |
| context_id | id of test center having run the diagnostic | |
| login | diagnostic tool user login | |
| user_id | TAO user id | |
| ip | workstation IP | |
| created_at | diagnostic tool execution date | |
| **Workstation info** |
| workstation | workstation id | |
| browser | browser name | |
| browser_version | browser version | |
| os | operating system name | |
| os_version | operating system version | |
| compatible | compatibility of OS / Browser combination (see below) | |
| **Download speed test** |
| bandwidth_min | minimum detected bandwidth | Mbps |
| bandwidth_max | maximum detected bandwidth | Mbps |
| bandwidth_sum | sum of bandwidth detection tests | Mbps |
| bandwidth_count | number of downloaded samples during the test | |
| bandwidth_average | average detected bandwidth | Mbps |
| bandwidth_median | median detected bandwidth | Mbps |
| bandwidth_variance | detected bandwidth variance | |
| bandwidth_duration | bandwidth test duration | second |
| bandwidth_size | size of downloaded during the test | |
| **Performance test** |
| performance_min | minimum time to display an item | second |
| performance_max | maximum time to display an item | second |
| performance_sum | sum of performance test times | second |
| performance_count | number of execution of the performance test | |
| performance_average | average time to display an item | second |
| performance_median | median time to display an item | second |
| performance_variance | time to display an item variance | |
| **Upload speed test** |
| upload_max | maximum upload bandwidth | Mbps |
| upload_avg | average upload bandwidth | Mbps |

# OS/Browser compatibility

You can interpret the `compatible` column in the following way:


| Value | Meaning |
| -- | -- |
| 0  | OS / Browser combination has been tested and does NOT work |
| 1  | OS / Browser combination has been tested |
| 2  | OS / Browser combination has NOT been tested |
