### For bug tracing

    rm /tmp/log; grep -E "Sync down|Sync up" /tmp/a/.syncany/logs/*.log >> /tmp/log; grep -E "Sync down|Sync up" /tmp/c/.syncany/logs/*.log >> /tmp/log; cat /tmp/log | sort
