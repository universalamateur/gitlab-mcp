# GitLab MCP

![Project logo](./logo.png)

I used this fork to contribute search, pipeline management and label management to [GitLab MCP](https://gitlab.com/fforster/gitlab-mcp), an open-source Model Context Protocol server maintained by Florian Forster and contributors.

## What I contributed

| What you can do from an MCP client | Upstream merge request | First upstream release |
| --- | --- | --- |
| Search across GitLab or narrow the search to a group or project | [!253](https://gitlab.com/fforster/gitlab-mcp/-/merge_requests/253) | [v1.34.0](https://gitlab.com/fforster/gitlab-mcp/-/releases/v1.34.0) |
| List, inspect, create, retry and cancel pipelines | [!254](https://gitlab.com/fforster/gitlab-mcp/-/merge_requests/254) | [v1.35.0](https://gitlab.com/fforster/gitlab-mcp/-/releases/v1.35.0) |
| Manage project and group labels | [!255](https://gitlab.com/fforster/gitlab-mcp/-/merge_requests/255) | [v1.38.0](https://gitlab.com/fforster/gitlab-mcp/-/releases/v1.38.0) |

This fork’s `main` branch includes search and pipeline management. For labels, use [upstream releases](https://gitlab.com/fforster/gitlab-mcp/-/releases) from v1.38.0 onwards.

To find or report a problem, open [Work items in the upstream project](https://gitlab.com/fforster/gitlab-mcp/-/work_items).

> [!warning]
> ⚠️ This is an unofficial project.
> It is not endorsed or supported by GitLab Inc. and is not recommended for use in production environments.

---

The documentation below describes the snapshot in this fork.

## Overview

GitLab MCP implements the [Model Context Protocol](https://github.com/anthropics/model-context-protocol) for GitLab, allowing AI assistants like Claude to access and manipulate GitLab resources. This integration enables Claude to work with:

- Work Items (Epics, Issues, Tasks)
- Merge Requests
- Pipelines and Jobs
- Discussions and Notes
- Projects
- Repository Files and Directories
- Snippets
- User information

## Installation

See [Installation in the upstream README](https://gitlab.com/fforster/gitlab-mcp/-/blob/main/README.md#installation) for Homebrew, binaries, source builds and Docker.

## Authentication

_gitlab-mcp_ offers two authentication methods:

- OAuth2 Token (preferred)
- Personal Access Token (PAT)

If both an OAuth token file and a PAT are present, the OAuth token will be used.

If you want to use a PAT despite having an OAuth token file, you can disable the OAuth authentication using the `--oauth=false` flag.

### OAuth2 Token

Run `gitlab-mcp auth` to generate an OAuth2 token.
This is the preferred method because it expires in a few days, reducing the risk of your token being exposed or misused.

```bash
# Run the OAuth flow to obtain tokens
$ gitlab-mcp auth
Please visit the following URL to authorize the application:
https://gitlab.com/oauth/device?user_code=WDJB-MJHT

Waiting to retrieve an access token...
Success.
```

The command prints an authentication URL.
Follow the link and authorize the application to complete the flow.
_gitlab-mcp_ will automatically detect when you have completed the OAuth flow and will then store the access token in a file.

### Personal Access Token

Alternatively, _gitlab-mcp_ can use a personal access token for authentication.
Generate one from your [GitLab User Settings](https://gitlab.com/-/user_settings/personal_access_tokens) with the `api` scope, or `read_api` for read-only access.

Once created, ensure the token is available to _gitlab-mcp_ in the environment variable `GITLAB_TOKEN`.

### Self-Managed GitLab Instances

Authentication with self-managed GitLab instances is described in [How to use gitlab-mcp with self-managed GitLab instances](docs/self-managed.md).

## Usage with Claude Desktop

To use the GitLab MCP server with Claude Desktop, add the following to your Claude Desktop configuration file:

### Using the binary

```json
{
  "mcpServers": {
    "GitLab": {
      "command": "/opt/homebrew/bin/gitlab-mcp"
    }
  }
}
```

### Using Docker

```json
{
  "mcpServers": {
    "GitLab": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "--pull=always",
        "-e", "GITLAB_TOKEN",
        "registry.gitlab.com/fforster/gitlab-mcp:latest"
      ],
      "env": {
        "GITLAB_TOKEN": "your_gitlab_token"
      }
    }
  }
}
```

**Explanation:**

- `-i` is required so Docker keeps `STDIN` open.
- `--rm` cleans up the container when *gitlab-mcp* exits.
- `--pull=always` ensures that Docker downloads the latest version of *gitlab-mcp* before running.
- `-e GITLAB_TOKEN` exports the `GITLAB_TOKEN` environment variable to *gitlab-mcp*.

### Config file location

The configuration file is typically located at:
- macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
- Linux: `~/.config/Claude/claude_desktop_config.json`
- Windows: `%APPDATA%\Claude\claude_desktop_config.json`

### Environment Variables

GitLab MCP supports the following environment variables:

- **`GITLAB_TOKEN`**: Your GitLab personal access token with `api` (or `read_api` for read-only) scope.
  Prefer to create an OAuth token using `gitlab-mcp auth` instead, which does not require any configuration via environment variables.
- **`GITLAB_URL`**: GitLab instance URL (defaults to `https://gitlab.com/api/v4`).
  - Must use HTTPS scheme for security
  - Example: `https://gitlab.example.com`
  - Will be overridden by the `--base-url` flag if both are specified

You can provide these environment variables in one of two ways:

1. **Directly in the configuration**, by adding an `env` section to the configuration:

   ```json
   {
     "mcpServers": {
       "GitLab": {
         "command": "/opt/homebrew/bin/gitlab-mcp",
         "env": {
           "GITLAB_TOKEN": "your_gitlab_token",
           "GITLAB_URL": "https://gitlab.example.com"
         }
       }
     }
   }
   ```

2. **Via shell initialization files**, where your `.bashrc` or similar file sets the environment variables:

   ```json
   {
     "mcpServers": {
       "GitLab": {
         "command": "/bin/bash",
         "args": [
           "-c",
           "/opt/homebrew/bin/gitlab-mcp"
         ]
       }
     }
   }
   ```

## Supported Tools

| Tool Name | Description |
|-----------|-------------|
| `cancel_pipeline` | Cancel a running pipeline |
| `complete_all_todo_items` | Marks all pending todo items for the current user as done |
| `complete_todo_item` | Marks a single pending todo item as done |
| `create_commit` | Create a commit that adds, updates, moves or deletes files |
| `create_epic` | Creates a new GitLab epic |
| `create_issue` | Creates a new GitLab issue |
| `create_merge_request` | Open a merge request from an existing branch |
| `create_pipeline` | Create a new pipeline for a branch or tag, optionally with variables |
| `create_snippet` | Create a new snippet |
| `delete_snippet` | Delete a snippet |
| `discussion_add_note` | Adds a new note (i.e. a reply) to an existing discussion thread |
| `discussion_delete_note` | Deletes a note from a discussion thread |
| `discussion_list` | Lists all discussions for a GitLab resource |
| `discussion_modify_note` | Modifies an existing note in a discussion thread |
| `discussion_new` | Creates a new discussion thread on a GitLab resource |
| `discussion_new_with_position` | Start a discussion on a specific line in a merge request diff |
| `discussion_resolve` | Resolves or unresolves a discussion thread in a merge request |
| `download_job_artifacts_file` | Download a single artifact file from a job |
| `download_job_log` | Download a log file for a specific job |
| `edit_epic` | Updates an existing GitLab epic |
| `edit_issue` | Updates an existing GitLab issue. You can modify the issue's title, description, and metadata, and close/reopen issues. |
| `edit_merge_request` | Update a merge request, including its title, description, reviewers, labels or state |
| `get_epic_links` | GetEpicLinks gets all child epics of an epic |
| `get_group` | Fetches information about a GitLab group |
| `get_issues_closed_on_merge` | Get all the issues that would be closed by merging the provided merge request |
| `get_job` | Get a single job of a project |
| `get_merge_request_approvals` | Get approvals for a merge request |
| `get_merge_request_commits` | Get all commits associated with a merge request |
| `get_merge_request_dependencies` | Get merge request dependencies |
| `get_merge_request_participants` | Get a list of merge request participants |
| `get_merge_request_reviewers` | Get a list of merge request reviewers |
| `get_merge_request` | Get a single merge request |
| `get_pipeline` | Get a single pipeline by ID |
| `get_project` | Get a single project |
| `get_repository_file_contents` | Get the contents of a single file from the repository |
| `get_snippet_content` | Get the raw content of a snippet |
| `get_snippet` | Returns the metadata of a snippet, such as title and description. File content is not returned |
| `get_user_status` | Get a user's status |
| `get_user` | Get information about a specific user or the current user. In particular, this tool can be used to resolve a username to an ID. |
| `get_work_item` | Get a work item (e.g. epic, issue, task) |
| `issue_time_tracking` | Updates time tracking information for an issue, such as the time estimate and spent time. |
| `list_all_snippets` | List all snippets the user has access to |
| `list_downstream_pipelines` | Get a list of downstream pipeline triggers for a pipeline |
| `list_draft_notes` | Returns a list of draft notes for the merge request |
| `list_epic_issues` | Returns a list of issues assigned to the provided epic |
| `list_group_epics` | Get all epics for a specific group |
| `list_group_issues` | Get a list of a group's issues |
| `list_group_merge_requests` | Get all merge requests for this group |
| `list_issues` | Lists GitLab issues |
| `list_merge_request_diffs` | Get a list of merge request diff versions |
| `list_merge_request_pipelines` | Get a list of merge request pipelines |
| `list_merge_requests_related_to_issue` | Get all merge requests that are related to the specified issue |
| `list_pipeline_jobs` | Get a list of jobs for a pipeline |
| `list_project_issues` | Get a list of a project's issues |
| `list_project_merge_requests` | Get all merge requests for this project |
| `list_project_pipelines` | Get a list of pipelines for a project |
| `list_projects` | Get a list of GitLab projects |
| `list_repository_directory` | Get a list of repository files and directories in a project |
| `list_subgroups` | Get a list of subgroups in a GitLab group |
| `list_user_events` | Get events for users between |
| `list_user_merge_requests` | Get all merge requests authored by or assigned to a user for review |
| `list_user_snippets` | List snippets owned by the current user |
| `list_user_todos` | Get all todos for the current user, with optional filtering by state (pending, done) and a limit on the number returned (default 100). |
| `retry_job` | Retry a single job of a project |
| `retry_pipeline` | Retry all failed jobs in a pipeline |
| `search` | Search GitLab resources globally or within a group or project |
| `set_user_status` | Set the current user's status |
| `trigger_manual_job` | Trigger a manual job for a project |
| `update_snippet` | Update an existing snippet |

## Example Usage

Once configured, you can ask Claude to interact with your GitLab instance:

- "Prioritize the open issues assigned to me."
- "List the merge requests I need to review."
- "Add a comment to issue #42 suggesting a possible solution."
- "Summarize the discussion of issue #123 in the `my-project` project."
- "Create a new snippet with the code I just shared."
- "What epics are currently open in the `my-group` group?"
- "Please explain why the pipeline of merge request !456 failed."
- "How do I use the MCP server according to the `README.md` file in the `fforster/gitlab-mcp` GitLab project."
- "On GitLab, what have reprazent and ffoster been working on between 2025-04-28
  and 2025-05-02?"
- "List all of my pending todos."
- "List the latest 100 completed todos."

## Streaming HTTP support

> [!warning]
> Streaming HTTP support in _gitlab-mcp_ is still experimental and not ready for production use.
>
> Limitations:
>
> - Only personal access tokens are supported for authentication, which can be stolen and misused by the server operator

_gitlab-mcp_ has experimental support for the streaming HTTP transport.
This allows you to use the GitLab MCP server with other applications that support the MCP protocol over HTTP.

Using the MCP server via HTTP decouples the client and server processes, allowing you to restart or upgrade the server without affecting the client.
Eventually _gitlab-mcp_ may support multi-tenant installations, enabling multiple users to connect to a single server instance.
For the time being, this is very strongly discouraged because we only support personal access tokens as an authentication mechanism, which can easily be stolen and misused by the server operator.

### Start the server

To start _gitlab-mcp_ in Streaming HTTP mode, you need to specify the `--transport http` flag.
The server listens on the address specified by the `--listen-addr` flag (default `:8080`).

Use the `--tls-cert` and `--tls-key` flags to enable TLS support.

```sh
$ ./gitlab-mcp --transport http --listen-addr localhost:3001
2025/07/04 23:34:04 Listening on localhost:3001 (without TLS)
```

### Connect to the server

Please follow your IDE's or application's documentation to configure the MCP server with streaming HTTP transport.

The MCP server listens to the `/mcp` endpoint. With the above example, you would configure the IDE or application to connect to `http://localhost:3001/mcp`.

> [!caution]
> Only send Personal Access Tokens to the _gitlab-mcp_ server if you trust it completely (i.e. you're running it yourself).
> The server operator can easily steal your access token and act as you on GitLab.

> [!caution]
> Do not send Personal Access Tokens over unencrypted network connections.
> Ensure to use an HTTPS URL, or use the local loopback address, e.g. `localhost`, `::1`, or `127.0.0.1`.

_gitlab-mcp_ requires the `Private-Token` HTTP header to be set to your GitLab personal access token for authentication.
If the header is missing, a `401 Unauthorized` response is returned.

## License

This project is licensed under the MIT License - see the LICENSE file for details.
