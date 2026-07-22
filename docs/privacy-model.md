# Privacy Model

The MVP is intentionally mock-first and privacy-preserving.

Do not store:

- Real student private data.
- Raw student answers.
- Private keys or seed phrases.
- Government identifiers.
- Home addresses or sensitive profile data.
- Real wallet ownership claims without consent and validation.

The included sample data uses display names, mock certificate records, and placeholder wallet addresses. Contributors should keep tests and examples synthetic.

For operational logging rules (what may appear in structured logs), see [privacy-safe-logging.md](./privacy-safe-logging.md). For browser origin policy, see [cors.md](./cors.md).
