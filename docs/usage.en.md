# mcp_file MCP Tool User Guide

## 1. Overview
mcp_file is a local MCP server that performs file read/write, search, tag management, download, and command execution under a specified root directory. Communication uses standard input and standard output.

On any OS, MCP paths are slash-separated and begin with `/`, such as `/docs/notes.md`. Actual file operations are resolved inside the root directory specified by `--root_dir`.

## 2. Recommended agent environment setup

### Common
1. Specify an absolute path in `command`, and specify the root directory used by the agent in `--root_dir` within `args`.
2. Specify `env` as needed.
3. A configuration file can be specified with `--config` in `args`. If not specified, `mcp_config.json` in the same directory as the executable is used. See Section 4 for configuration details.

### Windows
On Windows, create the MCP root directory on a local drive and place the agent's working files under that root. The server executable and its DLLs may be placed in a separate folder.

1. Create a folder on any drive, for example `D:\sandbox`. The location can be anywhere; choose it according to your environment and use case.
2. Place `mcpsv_file.exe` and its dependent DLLs in an appropriate folder. They do not need to be under the mcp_file `--root_dir`.
3. Required DLLs must be placed in the same folder as the executable.
4. If `run_cmd` resolves shells or tools from PATH, add PATH to `env` in the MCP client configuration. **System and user environment PATH values are not inherited.**
5. Built-in commands such as `dir` cannot be used (access is denied), and many commands such as `where` are unavailable. Provide alternative commands if needed.
6. UNC paths and network drives cannot be used as the root directory.

#### Example
```mermaid
treeView
    sandbox/
        bin ## Place executables (commands, etc.) used by the agent
        opt ## Place executables used by the agent that are not suitable for bin
        lib
        share
            docs
            work
                projects ## Project folders
```

### Linux
On Linux, we recommend treating the MCP root directory as a chroot environment for the user. The shell and commands used by the agent through `run_cmd` must be installed or placed by the user inside the root directory. It is possible to let the agent install them depending on the environment configuration, but this is not recommended.

1. As an example, create `/srv/sandbox` as the root directory.
2. Because the server runs in an unshare environment, commands and libraries such as `/bin/sh`, `ls`, `cat`, and `grep` must be prepared under the root as needed. Building a standard chroot environment is the easiest approach.
   - For example, on Ubuntu 24.04 using debootstrap:
```bash
sudo apt update
sudo apt install -y debootstrap schroot
sudo mkdir -p /srv/sandbox
sudo debootstrap --arch amd64 --include=ca-certificates,apt,wget,sudo noble /srv/sandbox
sudo chroot /srv/sandbox /bin/bash
```
3. Place the server executable in any appropriate location.
4. The Linux sandbox uses user/mount/PID namespaces. On environments where unprivileged user namespaces are disabled, policy configuration may be required.
   - Temporary policy setting (Ubuntu):
```text
sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0
```

## 3. Startup and MCP client configuration
Start the server as follows:

```sh
./mcpsv_file --root_dir /srv/sandbox
```

Short form:

```sh
./mcpsv_file -r /srv/sandbox
```

If `--root_dir` is omitted, the `MCP_ROOT_DIR` environment variable is used. If that is also unset, the current directory is used.

Example MCP client configuration:

```json
{
  "mcpServers": {
    "localFile": {
      "command": "/absolute/path/to/mcpsv_file",
      "args": ["--root_dir", "/path/to/mcp-root"]
    }
  }
}
```

On Windows, specify the absolute path to `mcpsv_file.exe` in `command`, and the root directory on a local drive in `args`.

## 4. Configuration file
The server reads `mcp_config.json` inside the root directory. If it does not exist, it checks the directory containing the executable. You can specify another configuration file with `--config FILE`. If using the bundled example, copy `mcp_config.example.json` to the root and create the tag database directory.

```sh
mkdir -p /srv/sandbox/.mcp/
cp mcp_config.example.json /srv/sandbox/.mcp/mcp_config.json
```

The configuration file limit is 1 MiB. If an item is missing or invalid, the default value is used.

| Setting | Default | Description |
| --- | ---: | --- |
| tag_file_path | .mcp/mcp_tags.json | Root-relative path to the tag database. Create the parent directory first. |
| max_read_file_size_bytes | 104857600 | Maximum size read into memory by read_file and edit_file (100 MiB). |
| max_download_file_size_bytes | 209715200 | Maximum downloadable size (200 MiB). |
| download_timeout_seconds | 30 | Default download timeout. |
| max_download_timeout_seconds | 300 | Maximum timeout that can be specified for download_file. |
| ca_bundle_path | unset | CA certificate bundle inside the root, specified as an MCP absolute path. |
| search_timeout_seconds | 25 | Search time limit in seconds. Search stops on timeout and returns incomplete results with retry guidance. |
| search_max_results | 100 | Default number of results for search_files. |
| search_max_results_limit | 1000 | Maximum number of results that can be specified for search_files. |
| search_max_output_size_bytes | 1048576 | Maximum search response size (1 MiB). |
| tree_default_depth | 3 | Default depth for get_directory_tree. |
| tree_max_depth | 32 | Maximum tree depth. |
| tree_max_entries | 5000 | Maximum number of tree entries. |
| tree_max_output_size_bytes | 131072 | Maximum tree response size (128 KiB). |
| run_cmd_timeout_seconds | 30 | Default run_cmd timeout. |
| max_run_cmd_timeout_seconds | 300 | Maximum run_cmd timeout. |
| max_run_cmd_output_size_bytes | 1048576 | Maximum command output size (1 MiB). |

