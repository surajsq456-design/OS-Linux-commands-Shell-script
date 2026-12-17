OS-Linux-commands-Shell-scripting
Operating systems Lab exercise

Linux commands-Shell scripting
Linux commands-Shell scripting

AIM:
To practice Linux Commands and Shell Scripting

DESIGN STEPS:
Step 1:
Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

Step 2:
Execute the following commands

Step 3:
Testing the commands for the desired output.

COMMANDS:
Create the following files file1, file2 as follows:
cat > file1

chanchal singhvi
c.k. shukla
s.n. dasgupta
sumit chakrobarty
^d
cat > file2

anil aggarwal
barun sengupta
c.k. shukla
lalit chowdury
s.n. dasgupta
^d
Display the content of the files
cat < file1

OUTPUT
583728775-91ae81f4-c082-4078-aedf-5544c12f47a3
cat < file2

OUTPUT
583728908-3a49e9ac-04ac-42e9-b97e-0dc127dc47b1
Comparing Files
cmp file1 file2

OUTPUT
583729059-1981146b-bc29-4587-b47b-01761b3ee899
comm file1 file2

OUTPUT
583729212-febd505c-dafc-4505-8779-e7cd12d71edb
diff file1 file2

OUTPUT
583729254-90297aff-ad18-43f6-b109-cf0476860af8
#Filters

Create the following files file11, file22 as follows:
cat > file11

Hello world
This is my world
^d
cat > file22

1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
^d
cut -c1-3 file11

OUTPUT
583729601-d865e337-b17a-4909-81c7-e271ad0b2142
cut -d "|" -f 1 file22

OUTPUT
583729634-984f291d-106d-4c2c-bc65-0d63060cd79a
cut -d "|" -f 2 file22

OUTPUT
583729656-757ce4b8-4bbf-40a8-a0bd-0b13470b543c
cat < newfile

Hello world
hello world
^d
cat > newfile Hello world hello world

grep Hello newfile

OUTPUT
583729801-278a8a0e-bb30-4b9f-bc8d-65f6965e5909
grep hello newfile

OUTPUT
583729812-c6c23a37-a837-444c-aa49-9b42cf922b7b
grep -v hello newfile

OUTPUT
583729845-7d71c6ed-9992-47bf-992e-838ec811af45
cat newfile | grep -i "hello"

OUTPUT
583729845-7d71c6ed-9992-47bf-992e-838ec811af45
cat newfile | grep -i -c "hello"

OUTPUT
583729987-6acc6a82-bccb-4997-b6bd-8c0af6862007
grep -R ubuntu /etc

OUTPUT
583730381-fec37585-beb6-4f91-8f5b-895137f7b52a
grep -w -n world newfile

OUTPUT
583730431-614dbf53-c937-493f-9b71-6e87f6ca86dc
cat < newfile

Hello world
hello world
Linux is world number 1
Unix is predecessor
Linux is best in this World
^d
cat > newfile

Hello world
hello world
Linux is world number 1
Unix is predecessor
Linux is best in this World
^d
egrep -w 'Hello|hello' newfile

OUTPUT
583730772-b48bbd9e-3ef6-443b-9e32-07901ec7ffa6
egrep -w '(H|h)ello' newfile

OUTPUT
583730834-d43e2c78-7c86-4c76-b8b5-60ac69ccb37c
egrep -w '(H|h)ell[a-z]' newfile

OUTPUT
583730894-25470d12-9291-4afc-9007-9d3e636fac66
egrep '(^hello)' newfile

OUTPUT
583730963-a1fcb258-d8f9-4fc9-877c-10a4a6e70256
egrep '(world$)' newfile

OUTPUT
583730998-77b8dbd1-92d2-490f-b1d6-1961582ac0cd
egrep '(World$)' newfile

OUTPUT
583740200-ba3f446d-030e-4dd8-ac1b-810046800ed0
egrep '((W|w)orld$)' newfile

OUTPUT
583740244-84c0604f-804c-4ef2-9967-8f860afa07e0
egrep '[1-9]' newfile

OUTPUT
583740264-10e295d8-0f90-4b69-997a-5006aa55c22b
egrep 'Linux.*world' newfile

OUTPUT
583740287-cb276a22-1bd2-4699-80f5-7a332cb3ea7f
egrep 'Linux.*World' newfile

