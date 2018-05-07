## 1. Introduction
___
This program implements a simple user-level command line interpreter.(also called shell)

## 2. Specification
___
#### This shell operates in basic three ways.
* User types command to the prompt.
* Shell creates a child process.
* Child process execute the command.

#### Shell can be run in two ways
* interactive mode : Prints "prompt" and user types in a command.
* batch mode : Shell is started by specifying a batch file on its command line. The batch file contains the list of commands that should be executed.

#### Commands
* Each line may contain multiple commands seperated with the ';' character.
* Each command seperated by ';' character be run simultaneously. It means that multiple processes run their command concurrently and parent process should wait all children before printing the next prompt.
* In both two modes, shell stops accepting new commands when it see the "quit" command or reaches the end of the input stream(ex. the end of file ofr user types *Ctrl+D*)


## 3. Implementation
___
#### Determine the mode
Determine the mode by the main's argument.
* No argument -> `interactive_mode();`
* Have argument ->`codebatch_mode(char * pathname);`

#### Parsing the command line : Variables
For parsing the command line and making them as an arguments of the function `execvp()`, we need the variables below
```C
char line[MAX_LINE_SIZE];
char * cmd_temp[MAX_CMD_LIST];
char * cmd_args[MAX_CMD_ARG];
```
* `line[MAX_LINE_SIZE]` : array for the 1 line.
    * line = "ls  ; ls -al; cat aa.txt;"

* `char * cmd_temp[MAX_CMD_LIST]` : array for the parsed commands.
    * cmd_temp[0] = "ls  ", cmd_temp[1] = " ls -al", cmd_temp[2] = " cat aa.txt"

* `char * cmd_args[MAX_CMD_ARG]` : array for the parsed single command. It is the argument of `execvp()`
    * `cmd_temp[0]`
        * `cmd_args[0]` = "ls", `cmd_args[1]` = NULL
    * `cmd_temp[1]`
        * `cmd_args[0]` = "ls", `cmd_args[1]` = "-al", `cmd_args[2]` = NULL
    * `cmd_temp[2]`
        * `cmd_args[0]` = "cat", `cmd_args[1]` = "aa.txt", `cmd_args[2]` = NULL

#### Parsing the command line : Functions

* `int parse_line(char * line, char ** cmd_temp, const char * delimeter)`
->  parse the line into cmd_temp by given delimeter and return the number of cmd_temps parsed by the line

```C
line[strlen(line)-1] = ' ';
line = trim(line);
cmd_temp[num_cmd_temp] = strtok(line, delimeter);
while(cmd_temp[num_cmd_temp] != NULL)
    cmd_temp[++num_cmd_temp] = strtok(NULL, delimeter);
```


* `for loop`
->  erase " " in `cmd_temps`' side. If one `cmd_temp` is *"quit"* , turn off the process

```C
for(int i=0 ; i<num_cmd_temp ; i++){
    char * temp = trim(cmd_temp[i]);
    strcpy(cmd_temp[i], temp);
    if(!strcmp(cmd_temp[i], "quit"))
        exit(0);
}
```

* `void parse_cmd_temp(char * cmd_temp, char ** cmd_args, const char * delimeter)`
->  parse the cmd_temp into cmd_args by given delimeter and return nothing

```C
cmd_args[i] = strtok(cmd_temp, " ");
while(cmd_args[i] != NULL)
    cmd_args[++i] = strtok(NULL, delimeter);
```

## 4. Limitations
___
This shell can execute limited number of commands at once. If user want to execute more commands, user should modify the constants below.
```C
#define MAX_LINE_SIZE 100
#define MAX_CMD_LIST 100
#define MAX_CMD_ARG 100
```

## 5. Reference
___
Some of the source code(`ltrim(char*s)`, `rtrim(char*s)`, `trim(char*s)`) are referred from the below website.

*reference* : http://mwultong.blogspot.com/2007/06/c-trim-ltrim-rtrim.html
