---
title: '<!-- Path: /api/endpoint/ping -->'
deprecated: false
hidden: false
metadata:
  robots: index
---
Sample Response

```json
{
    "title": "This is my report",
    "fields": [
        {
            "id": "firstName",
            "type": "text",
            "name": "First Name"
        },
        {
            "id": "lastName",
            "type": "text",
            "name": "Last Name"
        },
        {
            "id": "91",
            "type": "employee",
            "name": "Supervisor"
        },
    ],
    "employees": [
        {
            "firstName":"John",
            "lastName":"Doe",
            "91": "Jane Doe"
        }
    ]
}
```

**Parameters**

Format - the output format for the report. Supported formats: CSV, PDF, XLS, XML, JSON
fd (optional) - yes=apply standard duplicate field filtering, no=return the raw results with no duplicate filtering. Default value is "yes".

**Response Notes**

Column names - Note that the field names in the employee records don't have to match the display names for the columns. The field name used is defined by the relevant data in the 'fields' section of the response.

<br />