OUTPUT
583740320-9c9fc5f9-5d88-4e05-abd8-df24ff6fa0ef
egrep l{2} newfile

OUTPUT
583740394-126d1c0b-23d7-42b4-97c8-087180d9b299
egrep 's{1,2}' newfile

OUTPUT
583740429-03614509-2d69-48b8-ac66-0c7b1a9b7ca0
cat > file23

1001 | Ram | 10000 | HR
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
1005 | Sam |  5000 | HR
1004 | Sit |  7000 | Dev
1003 | Joe |  7000 | Developer
1001 | Ram | 10000 | HR
^d
sed -n -e '3p' file23

OUTPUT
583740630-5f3df474-4f35-4b2b-b5bf-9c9e79eee20e
sed -n -e '$p' file23

OUTPUT
583740671-def15c66-38ae-4df8-8e5b-64a4bbf0d83f
sed -e 's/Ram/Sita/' file23

OUTPUT
583740708-d6286fbb-b5e1-4cea-9848-1b802c18ae5a
sed -e '2s/Ram/Sita/' file23

OUTPUT
583740747-a07aa8b8-139c-48c5-a5bd-c88a56f5b01a
sed '/tom/s/5000/6000/' file23

OUTPUT
583740770-16428be5-4dc1-409c-a8b1-ea502b588933
sed -n -e '1,5p' file23

OUTPUT
583740793-9005135d-d1de-4ad8-b229-6c349515e41d
sed -n -e '2,/Joe/p' file23

OUTPUT
583740816-19ace75e-7d4b-4c8e-a5c2-aec5a94e6dcc
sed -n -e '/tom/,/Joe/p' file23

OUTPUT
583740847-ffb06054-f1aa-4458-994a-d9d9b4d8371f
seq 10

OUTPUT
583741206-f50b8ffc-9d08-47b3-8f14-126e2e42bee3
seq 10 | sed -n '4,6p'

OUTPUT
583741206-f50b8ffc-9d08-47b3-8f14-126e2e42bee3
seq 10 | sed -n '2,~4p'

OUTPUT
583741376-c571de12-af4c-42de-811b-9f9a78ec2962
seq 3 | sed '2a hello'

OUTPUT
583741394-c32ca07b-1087-487f-aaac-0ce56aa967f4
seq 2 | sed '2i hello'

OUTPUT
583741428-ec6aff8f-8987-4cfa-aa3f-37a2136a6274
seq 10 | sed '2,9c hello'

OUTPUT
583741446-621384ae-6795-4f92-bfba-d9a3fcc6ea60
sed -n '2,4{s/^/$/;p}' file23

OUTPUT
583741483-eacd5a2e-3c82-4238-921d-e8f5e844b53c
sed -n '2,4{s/$/*/;p}' file23

583741549-00127c98-0ab7-409b-9a32-50a1bbd6f9ce
#Sorting File content cat > file21

1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
1005 | Sam |  5000 | HR
1004 | Sit |  7000 | Dev
sort file21

OUTPUT
583741627-a5391da5-8013-48b2-8e3c-df1c029bff40
cat > file22

1001 | Ram | 10000 | HR
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
1005 | Sam |  5000 | HR
1004 | Sit |  7000 | Dev
uniq file22

OUTPUT
583741719-c1b8666a-1f93-49a7-866f-766a5c9fa006
#Using tr command

cat file23 | tr [:lower:] [:upper:]

OUTPUT
583741894-25b679e9-44b7-464a-a45a-d1c2ffbb988d
cat < urllist.txt

www. yahoo. com
www. google. com
www. mrcet.... com
^d
cat > urllist.txt

www. yahoo. com
www. google. com
www. mrcet.... com
cat urllist.txt | tr -d ' '

OUTPUT
583742429-dc95dd9d-8e9e-47c4-a36e-85a4343b12fb
cat urllist.txt | tr -d ' ' | tr -s '.'

OUTPUT
583742458-f388b4fa-058b-481d-92e6-dd9486e64cf1
#Backup commands tar -cvf backup.tar *

OUTPUT
583742509-42b7696e-1b7e-43b1-ab7e-63269a01d0b1
mkdir backupdir

mv backup.tar backupdir

cd backupdir

tar -tvf backup.tar

OUTPUT
583742555-1678bb76-6364-4126-955a-e3e019459b46
tar -xvf backup.tar

