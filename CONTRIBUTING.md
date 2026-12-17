# Contributing

## Git Hooks

Enable the repository hooks after cloning:

```bash
git config core.hooksPath tools/hooks
```

The hooks enforce Conventional Commits 1.0.0 (`commit-msg`) and block sensitive or client-specific data (`pre-commit` and `pre-push`).
