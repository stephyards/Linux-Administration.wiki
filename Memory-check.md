`#!/bin/bash`

`# Set the output log file`
`LOG_FILE="/var/log/usage_report.log"`

`# Function to get disk usage`
`check_disk_usage() {`
    `echo "Disk Usage:" >> $LOG_FILE`
    `df -h | awk '{print  "\t"  "\t" }' >> $LOG_FILE`
    `echo "" >> $LOG_FILE`
`}`

`# Function to get memory usage`
`check_memory_usage() {`
    `echo "Memory Usage:" >> $LOG_FILE`
    `free -h | awk 'NR==1 || NR==2 {print  "\t"  "\t"  "\t" }' >> $LOG_FILE`
    `echo "" >> $LOG_FILE`
`}`

`# Function to add a timestamp`
`add_timestamp() {`
    `echo "Report generated on: $(date)" >> $LOG_FILE`
    `echo "-----------------------------------" >> $LOG_FILE`
`}`

`# Main function`
`generate_report() {`
    `add_timestamp`
    `check_disk_usage`
    `check_memory_usage`
    `echo "Report completed and saved to $LOG_FILE"`
`}`

`# Run the report`
`generate_report```````