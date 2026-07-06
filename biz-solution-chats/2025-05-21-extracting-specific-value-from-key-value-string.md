# Extracting Specific Value from Key-Value String

- **Created:** 2025-05-21 09:55:42 UTC
- **Updated:** 2025-05-21 09:56:51 UTC
- **Messages:** 4

---

### You

we want specific value from key VISAF62_1 of a string format is key=valuekey=value
use regex oracle

### Claude

I'd be happy to help you extract the specific value for the key "VISAF62_1" from a string that follows the format "key=valuekey=value". Let me create a regex pattern to extract this value.

*[Claude used a tool]*



I notice there's an issue with our regex pattern. It's not correctly handling the boundaries between key-value pairs since there are no delimiters between them. Let me fix that:

*[Claude used a tool]*

### You

just regex in oracle not programming sql only

### Claude

I understand you're looking specifically for a regex oracle to extract the value for the key "VISAF62_1" from a string with the format "key=valuekey=value". Let me provide just the regex pattern you need:

```
VISAF62_1=([^=]*?)(?=$|[a-zA-Z0-9_]+=)
```

This regex pattern will:
- Match "VISAF62_1=" exactly
- Capture any characters that aren't "=" in a group (this is your value)
- Stop capturing when it reaches either the end of the string or another key=value pair

The value you want will be in capture group 1.

If you need to use this in a specific tool or language that has different syntax requirements, please let me know.
