# Best Practices

Guidelines for getting the most out of Cortex Arena.

## Quest Management

### Writing Effective Quests

```markdown
✅ Good Quest:
"Build a user profile page with:
- Avatar upload (max 5MB, JPG/PNG)
- Edit form for name, email, bio
- Save button with loading state
- Error handling for failed uploads
- Mobile responsive design
Due: Friday. Priority: High"

❌ Poor Quest:
"Make profile page"
```

### Setting Priorities

| Priority | Use When |
|----------|----------|
| **Critical** | Production issue, customer impact |
| **High** | Blocking other work, tight deadline |
| **Medium** | Normal priority work |
| **Low** | Nice to have, no urgency |

### Quest Size

- **Ideal**: 2-8 hours of work
- **Too small** (<1 hour): Combine with related tasks
- **Too large** (>1 week): Break into sub-quests

## Working with Agents

### Clear Instructions

```markdown
✅ Good:
"Create API endpoint POST /api/v1/users
- Accept JSON: { name, email, role }
- Validate required fields
- Return created user with ID
- Include error responses"

❌ Vague:
"Make user API"
```

### Provide Context

Include relevant information:
- Related files and code
- Design references
- Technical constraints
- Dependencies

### Review Agent Output

Always verify before deploying:
- Code functionality
- Security considerations
- Edge cases
- Documentation

## Voice Features

### Recording Quality

For best transcription:
- Use quiet environment
- Speak clearly
- Use external microphone
- Keep recordings under 5 minutes

### Voice-to-Quest Tips

Say clearly:
- Priority ("high priority", "urgent")
- Deadline ("by Friday", "due tomorrow")
- Details (specific requirements)
- Assignee (if applicable)

## Dashboard Usage

### GLYPH Dashboard

- Use for activity monitoring
- Set up filters for relevant events
- Enable sound notifications

### Swarm Control

- Check agent status regularly
- Review pending approvals promptly
- Monitor agent workload

## Security

### API Keys

```bash
# ✅ Do
export CORTEX_API_KEY=sk_live_...

# ❌ Don't
const apiKey = "sk_live_..."; // In code
```

### Environment Variables

- Never commit `.env` files
- Use secrets management
- Rotate keys regularly

### Access Control

- Use minimum required permissions
- Review access periodically
- Remove unused accounts

## Performance

### Frontend

```typescript
// ✅ Good - Memoization
const ExpensiveComponent = memo(({ data }) => {
  const processed = useMemo(() => process(data), [data]);
  return <div>{processed}</div>;
});

// ❌ Poor - Re-renders on every update
const Component = ({ data }) => {
  const processed = process(data); // Recalculates every render
  return <div>{processed}</div>;
};
```

### API Calls

```typescript
// ✅ Good - Debounced search
const debouncedSearch = useMemo(
  () => debounce((query) => search(query), 300),
  []
);

// ❌ Poor - API call on every keystroke
const handleChange = (e) => search(e.target.value);
```

## Code Quality

### TypeScript

```typescript
// ✅ Good - Explicit types
interface Quest {
  id: string;
  title: string;
  status: 'pending' | 'active' | 'completed';
}

function getQuest(id: string): Promise<Quest> {
  return fetch(`/api/quests/${id}`).then(r => r.json());
}

// ❌ Poor - Any types
function getQuest(id: any): Promise<any> {
  return fetch(`/api/quests/${id}`).then(r => r.json());
}
```

### Error Handling

```typescript
// ✅ Good - Comprehensive error handling
try {
  const data = await fetchData();
  setData(data);
} catch (error) {
  if (error instanceof NetworkError) {
    showRetryMessage();
  } else {
    logError(error);
    showGenericError();
  }
}

// ❌ Poor - Silent failures
const data = await fetchData().catch(() => null);
```

## Documentation

### Code Comments

```typescript
// ✅ Good - Explains why
// Using debounce to prevent API spam during rapid typing
const debouncedSearch = debounce(search, 300);

// ❌ Poor - States obvious
// This function searches
function search() {}
```

### README Updates

Keep documentation updated when:
- Adding new features
- Changing configurations
- Updating dependencies
- Modifying APIs

---

{% hint style="success" %}
**Remember**: Following best practices leads to higher quality scores and more XP!
{% endhint %}
