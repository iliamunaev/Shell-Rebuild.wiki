## echo

```bash
echo Hello, World!
echo -n No Newline
echo -nnnnnn Hello
echo -nTest Invalid Flag
echo "Multiple  spaces" "  between" "  words"
echo -n ""
echo -n
echo "" -n ""
echo "Hello, World!" | cat
echo "Hello, World!" | wc -c
echo "Hello, World!" | grep "World"
echo "Hello, World!" | grep "world"
echo "Hello, World!" | tr '[:lower:]' '[:upper:]'
echo -n "No Newline" | cat -e
```
---
## cd
- #### ENOENT No such file or directory 
```bash
cd nonexist/
```
```bash
#output
bash: cd: nonexist/: No such file or directory
```
- #### EACCES Permission denied
```bash
mkdir test && chmod 000 test/
cd test/
```
```bash
#output
bash: cd: test/: Permission denied
```
- #### ENOTDIR Not a directory
```bash
touch test.txt
cd test.txt 
```
```bash
#output
bash: cd: test.txt: Not a directory
```
- #### ENAMETOOLONG Filename too long
```bash
LONG_PATH=$(printf 'a%.0s' {1..5000})  # Create a long path
cd "/tmp/$LONG_PATH"
```
```bash
#output
bash: /tmp/aaaa... aaaa: File name too long
```
- #### ELOOP Too many levels of symbolic links
```bash
ln -s loop_dir loop_dir  # Create a symlink pointing to itself
cd loop_dir
```
```bash
#output
bash: cd: loop_dir: Too many levels of symbolic links
```
---

## export
- #### Case 1
```bash
export TEMP="
> d"
```

```bash
#output
export | grep TEMP
declare -x TEMP="
```
- #### Case 2
```bash
export TEMP
```
```bash
#output 1
export | grep TEMP
declare -x TEMP
```

```bash
#output 2
echo "$TEMP"

```
- #### Case 3
```bash
export TEMP=
```

```bash
#output
export | grep TEMP
declare -x TEMP=""
```
- #### Case 4
```bash
export TEMP=42 abc
```

```bash
#output
export | grep TEMP
declare -x TEMP="42"
```

- #### Case 4
```bash
export +TEMP=42
```
```bash
#output
bash: export: `+TEMP=42': not a valid identifier
```
- #### Case 5
```bash
export 88TEMP=42
```
```bash
#output
bash: export: `88TEMP=42': not a valid identifier
```
- #### Case 6
```bash
export T EMP=42
```
```bash
export | grep T
```
```bash
#output
...
declare -x T
...
```



```bash
export MYVAR="Hello"
echo $MYVAR
export MYVAR="New Value"
echo $MYVAR
export
export EMPTYVAR=
echo $EMPTYVAR
export VAR_WITH_SPACE="Hello World"
echo $VAR_WITH_SPACE
export 123INVALID="Invalid"
export =INVALID
export = "NO_NAME"
export "NO_EQUAL_SIGN"
export MYVAR="Hello" | env | grep MYVAR
export MYVAR="New Value" | echo $MYVAR
export | grep PATH
export A="one" B="two" | env | grep "A\|B"
```
## pwd
```bash
pwd
pwd -L
pwd -P
pwd --help
pwd | cat
pwd | tr '/' '-'
pwd | wc -c

```

## unset
```bash
unset MYVAR
echo $MYVAR
unset DOES_NOT_EXIST
echo $?
unset PATH
echo $PATH
export TEST="123" | echo $TEST
unset TEST | echo $TEST
unset PATH | env | grep PATH

```
## env
```bash
env
env | grep HOME
env -i
env --help
env PATH=/usr/bin env | grep PATH
export TEST_ENV="test_value"
env | grep TEST_ENV
unset TEST_ENV
env | grep TEST_ENV
env | sort
env | grep PATH
env | wc -l
env | cut -d= -f1
```
## exit
```bash
exit
exit 42
exit 0
exit -1
exit 255
exit 256
exit 999999999999999999999
exit "string"
exit 5 10
exit --
exit -9223372036854775808
exit 9223372036854775808
exit | echo "This should not print"
echo "Before exit" | exit
exit 42 | echo "Exit code should be 42"

```
##  Edge Cases & Mixed Built-in Tests
```bash
(cd / && pwd)
(export TEMP_VAR="temporary"; echo $TEMP_VAR; unset TEMP_VAR; echo $TEMP_VAR)
export A="one" B="two" C="three"
echo $A $B $C
unset A B C
echo $A $B $C
export "VAR SPACE"="value with spaces"
echo $'VAR SPACE'
echo $?
export A=1 B=2 C=3
unset A B C
env | grep "A\|B\|C"
cd /tmp && pwd && cd - && pwd
exit 127
echo "hello" | tr '[:lower:]' '[:upper:]' | rev
ls | grep minishell | wc -l
echo "one two three" | awk '{print $2}'
cat /etc/passwd | head -5 | tail -1
export VAR="test" | env | grep VAR
pwd | sed 's/home/ROOT/'
echo "This is a test" | tee file.txt | cat
```
