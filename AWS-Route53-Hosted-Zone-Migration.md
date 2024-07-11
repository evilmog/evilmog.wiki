# intro

this script will modify exports from route53 to one that can be imported

```
import json
import sys

def convert_route53_export(input_data):
    # Load the JSON from the input data
    data = json.loads(input_data)

    # Initialize variables to keep track of removal
    ns_removed = False

    # Filter records, removing only the first NS record and all SOA records
    filtered_records = []
    for record in data['ResourceRecordSets']:
        if record['Type'] == 'SOA':
            continue  # Skip all SOA records
        if record['Type'] == 'NS' and not ns_removed:
            ns_removed = True
            continue  # Skip the first NS record
        filtered_records.append(record)

    # Construct the new JSON structure
    importable_data = {
        "Changes": []
    }

    for record in filtered_records:
        change = {
            "Action": "CREATE",
            "ResourceRecordSet": record
        }
        importable_data["Changes"].append(change)

    return json.dumps(importable_data, indent=4)

if __name__ == "__main__":
    # Read input from standard input
    input_data = sys.stdin.read()

    # Convert the input data
    converted_data = convert_route53_export(input_data)

    # Output the new JSON to standard output
    print(converted_data)
```

## Execution
```
aws route53 list-resource-record-sets --hosted-zone-id [INSERTZONEID] > domain-to-migrate.json
cat domain-to-migrate.json| python3 update.py > domain-import.import
aws route53 change-resource-record-sets --hosted-zone-id [INSERTZONEID] --change-batch file://domain-import.import
```