OUTPUT
583742599-12200b14-87b6-46f9-9d18-ac6da518efd1
gzip backup.tar

ls .gz

OUTPUT
gunzip backup.tar.gz

OUTPUT
Shell Script
echo '#!/bin/sh' > my-script.sh
echo 'echo Hello World‘; exit 0 >> my-script.sh
chmod 755 my-script.sh ./my-script.sh

OUTPUT
cat << stop > herecheck.txt

hello in this world
i cant stop
for this non stop movement
stop
cat herecheck.txt

OUTPUT
583742727-1138a50e-9f80-45ae-91c9-abe2fd673cdb
cat < scriptest.sh

\#!/bin/sh
echo “File name is $0 ”
echo "File name is " `basename $0`
echo “First arg. is ” $1
echo “Second arg. is ” $2
echo “Third arg. is ” $3
echo “Fourth arg. is ” $4
echo 'The $@ is ' $@
echo 'The $\# is ' $1#
echo 'The $$ is ' $$
ps
^d
cat scriptest.sh

\#!/bin/sh
echo “File name is $0 ”
echo "File name is " `basename $0`
echo “First arg. is ” $1
echo “Second arg. is ” $2
echo “Third arg. is ” $3
echo “Fourth arg. is ” $4
echo 'The $@ is ' $@
echo 'The $\# is ' $\#
echo 'The $$ is ' $$
ps
chmod 777 scriptest.sh

./scriptest.sh 1 2 3

OUTPUT
583743083-6704505f-e3b2-41e2-986e-bd6262ca6b6f
ls file1

OUTPUT
583743083-6704505f-e3b2-41e2-986e-bd6262ca6b6f echo $? ## OUTPUT 583743121-d4a53c44-c908-4c55-b9de-fbf5f64f3f38
./one bash: ./one: Permission denied

echo $?

OUTPUT
583743121-d4a53c44-c908-4c55-b9de-fbf5f64f3f38
abcd

echo $?

OUTPUT
583743121-d4a53c44-c908-4c55-b9de-fbf5f64f3f38
mis-using string comparisons
cat < strcomp.sh

\#!/bin/bash
val1=baseball
val2=hockey
if [ $val1 \> $val2 ]
then
echo "$val1 is greater than $val2"
else
echo "$val1 is less than $val2"
fi
^d
cat strcomp.sh

\#!/bin/bash
val1=baseball
val2=hockey
if [ $val1 \> $val2 ]
then
echo "$val1 is greater than $val2"
else
echo "$val1 is less than $val2"
fi
##OUTPUT

583743280-684c224b-50ad-4bfb-b8c3-71b326068ebf
chmod 755 strcomp.sh

./strcomp.sh

OUTPUT
check file ownership
cat < psswdperm.sh

\#!/bin/bash
if [ -O /etc/passwd ]
then
echo “You are the owner of the /etc/passwd file”
else
echo “Sorry, you are not the owner of the /etc/passwd file”
fi
^d
cat psswdperm.sh

/#!/bin/bash
if [ -O /etc/passwd ]
then
echo “You are the owner of the /etc/passwd file”
else
echo “Sorry, you are not the owner of the /etc/passwd file”
fi
./psswdperm.sh

OUTPUT
583743455-c9a0fb37-fe87-4587-826f-c06140cb9430
check if with file location
cat>ifnested.sh

\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
^d
cat ifnested.sh

\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
./ifnested.sh

OUTPUT
583743551-1b3b646a-5cb1-40fb-b67b-c713276c05c0
using numeric test comparisons
cat > iftest.sh

\#!/bin/bash
val1=10
val2=11
if [ $val1 -gt 5 ]
then
echo “The test value $val1 is greater than 5”
fi
if [ $val1 -eq $val2 ]
then
echo “The values are equal”
else
echo “The values are different”
fi
^d
cat iftest.sh

\#!/bin/bash
val1=10
val2=11
if [ $val1 -gt 5 ]
then
echo “The test value $val1 is greater than 5”
fi
if [ $val1 -eq $val2 ]
then
echo “The values are equal”
else
echo “The values are different”
fi
$ chmod 755 iftest.sh

$ ./iftest.sh ##OUTPUT 583743761-da6afb47-e77b-45fd-942b-0b41ccb822dd

check if a file
cat > ifnested.sh

\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
^d
cat ifnested.sh

