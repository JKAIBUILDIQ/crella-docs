# Contributing

Thank you for your interest in contributing to Cortex Arena!

## Ways to Contribute

- 🐛 **Bug Reports** — Found an issue? Let us know
- 💡 **Feature Requests** — Have an idea? Share it
- 📖 **Documentation** — Help improve our docs
- 🔧 **Code** — Submit fixes and features
- 🧪 **Testing** — Help find edge cases

## Getting Started

### 1. Fork the Repository

Click "Fork" on GitHub to create your own copy.

### 2. Clone Your Fork

```bash
git clone https://github.com/YOUR-USERNAME/cortex-arena.git
cd cortex-arena
```

### 3. Create a Branch

```bash
git checkout -b feature/amazing-feature
```

### 4. Make Your Changes

Follow our coding standards and guidelines.

### 5. Test Your Changes

```bash
npm run test
npm run lint
npm run build
```

### 6. Commit Your Changes

```bash
git commit -m "feat: add amazing feature"
```

Follow our [commit message conventions](#commit-messages).

### 7. Push to Your Fork

```bash
git push origin feature/amazing-feature
```

### 8. Open a Pull Request

Go to GitHub and click "New Pull Request."

## Commit Messages

We follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

### Types

| Type | Description |
|------|-------------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `style` | Formatting, no code change |
| `refactor` | Code restructuring |
| `test` | Adding tests |
| `chore` | Maintenance |

### Examples

```
feat(voice): add voice-to-quest support
fix(dashboard): correct XP calculation bug
docs: update API reference
refactor(auth): simplify token validation
```

## Code Style

### TypeScript/JavaScript

- Use TypeScript for all new code
- Follow ESLint rules
- Use Prettier for formatting
- Prefer functional components

```typescript
// ✅ Good
export function QuestCard({ quest }: QuestCardProps) {
  return (
    <div className="rounded-lg p-4">
      <h3>{quest.title}</h3>
    </div>
  );
}

// ❌ Avoid
export class QuestCard extends React.Component {
  render() {
    return <div>{this.props.quest.title}</div>;
  }
}
```

### CSS/Tailwind

- Use Tailwind CSS classes
- Follow mobile-first approach
- Keep custom CSS minimal

```tsx
// ✅ Good
<div className="p-4 md:p-6 lg:p-8">

// ❌ Avoid
<div style={{ padding: '16px' }}>
```

### File Structure

```
src/
├── components/
│   ├── ComponentName/
│   │   ├── index.ts
│   │   ├── ComponentName.tsx
│   │   └── ComponentName.test.tsx
├── lib/
│   └── featureName/
│       ├── index.ts
│       └── utils.ts
└── app/
    └── pageName/
        └── page.tsx
```

## Pull Request Guidelines

### Before Submitting

- [ ] Code passes all tests
- [ ] Code passes linting
- [ ] Code is properly typed
- [ ] Documentation updated (if needed)
- [ ] Commit messages follow convention

### PR Description Template

```markdown
## Description
Brief description of changes.

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
How did you test these changes?

## Screenshots
If applicable, add screenshots.
```

### Review Process

1. Automated checks run (CI)
2. Code review by maintainers
3. Address feedback
4. Approval and merge

## Development Setup

See [Development Setup](development-setup.md) for detailed instructions.

## Questions?

- Open a GitHub issue
- Join our Discord (coming soon)
- Email: dev@crella.ai

---

{% hint style="success" %}
**Thank you** for contributing to Cortex Arena! Every contribution matters.
{% endhint %}
