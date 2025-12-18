# Push to Multiple Git Remotes

## Option 1: Add Push URL to Existing Remote

Add a second push URL to your `origin` remote:

```bash
git remote set-url --add --push origin https://github.com/user/second-repo.git
```

> Note: This replaces the original push URL, so add it back:

```bash
git remote set-url --add --push origin https://github.com/user/original-repo.git
```

Now `git push origin main` pushes to both repos.

## Option 2: Separate Remotes

Create a second remote and push to each:

```bash
git remote add second https://github.com/user/second-repo.git
git push origin main && git push second main
```

## Option 3: Custom Multi-Push Remote

Create a dedicated remote for pushing to multiple repos:

```bash
git remote add all https://github.com/user/original-repo.git
git remote set-url --add --push all https://github.com/user/original-repo.git
git remote set-url --add --push all https://github.com/user/second-repo.git
git push all main
```

## Verify Configuration

```bash
git remote -v
```
