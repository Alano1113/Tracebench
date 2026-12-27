# Security

Tracebench is a local debugging tool. Its logs may contain sensitive prompts, tool inputs, retrieved documents, model outputs, identifiers and customer data. Local storage is not encrypted.

- Keep generated JSONL and backup files out of Git.
- Do not paste API keys into prompts, case data or issue reports.
- Use a separate browser profile for sensitive traces. Only import trusted exports.
- Treat exported traces as confidential. Use synthetic data for screenshots.
- The SDK writes to the configured output file and sends the explicit model request to your configured endpoint.

For suspected vulnerabilities, contact the maintainer privately with a minimal reproduction using synthetic data.
