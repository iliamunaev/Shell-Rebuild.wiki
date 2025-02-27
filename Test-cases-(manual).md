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
```
## cd
```bash
cd
pwd
cd /tmp
pwd
cd ..
pwd
mkdir -p testdir && cd testdir && pwd && cd .. && rmdir testdir && pwd
cd /doesnotexist
echo $?
cd ~
pwd
cd -
pwd
```
## pwd
```bash
pwd
pwd -L
pwd -P
pwd --help
```
## export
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
```
## unset
```bash
unset MYVAR
echo $MYVAR
unset DOES_NOT_EXIST
echo $?
unset PATH
echo $PATH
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
```


