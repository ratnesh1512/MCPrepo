# GitHub MCP Server

**Deprecation Notice:** Development for this project has been moved to GitHub in the http://github.com/github/github-mcp-server repo.

---

MCP Server for the GitHub API, enabling file operations, repository management, search functionality, and more.

### Features

- **Automatic Branch Creation**: When creating/updating files or pushing changes, branches are automatically created if they don't exist
- **Comprehensive Error Handling**: Clear error messages for common issues
- **Git History Preservation**: Operations maintain proper Git history without force pushing
- **Batch Operations**: Support for both single-file and multi-file operations
- **Advanced Search**: Support for searching code, issues/PRs, and users

## Tools

1. `create_or_update_file` - Create or update one file (owner, repo, path, content, message, branch, optional sha)
2. `search_repositories` - Search repositories (query, optional page, perPage)
3. `create_repository` - Create a repository (name, optional description, private, autoInit)
4. `get_file_contents` - Read a file or directory (owner, repo, path, optional branch)
5. `push_files` - Push multiple files in one commit (owner, repo, branch, files, message)
6. `create_issue` - Create an issue (owner, repo, title, optional body, assignees, labels, milestone)
7. `create_pull_request` - Create a pull request (owner, repo, title, head, base, optional body, draft, maintainer_can_modify)
8. `fork_repository` - Fork a repository (owner, repo, optional organization)
9. `create_branch` - Create a branch (owner, repo, branch, optional from_branch)
10. `list_commits` - List commits (owner, repo, optional page, per_page, sha)
11. `list_issues` - List issues with optional filters
12. `update_issue` - Update an issue
13. `add_issue_comment` - Add a comment to an issue
14. `search_code` - Search code across GitHub repositories
15. `search_issues` - Search issues and pull requests
16. `search_users` - Search GitHub users
17. `get_issue` - Get an issue
18. `get_pull_request` - Get a pull request
19. `list_pull_requests` - List pull requests
20. `create_pull_request_review` - Create a pull request review
21. `merge_pull_request` - Merge a pull request
22. `get_pull_request_files` - List files changed in a pull request
23. `get_pull_request_status` - Get combined status checks
24. `update_pull_request_branch` - Update a pull request branch
25. `get_pull_request_comments` - Get review comments
26. `get_pull_request_reviews` - Get pull request reviews

## Search Query Syntax

### Code Search
- `language:javascript`: filter by language
- `repo:owner/name`: search in a repository
- `path:app/src`: search in a path
- `extension:js`: filter by extension

### Issues Search
- `is:issue` or `is:pr`: filter by type
- `is:open` or `is:closed`: filter by state
- `label:bug`: filter by label
- `author:username`: filter by author

## License

This MCP server is licensed under the MIT License. See the repository LICENSE file.
