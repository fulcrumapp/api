# API Documentation

## Validate OpenAPI Specification

### Using Copilot (Recommended)

The easiest way to run comprehensive validation is using GitHub Copilot:

```text
@workspace /validate-openapi
```

This runs 7 validation checks including:

- VS Code error detection
- OpenAPI spec validation (rdme)
- JSON syntax validation
- RAW_BODY anti-pattern detection
- External schema reference verification
- File metrics

### Manual Validation

#### OpenAPI Spec Validation (rdme)

```bash
cd reference
npx --yes rdme openapi validate rest-api.json
```

#### Legacy swagger-cli

```bash
cd reference
swagger-cli validate rest-api.json
```

#### Complete Validation Script

```bash
# Combined validation report
printf "=== VALIDATION REPORT ===\n\n" && \
printf "1. File Size:\n" && wc -l reference/rest-api.json && \
printf "\n2. OpenAPI Spec:\n" && cd reference && npx --yes rdme openapi validate rest-api.json && cd .. && \
printf "\n3. JSON Syntax:\n" && node -e "const fs = require('fs'); try { JSON.parse(fs.readFileSync('reference/rest-api.json', 'utf-8')); console.log('✅ Valid JSON'); } catch(e) { console.log('❌ Invalid:', e.message); process.exit(1); }" && \
printf "\n4. Internal Component References:\n" && node -e 'let count = 0; JSON.parse(require("fs").readFileSync("reference/rest-api.json", "utf8"), (key, value) => { if (key === "$ref" && typeof value === "string" && value.startsWith("#/components/schemas/")) count++; return value; }); console.log(count);' && \
printf "\n5. External References:\n" && (grep -cF '"./components/schemas' reference/rest-api.json || [ "$?" -eq 1 ]) && \
printf "\n6. RAW_BODY Check:\n" && (grep -c "RAW_BODY" reference/rest-api.json 2>/dev/null || echo "0 - None found ✅") && \
printf "\n7. Schemas in components:\n" && node -e "const fs = require('fs'); console.log(Object.keys(JSON.parse(fs.readFileSync('reference/rest-api.json', 'utf-8')).components.schemas).length);"
```

## Documentation Guidelines

See [AGENTS.md](./AGENTS.md) for detailed instructions on:

- Working with OpenAPI and JSON Schema files
- Validation requirements
- Schema organization best practices
- Common issues to avoid