When specifying `ca_bundle_path` for TLS downloads, place the certificate bundle inside the root. For example, `/etc/ssl/certs/ca-certificates.crt` refers to a file at the same MCP path under the root. If unset, libcurl's default certificate lookup is used.

## 5. Paths and security

- MCP paths must begin with `/`, such as `/docs/notes.md`. Native absolute paths, UNC paths, drive-letter paths, and paths that escape the root cannot be used for file operations.
- On Linux, the server enters user/mount/PID namespaces and makes the selected directory the process root. In the recommended environment, this root directory is treated like a chroot environment, and the user prepares the shell and commands used by `run_cmd` under the root. Because the server inspects processes inside the PID namespace, it mounts procfs read-only at `/proc`. If the mount point does not exist, it creates a `proc` directory under the selected root.
- On Windows, the server starts an AppContainer child process that can access the selected root and the executable location. ACL entries added to the root-specific AppContainer profile remain after the server exits.
- On Windows, place the root on a local drive. Network shares and network drives are not supported.
- `download_file` requires outbound Internet access. On Windows, the AppContainer is granted an outbound Internet capability for this tool.
- `run_cmd` executes commands inside the sandbox and applies timeout and output limits. Use it only with trusted MCP clients and users.

## 6. Provided tools and usage

For all tools, `path`, `source`, `destination`, and `filename` must be MCP virtual paths beginning with `/`. Do not use native Windows absolute paths or UNC paths. Command arguments are not path-converted, so use native paths inside commands.

### File operations
- `read_file`: Reads `path`. Use `start_line`/`end_line` for a range and `include_line_numbers` for line numbers. Non-UTF-8 or binary content is returned as Base64.
- `stat_file`: Returns the size, modification time, and text line count of `path`.
- `write_file`: Writes `content` to `path`, overwriting an existing file.
- `create_file`: Creates a new file at `path`. Fails if the file already exists.
- `edit_file`: Replaces lines `start_line` through `end_line` in `path` with `new_content`. Use `old_content` or `old_content_hash` for diff verification.
- `delete_file`: Deletes the file or empty directory at `path`.
- `copy_file`: Copies `source` to `destination`.
- `move_file`: Moves `source` to `destination`.
- `create_directory`: Creates a directory at `path`.
- `get_directory_tree`: Returns a tree under `path`. You can specify `depth` and `include_hidden_directories`.

### Search
- `search_files`: Searches file names and contents under `path` for `pattern`. `pattern` is a literal string match, not a regular expression. You can specify `depth`, `recursive`, `case_sensitive`, and `max_results`.
- `search_string_in_file`: Returns the start and end line numbers of each `search_string` match in the file at `path`.

### Tags
- `tag_file`: Adds tags to `path`. `mode` can be `add`, `set`, or `replace`. Normally use `add`.
- `batch_tag_file`: Applies tags to multiple files in one operation.
- `get_tags`: With `type: file`, returns all tags for a file. With `type: tag`, finds files associated with a tag.
- `delete_tag`: With `type: file`, removes selected tags. With `type: all_tags`, removes all tags.

### Network and commands
- `download_file`: Downloads from `url` to `filename`. You can specify `timeout_seconds`.
- `run_cmd`: Executes `command` inside the sandbox. `path` is the working directory, and `timeout_seconds` sets the limit.

## 7. Search limits and result verification

`search_files` has a default depth of 3. The maximum depth is controlled by the `tree_max_depth` setting. `recursive: false` takes precedence over depth settings. Directories whose names begin with a dot are excluded by default.

Search stops when `search_timeout_seconds` is reached and returns a completion status in the result. `status` is either `complete` or `limit_exceeded`; truncation reasons include `timeout`, `output_limit`, and `max_results`. Because limits may not be visible from the result text alone, check the entire tool response.

If search results are not valid UTF-8, the first text element is returned as Base64 and `encoding` is set to `base64`. This can occur especially on Windows. If you provide a decoding tool that the agent can use and note this in AGENTS.md or similar, the agent can inspect the results. Even without a tool, some agents may still read it, so configure this according to your environment.

## 8. Execution results and retries

Responses include `resultType` directly under `result`. If both sides declare the extension `io.github.stshm.mcp-file/execution-outcome`, `complete` means the result is finalized, `pending` means a failure that can be guaranteed to have left no changes to the target, and `unknown` means whether changes occurred cannot be guaranteed and verification is required before retrying. `isError` separately indicates whether an error occurred.

A `run_cmd` timeout is reported as `complete`, with `timed_out` and any output already obtained. Clients that do not support the extension receive only the standard `complete` status. See `EXECUTION_OUTCOME.md` for details.
