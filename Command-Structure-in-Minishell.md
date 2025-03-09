## Command Structure in Minishell

### Enum `e_redir_type`

- **R_INPUT** (`<`): Redirects standard input from a file.
- **R_OUTPUT** (`>`): Redirects standard output to a file.
- **R_APPEND** (`>>`): Redirects standard output in append mode.
- **R_HEREDOC** (`<<`): Reads input until a specified delimiter is found.

```c
typedef enum e_redir_type
{
	R_INPUT,    // "<"
	R_OUTPUT,   // ">"
	R_APPEND,   // ">>"
	R_HEREDOC   // "<<"
} t_redir_type;
```

---

### Struct `s_redir`

- **type**: Specifies the type of redirection.
- **filename**: Stores the filename for `R_INPUT`, `R_OUTPUT`, or `R_APPEND`, or the delimiter string for `R_HEREDOC`.
- **expand**: A flag indicating whether to expand variables.

```c
typedef struct s_redir
{
	t_redir_type type;
	char        *filename;
	bool        expand;
} t_redir;
```

---

### Struct `s_cmd`

- **argv**: NULL-terminated array of command arguments.
- **binary**: Binary from `PATH` environment for `execve()`.
- **in_redir**: Pointer to input redirection struct, if any.
- **out_redir**: Pointer to output redirection struct, if any.
- **next**: Pointer to the next command in a pipeline.
- **minishell**: Pointer to the shell structure.
- **in_pipe**: Boolean flag indicating if the command is part of a pipeline.

```c
typedef struct s_cmd
{
	char      **argv;
	char      *binary;
	t_redir   *in_redir;
	t_redir   *out_redir;
	struct s_cmd *next;
	t_mshell  *minishell;
	bool      in_pipe;
} t_cmd;
```

---

## Examples

### Example 1: Single Command with No Redirection

```bash
ls -l
```

```c
cmd->argv[0] = "ls";
cmd->argv[1] = "-l";
cmd->argv[2] = NULL;

cmd->in_redir = NULL;
cmd->out_redir = NULL;

cmd->next = NULL;
```

### Example 2: Single Command with One Input Redirection

```bash
grep "hive" < input.txt
```

```c
cmd->argv[0] = "grep";
cmd->argv[1] = "hive";
cmd->argv[2] = NULL;

cmd->in_redir->type = R_INPUT;
cmd->in_redir->filename = "input.txt";

cmd->next = NULL;
```

### Example 3: Pipeline of Two Commands with Redirections

```bash
cat file1 > out.txt | grep "Error" >> log.txt
```

```c
// cmd1: "cat file1 > out.txt"
cmd1->argv[0] = "cat";
cmd1->argv[1] = "file1";
cmd1->argv[2] = NULL;

cmd1->out_redir->type = R_OUTPUT;
cmd1->out_redir->filename = "out.txt";

// cmd2: "grep 'pattern' >> log.txt"
cmd2->argv[0] = "grep";
cmd2->argv[1] = "pattern";
cmd2->argv[2] = NULL;

cmd2->out_redir->type = R_APPEND;
cmd2->out_redir->filename = "log.txt";

// Link commands for the pipeline
cmd1->next = cmd2;
cmd2->next = NULL;
```