\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
$ chmod 755 ifnested.sh

$ ./ifnested.sh ##OUTPUT 583743860-264de70f-c76a-42dd-ae5b-ec17901a051a

looking for a possible value using elif
cat elifcheck.sh

\#!/bin/bash
if [ $USER = Ram ]
then
echo "Welcome $USER"
echo "Please enjoy your visit"
elif [ $USER = Rahim ]
then
echo "Welcome $USER"
echo "Please enjoy your visit"
elif [ $USER = Robert ]
then
echo "Special testing account"
elif [ $USER = gganesh ]
then
echo "$USER, Do not forget to logout when you're done"
else
echo "Sorry, you are not allowed here"
fi
$ chmod 755 elifcheck.sh

$ ./elifcheck.sh

OUTPUT
542347238-c6be5203-16a7-4284-a859-594fa8140825
testing compound comparisons
cat> ifcompound.sh

\#!/bin/bash
if [ -d $HOME ] && [ -w $HOME ]
then
echo "The file exists and you can write to it"
else
echo "I cannot write to the file"
fi
$ chmod 755 ifcompound.sh $ ./ifcompound.sh

OUTPUT
542347457-75d8b021-3cdf-4109-9777-894d6b2a4120
using the case command
cat >casecheck.sh

case $USER in
Ram | Robert)
echo "Welcome, $USER"
echo "Please enjoy your visit";;
Rahim)
echo "Special testing account";;
gganesh)
echo "$USER, Do not forget to log off when you're done";;
*)
echo "Sorry, you are not allowed here";;
esac
$ chmod 755 casecheck.sh

$ ./casecheck.sh

cat > whiletest

#!/bin/bash
#while command test
var1=10
while [ $var1 -gt 0 ]
do
echo $var1
var1=$[ $var1 - 1 ]
done
$ chmod 755 whiletest.sh

$ ./whiletest.sh

cat untiltest.sh

\#using the until command
var1=100
until [ $var1 -eq 0 ]
do
echo $var1
var1=$[ $var1 - 25 ]
done
$ chmod 755 untiltest.sh

cat forin1.sh

\#!/bin/bash
\#basic for command
for test in Alabama Alaska Arizona Arkansas California Colorado
do
echo The next state is $test
done
$ chmod 755 forin1.sh

cat forin2.sh

\#!/bin/bash
\# another example of how not to use the for command
for test in I don't know if this'll work
do
echo “word:$test”
done
$ chmod 755 forin2.sh

cat forin2.sh

\#!/bin/bash
\# another example of how not to use the for command
for test in I don't know if this'll work
do
echo “word:$test”
done
$ chmod 755 forin2.sh

$ ./forin2.sh

cat forin3.sh

\#!/bin/bash
\# another example of how not to use the for command
for test in I don\'t know if "this'll" work
do
echo "word:$test"
done
$ ./forin3.sh

cat forin1.sh

#!/bin/bash
# basic for command
for test in Alabama Alaska Arizona Arkansas California Colorado
do
echo The next state is $test
done
$ chmod 755 forin1.sh

OUTPUT
542347457-75d8b021-3cdf-4109-9777-894d6b2a4120
cat forinfile.sh

#!/bin/bash
# reading values from a file
file="cities"
for state in `cat $file`
do
echo "Visit beautiful $file“
done
$ chmod 777 forinfile.sh $ cat cities Hyderabad Alampur Basara Warangal Adilabad Bhadrachalam Khammam

OUTPUT
542348375-639bfd2f-a015-4d79-832c-640a3e2a41e5
cat forctype.sh

#!/bin/bash
# testing the C-style for loop
for (( i=1; i <= 5; i++ ))
do
echo "The value of i is $i"
done
$ chmod 755 forctype.sh $ ./forctype.sh

OUTPUT
542348919-b03b3e1e-9dd4-47c1-b528-560e2164d6d7
cat forctype1.sh

#!/bin/bash
# multiple variables
for (( a=1, b=5; a <= 5; a++, b-- ))
do
echo "$a - $b"
done
$ chmod 755 forctype.sh $ ./forctype1.sh

OUTPUT
542349252-ca3e3c4b-f685-4a46-ac4d-98bcf16e8248
cat fornested1.sh

