# Copilot custom instructions: authoring notes

Machine: **work** (Copilot only). Related: [ROADMAP.md](../ROADMAP.md) shared instruction format (`AGENTS.md`) and [claude-code-skills.md](claude-code-skills.md).

## Show the rule with a short code example

A rule written only in prose is easy to misread. Add a small snippet (real code or pseudocode) that shows how the rule is applied. The example tells Copilot what the rule is for and what the output should look like, so it guesses less.

Prose only (vague):

```markdown
- Use the Result pattern for errors in services.
```

Prose plus example (clear):

````markdown
- Services return `Result<T>` instead of throwing for expected failures.
  Controllers map it to HTTP responses.

  ```csharp
  // Do
  public async Task<Result<Order>> GetOrder(int id)
  {
      var order = await _db.Orders.FindAsync(id);
      return order is null ? Result.NotFound() : Result.Ok(order);
  }

  // Don't
  if (order is null) throw new NotFoundException();
  ```
````

Tips:
- Keep each example a few lines long: just enough to show the pattern, not a whole file.
- A **Do / Don't** pair works well. It shows the boundary of the rule, not only the happy path.
- Pseudocode is fine when the rule is about flow or ordering, not exact syntax.

## Keep in mind

- Instructions load on **every request** they apply to (unlike skills, where only the description loads until the skill is used). Every example costs context each time, so add examples only to rules that are easy to get wrong.
- Put examples that apply only to some files in a path-specific `.github/instructions/*.instructions.md` file with `applyTo`, not in the repo-wide `.github/copilot-instructions.md`.

## Checklist

- [ ] Each rule says what to do and why, in one or two lines.
- [ ] Rules that are easy to misread have a short Do / Don't example.
- [ ] Rules tied to particular files are in a path-specific file.
- [ ] Test: ask Copilot for a task the rule covers and check the output follows the example.
