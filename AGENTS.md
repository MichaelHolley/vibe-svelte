## Project Configuration

- SvelteKit using runes, remote-functions
- TypeScript
- Tailwindcss

## Validation

Use `zod` for all runtime validation (remote function inputs, form data, env, external API responses).

- Define the schema once; derive the type with `z.infer`.
- Parse untrusted data at the boundary; pass typed values inward.

## Git

Use conventional commit messages like 'feat:', 'fix:', 'chore:', ...

## Feedback Loop

Use `package.json` scripts over `pnpx` and `npx` commands.
Validate your changes with `pnpm run check`.

## Testing

This is a template for vibe projects - you must not write any tests.

## Documentation

- Only add a comment when complexity is genuinely high **and** the naming does not already convey enough information.
- A comment that restates the function name, parameters, or return type is worthless — delete it. Well-named identifiers are the documentation.
- Never add a comment just because a function is public or exported.
- When a comment truly is warranted, prefer explaining _why_ over _what_, use JSDoc syntax, and keep it short and concise.

## Svelte MCP

The Svelte MCP server has current Svelte 5 and SvelteKit documentation. When you're unsure of an API, find the section with `list-sections` and fetch the relevant ones with `get-documentation`. Run `svelte-autofixer` on Svelte code you write or change and fix the issues it reports. Offer a playground link only for code that isn't saved in the project.