#!/bin/bash
# nesting for loops
for (( a = 1; a <= 3; a++ ))
do
echo "Starting loop $a:"
for (( b = 1; b <= 3; b++ ))
do
echo " Inside loop: $b"
done
done
$ chmod 755 fornested1.sh

$ ./fornested1.sh

OUTPUT
542349535-03ec9560-ebf1-4902-ad52-e12da03ce1cb
cat forbreak.sh

#!/bin/bash
# breaking out of a for loop
for var1 in 1 2 3 4 5
do
if [ $var1 -eq 3 ]
then
break
fi
echo "Iteration number: $var1"
done
echo "The for loop is completed“
OUTPUT
542349865-30e3e452-65de-4c2b-895e-20923ac1ef6e
$ chmod 755 forbreak.sh

$ ./forbreak.sh

cat forbreak.sh

#!/bin/bash
# breaking out of a for loop
for var1 in 1 2 3 4 5
do
if [ $var1 -eq 3 ]
then
continue
fi
echo "Iteration number: $var1"
done
echo "The for loop is completed“
$ chmod 755 forcontinue.sh

$ ./forcontinue.sh

OUTPUT
542350298-f42fc582-e4b6-4cef-9978-595c994efc2c
cat exread.sh

#!/bin/bash
# testing the read command
echo -n "Enter your name: "
read name
echo "Hello $name, welcome to my program. "
$ chmod 755 exread.sh

$ ./exread.sh

OUTPUT
542350529-34f91df6-1bdc-4b02-b271-2d081371317a
cat exread1.sh

#!/bin/bash
# testing the read command
read -p "Enter your name: " name
echo "Hello $name, welcome to my program. “
$ chmod 755 exread1.sh

OUTPUT
542350716-f397eba5-3d10-40d1-a8fe-e43968a76319
$ ./exread1.sh

cat funcex.sh

#!/bin/bash
# trying to access script parameters inside a function
function func {
echo $[ $1 * $2 ]
}
if [ $# -eq 2 ]
then
value=`func $1 $2`
echo "The result is $value"
else
echo "Usage: badtest1 a b"
fi
OUTPUT
542351023-0d73791e-a611-495b-a822-1facb51133fb
./funcex.sh

./funcex.sh 1 2

cat argshift.sh

#!/bin/bash 
 while (( "$#" )); do 
  echo $1 
  shift 
done
$ chmod 777 argshift.sh

OUTPUT
542351352-7ff31a90-f5e8-4244-b9c1-d523d95c4ed0
$ ./argshift.sh 1 2 3

cat argshift1.sh

 #/bin/bash 
 # store arguments in a special array 
args=("$@") 
# get number of elements 
ELEMENTS=${#args[@]} 
 # echo each element in array  
# for loop 
for (( i=0;i<$ELEMENTS;i++)); do 
    echo ${args[${i}]} 
done
$ chmod 777 argshift.sh

OUTPUT
$ ./argshift.sh 1 2 3

cat argshift.sh

#!/bin/bash 
set -x 
while (( "$#" )); do 
  echo $1 
  shift 
done
set +x
OUTPUT
542351578-e9d4487e-1847-424c-840d-a3b62edf34df
./argshift.sh 1 2 3

cat > nc.awk

BEGIN{}
{
print len=length($0),"\t",$0 
wordcount+=NF
chrcnt+=len
}
END {
print "total characters",chrcnt 
print "Number of Lines are",NR
print "No of Words count:",wordcount
}
cat>data.dat

bcdfghj
abcdfghj
bcdfghj
ebcdfghj
bcdfghj
ibcdfghj
bcdfghj
obcdfghj
bcdfghj
ubcdfghj
awk -f nc.awk data.dat

OUTPUT
542354220-ed9ac30c-a577-44af-8c9a-2d6af037dba2
cat > palindrome.sh

#num=545
echo "Enter the number"
read num
s=0
rev=""
temp=$num
while [ $num -gt 0 ]
do
	# Get Remainder
	s=$(( $num % 10 ))
	# Get next digit
	num=$(( $num / 10 ))
	# Store previous number and
	# current digit in reverse
	rev=$( echo ${rev}${s} )
done
if [ $temp -eq $rev ];
then
	echo "Number is palindrome"
else
	echo "Number is NOT palindrome"
fi
OUTPUT
542352792-f6f02550-9740-4e1a-9322-0b525fd3817d
RESULT:
The Commands are executed successfully.
