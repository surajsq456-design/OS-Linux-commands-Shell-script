# OS-Linux-commands-Shell-scripting
Operating systems Lab exercise
# Linux commands-Shell scripting
Linux commands-Shell scripting

# AIM:
To practice Linux Commands and Shell Scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

### Step 2:

Execute the following commands

### Step 3:

Testing the commands for the desired output. 

# COMMANDS:
### Create the following files file1, file2 as follows:
cat > file1
```
chanchal singhvi
c.k. shukla
s.n. dasgupta
sumit chakrobarty
^d
```
cat > file2
```
anil aggarwal
barun sengupta
c.k. shukla
lalit chowdury
s.n. dasgupta
^d
```
### Display the content of the files
cat < file1
## OUTPUT
<img width="626" height="182" alt="583728775-91ae81f4-c082-4078-aedf-5544c12f47a3" src="https://github.com/user-attachments/assets/9292308a-14b0-4e96-9f96-43a47588f67c" />



cat < file2
## OUTPUT
<img width="655" height="206" alt="583728908-3a49e9ac-04ac-42e9-b97e-0dc127dc47b1" src="https://github.com/user-attachments/assets/3a6fc4ec-38ce-40f9-b33a-03c8db894764" />


# Comparing Files
cmp file1 file2
## OUTPUT
 <img width="575" height="79" alt="583729059-1981146b-bc29-4587-b47b-01761b3ee899" src="https://github.com/user-attachments/assets/68c6693f-e760-444b-9d83-cea1e11f7f0f" />

comm file1 file2
 ## OUTPUT
<img width="579" height="204" alt="583729212-febd505c-dafc-4505-8779-e7cd12d71edb" src="https://github.com/user-attachments/assets/8abf74f2-255d-4c27-b755-16c061332aec" />

 
diff file1 file2
## OUTPUT
<img width="680" height="314" alt="583729254-90297aff-ad18-43f6-b109-cf0476860af8" src="https://github.com/user-attachments/assets/1c47e5d2-6c34-46de-904a-f923f6d7fb44" />


#Filters

### Create the following files file11, file22 as follows:

cat > file11
```
Hello world
This is my world
^d
```
cat > file22
```
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
^d
```


cut -c1-3 file11
## OUTPUT

<img width="626" height="112" alt="583729601-d865e337-b17a-4909-81c7-e271ad0b2142" src="https://github.com/user-attachments/assets/e55f73b0-78c7-4b78-96ae-36d7923c70eb" />



cut -d "|" -f 1 file22
## OUTPUT
<img width="655" height="129" alt="583729634-984f291d-106d-4c2c-bc65-0d63060cd79a" src="https://github.com/user-attachments/assets/492aa0c6-2721-4cc4-b389-37b4a1021baf" />



cut -d "|" -f 2 file22
## OUTPUT
<img width="633" height="123" alt="583729656-757ce4b8-4bbf-40a8-a0bd-0b13470b543c" src="https://github.com/user-attachments/assets/7e85d14b-19a2-40e4-8751-5dc783dec589" />


cat < newfile 
```
Hello world
hello world
^d
````
cat > newfile 
Hello world
hello world
 
grep Hello newfile 
## OUTPUT

<img width="566" height="74" alt="583729801-278a8a0e-bb30-4b9f-bc8d-65f6965e5909" src="https://github.com/user-attachments/assets/7cdee078-007c-4531-8662-535dda82c9ce" />


grep hello newfile 
## OUTPUT

<img width="566" height="74" alt="583729812-c6c23a37-a837-444c-aa49-9b42cf922b7b" src="https://github.com/user-attachments/assets/e13387c5-2ba7-4e4b-9868-197772d8ceac" />



grep -v hello newfile 
## OUTPUT

<img width="588" height="70" alt="583729845-7d71c6ed-9992-47bf-992e-838ec811af45" src="https://github.com/user-attachments/assets/fa46fac3-97d5-4e89-99a5-ffbba17102b6" />


cat newfile | grep -i "hello"
## OUTPUT

<img width="588" height="70" alt="583729845-7d71c6ed-9992-47bf-992e-838ec811af45" src="https://github.com/user-attachments/assets/6daa9b89-ceba-4837-a6aa-72edcf6ca8bd" />



cat newfile | grep -i -c "hello"
## OUTPUT

<img width="573" height="74" alt="583729987-6acc6a82-bccb-4997-b6bd-8c0af6862007" src="https://github.com/user-attachments/assets/395f2459-8509-43e4-97bf-e95c73533522" />



grep -R ubuntu /etc
## OUTPUT
<img width="804" height="590" alt="583730381-fec37585-beb6-4f91-8f5b-895137f7b52a" src="https://github.com/user-attachments/assets/ba22e697-211f-464d-87ab-7e6b5b27a59c" />



grep -w -n world newfile   
## OUTPUT

<img width="565" height="96" alt="583730431-614dbf53-c937-493f-9b71-6e87f6ca86dc" src="https://github.com/user-attachments/assets/ab82479e-7fe7-4b0d-8499-e501a1388e68" />

cat < newfile 
```
Hello world
hello world
Linux is world number 1
Unix is predecessor
Linux is best in this World
^d
```

cat > newfile
```
Hello world
hello world
Linux is world number 1
Unix is predecessor
Linux is best in this World
^d
 ```
egrep -w 'Hello|hello' newfile 
## OUTPUT
<img width="534" height="96" alt="583730772-b48bbd9e-3ef6-443b-9e32-07901ec7ffa6" src="https://github.com/user-attachments/assets/17a06585-7dfb-49e9-be39-751092be0765" />



egrep -w '(H|h)ello' newfile 
## OUTPUT
<img width="542" height="87" alt="583730834-d43e2c78-7c86-4c76-b8b5-60ac69ccb37c" src="https://github.com/user-attachments/assets/e6205388-6949-4887-8b5f-fca0af5b01e5" />



egrep -w '(H|h)ell[a-z]' newfile 
## OUTPUT


<img width="570" height="101" alt="583730894-25470d12-9291-4afc-9007-9d3e636fac66" src="https://github.com/user-attachments/assets/da6beca9-dfe5-438f-953b-e2ba2323b43d" />


egrep '(^hello)' newfile 
## OUTPUT
<img width="553" height="68" alt="583730963-a1fcb258-d8f9-4fc9-877c-10a4a6e70256" src="https://github.com/user-attachments/assets/8933d600-836a-4230-8e73-22589bac92cd" />



egrep '(world$)' newfile 
## OUTPUT

<img width="541" height="92" alt="583730998-77b8dbd1-92d2-490f-b1d6-1961582ac0cd" src="https://github.com/user-attachments/assets/929a9ec4-948a-4bd9-8ca4-694e14f91f0a" />


egrep '(World$)' newfile 
## OUTPUT

<img width="556" height="85" alt="583740200-ba3f446d-030e-4dd8-ac1b-810046800ed0" src="https://github.com/user-attachments/assets/eac5876e-4887-4db4-957d-8df89ad29a89" />

egrep '((W|w)orld$)' newfile 
## OUTPUT

<img width="614" height="127" alt="583740244-84c0604f-804c-4ef2-9967-8f860afa07e0" src="https://github.com/user-attachments/assets/eafbd611-575f-4c2a-b6d1-0b565b1da6e4" />


egrep '[1-9]' newfile 
## OUTPUT
<img width="568" height="80" alt="583740264-10e295d8-0f90-4b69-997a-5006aa55c22b" src="https://github.com/user-attachments/assets/0f704972-149a-4ee9-a822-07705fdede6c" />



egrep 'Linux.*world' newfile 
## OUTPUT
<img width="513" height="66" alt="583740287-cb276a22-1bd2-4699-80f5-7a332cb3ea7f" src="https://github.com/user-attachments/assets/b871a20a-ea21-4ab5-a93c-603301747dbe" />


egrep 'Linux.*World' newfile 
## OUTPUT
<img width="540" height="76" alt="583740320-9c9fc5f9-5d88-4e05-abd8-df24ff6fa0ef" src="https://github.com/user-attachments/assets/1950ef26-156d-4e08-b949-69fa939f467c" />

egrep l{2} newfile
## OUTPUT

<img width="531" height="110" alt="583740394-126d1c0b-23d7-42b4-97c8-087180d9b299" src="https://github.com/user-attachments/assets/e45d9614-e90f-4e5b-b47e-a6a17203f4b5" />



egrep 's{1,2}' newfile
## OUTPUT 
<img width="610" height="126" alt="583740429-03614509-2d69-48b8-ac66-0c7b1a9b7ca0" src="https://github.com/user-attachments/assets/ec063ff0-861b-4c52-af9f-2b8612d0aae1" />


cat > file23
```
1001 | Ram | 10000 | HR
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
1005 | Sam |  5000 | HR
1004 | Sit |  7000 | Dev
1003 | Joe |  7000 | Developer
1001 | Ram | 10000 | HR
^d
```


sed -n -e '3p' file23
## OUTPUT

<img width="573" height="73" alt="583740630-5f3df474-4f35-4b2b-b5bf-9c9e79eee20e" src="https://github.com/user-attachments/assets/00672db1-ab87-4732-9e3c-0ef87308b76a" />


sed -n -e '$p' file23
## OUTPUT
<img width="535" height="73" alt="583740671-def15c66-38ae-4df8-8e5b-64a4bbf0d83f" src="https://github.com/user-attachments/assets/9c28f4bc-2fc7-405b-80a0-c7175e7c2ac0" />



sed  -e 's/Ram/Sita/' file23
## OUTPUT

<img width="542" height="268" alt="583740708-d6286fbb-b5e1-4cea-9848-1b802c18ae5a" src="https://github.com/user-attachments/assets/d6b7117a-1bcc-4d07-a18d-00e642c46a80" />


sed  -e '2s/Ram/Sita/' file23
## OUTPUT
<img width="550" height="272" alt="583740747-a07aa8b8-139c-48c5-a5bd-c88a56f5b01a" src="https://github.com/user-attachments/assets/2ce713b6-73d2-4e30-8c2e-777c6c9479b7" />



sed  '/tom/s/5000/6000/' file23
## OUTPUT

<img width="541" height="283" alt="583740770-16428be5-4dc1-409c-a8b1-ea502b588933" src="https://github.com/user-attachments/assets/1aa236cb-d702-41ab-94e0-8c09bbe2b8ab" />


sed -n -e '1,5p' file23
## OUTPUT

<img width="543" height="177" alt="583740793-9005135d-d1de-4ad8-b229-6c349515e41d" src="https://github.com/user-attachments/assets/8724e5d1-b11c-4603-942f-992d3358ee23" />


sed -n -e '2,/Joe/p' file23
## OUTPUT
<img width="537" height="125" alt="583740816-19ace75e-7d4b-4c8e-a5c2-aec5a94e6dcc" src="https://github.com/user-attachments/assets/54f9b65b-a6d7-477a-948e-8aaed8433a75" />




sed -n -e '/tom/,/Joe/p' file23
## OUTPUT

<img width="527" height="103" alt="583740847-ffb06054-f1aa-4458-994a-d9d9b4d8371f" src="https://github.com/user-attachments/assets/03e54807-fb54-495a-9d66-275a4b3e034c" />


seq 10 
## OUTPUT
<img width="533" height="295" alt="583741206-f50b8ffc-9d08-47b3-8f14-126e2e42bee3" src="https://github.com/user-attachments/assets/437f9912-a774-407e-b162-dde10ee661ee" />



seq 10 | sed -n '4,6p'
## OUTPUT

<img width="533" height="295" alt="583741206-f50b8ffc-9d08-47b3-8f14-126e2e42bee3" src="https://github.com/user-attachments/assets/e1890a30-8190-4b75-92fc-5abbdeb81dda" />


seq 10 | sed -n '2,~4p'
## OUTPUT
<img width="530" height="125" alt="583741376-c571de12-af4c-42de-811b-9f9a78ec2962" src="https://github.com/user-attachments/assets/fb4cc8d4-e5b7-481b-b4a5-8e99dee2826b" />



seq 3 | sed '2a hello'
## OUTPUT

<img width="519" height="154" alt="583741394-c32ca07b-1087-487f-aaac-0ce56aa967f4" src="https://github.com/user-attachments/assets/d158cc32-75d5-4412-bc92-ccea82497539" />


seq 2 | sed '2i hello'
## OUTPUT
<img width="528" height="124" alt="583741428-ec6aff8f-8987-4cfa-aa3f-37a2136a6274" src="https://github.com/user-attachments/assets/0aef025a-b2b6-4ba8-8069-d37b3f1b487e" />


seq 10 | sed '2,9c hello'
## OUTPUT

<img width="587" height="129" alt="583741446-621384ae-6795-4f92-bfba-d9a3fcc6ea60" src="https://github.com/user-attachments/assets/149e2199-da2b-440b-9344-929933ad9d8a" />

sed -n '2,4{s/^/$/;p}' file23
## OUTPUT

<img width="524" height="125" alt="583741483-eacd5a2e-3c82-4238-921d-e8f5e844b53c" src="https://github.com/user-attachments/assets/c28d468e-8503-491c-a99c-3b3f179b38c2" />


sed -n '2,4{s/$/*/;p}' file23

<img width="532" height="132" alt="583741549-00127c98-0ab7-409b-9a32-50a1bbd6f9ce" src="https://github.com/user-attachments/assets/cf5a59cd-c942-41e2-9b25-3297895c91e3" />

#Sorting File content
cat > file21
```
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
1005 | Sam |  5000 | HR
1004 | Sit |  7000 | Dev
``` 
sort file21
## OUTPUT

<img width="598" height="146" alt="583741627-a5391da5-8013-48b2-8e3c-df1c029bff40" src="https://github.com/user-attachments/assets/f0be22ec-99c5-472b-bd44-3a311d49c5a7" />

cat > file22
```
1001 | Ram | 10000 | HR
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
1005 | Sam |  5000 | HR
1004 | Sit |  7000 | Dev
``` 
uniq file22
## OUTPUT
<img width="572" height="157" alt="583741719-c1b8666a-1f93-49a7-866f-766a5c9fa006" src="https://github.com/user-attachments/assets/8816ea14-d493-45b8-9e48-f82b4ce9ec7f" />



#Using tr command

cat file23 | tr [:lower:] [:upper:]
 ## OUTPUT
<img width="555" height="274" alt="583741894-25b679e9-44b7-464a-a45a-d1c2ffbb988d" src="https://github.com/user-attachments/assets/9863f2cc-b4ef-47c8-914b-f615064c2f1c" />

cat < urllist.txt
```
www. yahoo. com
www. google. com
www. mrcet.... com
^d
 ```
cat > urllist.txt
```
www. yahoo. com
www. google. com
www. mrcet.... com
 ```
cat urllist.txt | tr -d ' '
 ## OUTPUT

<img width="521" height="135" alt="583742429-dc95dd9d-8e9e-47c4-a36e-85a4343b12fb" src="https://github.com/user-attachments/assets/79f4fee8-48b0-4088-aaa4-03be7c47dcf3" />

 
cat urllist.txt | tr -d ' ' | tr -s '.'
## OUTPUT


<img width="544" height="121" alt="583742458-f388b4fa-058b-481d-92e6-dd9486e64cf1" src="https://github.com/user-attachments/assets/3a30fe7b-43bf-4247-999a-cea7025ce215" />

#Backup commands
tar -cvf backup.tar *
## OUTPUT

<img width="798" height="568" alt="583742509-42b7696e-1b7e-43b1-ab7e-63269a01d0b1" src="https://github.com/user-attachments/assets/83353eac-3497-450b-8059-df86c5f0b441" />

mkdir backupdir
 
mv backup.tar backupdir

cd backupdir
 
tar -tvf backup.tar
## OUTPUT
<img width="793" height="605" alt="583742555-1678bb76-6364-4126-955a-e3e019459b46" src="https://github.com/user-attachments/assets/8b8decae-a243-4049-8c8a-c882ba2aa839" />


tar -xvf backup.tar
## OUTPUT
<img width="784" height="565" alt="583742599-12200b14-87b6-46f9-9d18-ac6da518efd1" src="https://github.com/user-attachments/assets/14b834c6-c99d-4e2e-8496-25783affe833" />

gzip backup.tar

ls .gz
## OUTPUT
 
gunzip backup.tar.gz
## OUTPUT

 
# Shell Script
```
echo '#!/bin/sh' > my-script.sh
echo 'echo Hello World‘; exit 0 >> my-script.sh
```
chmod 755 my-script.sh
./my-script.sh
## OUTPUT

 
cat << stop > herecheck.txt
```
hello in this world
i cant stop
for this non stop movement
stop
```

cat herecheck.txt
## OUTPUT
<img width="419" height="125" alt="583742727-1138a50e-9f80-45ae-91c9-abe2fd673cdb" src="https://github.com/user-attachments/assets/56c86fba-9515-4adb-83bf-e1e7e9a00bf3" />


cat < scriptest.sh 
```bash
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
 ```

cat scriptest.sh 
```bash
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
```
 
chmod 777 scriptest.sh
 
./scriptest.sh 1 2 3

## OUTPUT

<img width="548" height="72" alt="583743083-6704505f-e3b2-41e2-986e-bd6262ca6b6f" src="https://github.com/user-attachments/assets/c826cb42-3ee8-470f-ac1e-5e9a844b0f7d" />
 
ls file1
## OUTPUT
<img width="548" height="72" alt="583743083-6704505f-e3b2-41e2-986e-bd6262ca6b6f" src="https://github.com/user-attachments/assets/c826cb42-3ee8-470f-ac1e-5e9a844b0f7d" />
echo $?
## OUTPUT 
<img width="423" height="76" alt="583743121-d4a53c44-c908-4c55-b9de-fbf5f64f3f38" src="https://github.com/user-attachments/assets/6c782fe4-7152-4930-95d7-bed88b75f275" />

./one
bash: ./one: Permission denied
 
echo $?
## OUTPUT 
 <img width="423" height="76" alt="583743121-d4a53c44-c908-4c55-b9de-fbf5f64f3f38" src="https://github.com/user-attachments/assets/e068b32d-8268-4c44-a827-e460dfbcb89f" />

abcd
 
echo $?
 ## OUTPUT
<img width="423" height="76" alt="583743121-d4a53c44-c908-4c55-b9de-fbf5f64f3f38" src="https://github.com/user-attachments/assets/4fcc0789-d6a7-48ed-a7d8-9a6ed49d2ee7" />


 
# mis-using string comparisons

cat < strcomp.sh 
```bash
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
```

cat strcomp.sh 
```bash
\#!/bin/bash
val1=baseball
val2=hockey
if [ $val1 \> $val2 ]
then
echo "$val1 is greater than $val2"
else
echo "$val1 is less than $val2"
fi
```
##OUTPUT

<img width="404" height="296" alt="583743280-684c224b-50ad-4bfb-b8c3-71b326068ebf" src="https://github.com/user-attachments/assets/dc499776-599f-438d-8e65-7b134637d4f3" />


chmod 755 strcomp.sh
 
./strcomp.sh 
## OUTPUT


# check file ownership
cat < psswdperm.sh 
```bash
\#!/bin/bash
if [ -O /etc/passwd ]
then
echo “You are the owner of the /etc/passwd file”
else
echo “Sorry, you are not the owner of the /etc/passwd file”
fi
^d
```

cat psswdperm.sh 
```bash
/#!/bin/bash
if [ -O /etc/passwd ]
then
echo “You are the owner of the /etc/passwd file”
else
echo “Sorry, you are not the owner of the /etc/passwd file”
fi
 ```
./psswdperm.sh
## OUTPUT
<img width="462" height="71" alt="583743455-c9a0fb37-fe87-4587-826f-c06140cb9430" src="https://github.com/user-attachments/assets/0b73d670-30f5-44c9-83fc-b6e8a1362ba5" />

# check if with file location
cat>ifnested.sh 
```bash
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
```
cat ifnested.sh 
```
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
```

./ifnested.sh 
## OUTPUT

<img width="539" height="502" alt="583743551-1b3b646a-5cb1-40fb-b67b-c713276c05c0" src="https://github.com/user-attachments/assets/7da1e9f7-bedd-4a7e-a4c8-8f9ca3e30184" />


# using numeric test comparisons
cat > iftest.sh 
```bash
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
```


cat iftest.sh 
```bash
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
```

$ chmod 755 iftest.sh
 
$ ./iftest.sh 
##OUTPUT
<img width="611" height="397" alt="583743761-da6afb47-e77b-45fd-942b-0b41ccb822dd" src="https://github.com/user-attachments/assets/71c8bc8b-24b6-47e0-b295-60b1e821a8e7" />

# check if a file
cat > ifnested.sh 
```bash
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
```

cat ifnested.sh 
```bash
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
```

$ chmod 755 ifnested.sh
 
$ ./ifnested.sh 
##OUTPUT
<img width="602" height="497" alt="583743860-264de70f-c76a-42dd-ae5b-ec17901a051a" src="https://github.com/user-attachments/assets/6a26290e-bfa6-464c-861a-7573fd9aab1f" />

# looking for a possible value using elif
cat elifcheck.sh 
```bash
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
```

$ chmod 755 elifcheck.sh
 
$ ./elifcheck.sh 
## OUTPUT
<img width="485" height="65" alt="542347238-c6be5203-16a7-4284-a859-594fa8140825" src="https://github.com/user-attachments/assets/cc277c01-3617-499b-8f99-155727e97bc3" />


# testing compound comparisons
cat> ifcompound.sh 
```bash
\#!/bin/bash
if [ -d $HOME ] && [ -w $HOME ]
then
echo "The file exists and you can write to it"
else
echo "I cannot write to the file"
fi
```
$ chmod 755 ifcompound.sh
$ ./ifcompound.sh 
## OUTPUT
<img width="510" height="65" alt="542347457-75d8b021-3cdf-4109-9777-894d6b2a4120" src="https://github.com/user-attachments/assets/ceff3d04-7d90-427a-8432-8a391db644d9" />

# using the case command
cat >casecheck.sh 
```bash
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
```
$ chmod 755 casecheck.sh 
 
$ ./casecheck.sh 
 
cat > whiletest
```bash
#!/bin/bash
#while command test
var1=10
while [ $var1 -gt 0 ]
do
echo $var1
var1=$[ $var1 - 1 ]
done
```
$ chmod 755 whiletest.sh
 
$ ./whiletest.sh
 
 
cat untiltest.sh 
```bash
\#using the until command
var1=100
until [ $var1 -eq 0 ]
do
echo $var1
var1=$[ $var1 - 25 ]
done
``` 
$ chmod 755 untiltest.sh
 
 
 
cat forin1.sh 
```bash
\#!/bin/bash
\#basic for command
for test in Alabama Alaska Arizona Arkansas California Colorado
do
echo The next state is $test
done
 ```
 
$ chmod 755 forin1.sh
 
 
cat forin2.sh 
```bash
\#!/bin/bash
\# another example of how not to use the for command
for test in I don't know if this'll work
do
echo “word:$test”
done
 ```
 
$ chmod 755 forin2.sh
 
cat forin2.sh 
```bash
\#!/bin/bash
\# another example of how not to use the for command
for test in I don't know if this'll work
do
echo “word:$test”
done
```
$ chmod 755 forin2.sh
 
$ ./forin2.sh 
 
cat forin3.sh 
```bash
\#!/bin/bash
\# another example of how not to use the for command
for test in I don\'t know if "this'll" work
do
echo "word:$test"
done
```
$ ./forin3.sh 
 
cat forin1.sh 
```bash
#!/bin/bash
# basic for command
for test in Alabama Alaska Arizona Arkansas California Colorado
do
echo The next state is $test
done
```
$ chmod 755 forin1.sh

## OUTPUT
<img width="510" height="65" alt="542347457-75d8b021-3cdf-4109-9777-894d6b2a4120" src="https://github.com/user-attachments/assets/61f2ea5b-e904-41f4-8a3f-bd51a808240f" />

cat forinfile.sh 
```bash
#!/bin/bash
# reading values from a file
file="cities"
for state in `cat $file`
do
echo "Visit beautiful $file“
done
```
$ chmod 777 forinfile.sh
$ cat cities
Hyderabad
Alampur
Basara
Warangal
Adilabad
Bhadrachalam
Khammam

## OUTPUT
<img width="494" height="232" alt="542348375-639bfd2f-a015-4d79-832c-640a3e2a41e5" src="https://github.com/user-attachments/assets/280ba27f-ece0-4851-91c9-1aba969b9372" />


cat forctype.sh 
```bash
#!/bin/bash
# testing the C-style for loop
for (( i=1; i <= 5; i++ ))
do
echo "The value of i is $i"
done
````
$ chmod 755 forctype.sh
$ ./forctype.sh 
## OUTPUT
<img width="516" height="133" alt="542348919-b03b3e1e-9dd4-47c1-b528-560e2164d6d7" src="https://github.com/user-attachments/assets/b803a7fc-0c29-4eb2-882a-4a2315663d33" />

cat forctype1.sh 
```bash
#!/bin/bash
# multiple variables
for (( a=1, b=5; a <= 5; a++, b-- ))
do
echo "$a - $b"
done
```
$ chmod 755 forctype.sh
$ ./forctype1.sh 
## OUTPUT
<img width="510" height="179" alt="542349252-ca3e3c4b-f685-4a46-ac4d-98bcf16e8248" src="https://github.com/user-attachments/assets/4b1e5c04-15a0-42cd-afcc-20d5ef64eae9" />

cat fornested1.sh 
```bash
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
```
$ chmod 755 fornested1.sh
 
$ ./fornested1.sh 
 ## OUTPUT
<img width="490" height="121" alt="542349535-03ec9560-ebf1-4902-ad52-e12da03ce1cb" src="https://github.com/user-attachments/assets/5464853b-8572-4339-a27a-d700c6c040b4" />

 
cat forbreak.sh 
```bash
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
```
## OUTPUT
<img width="531" height="161" alt="542349865-30e3e452-65de-4c2b-895e-20923ac1ef6e" src="https://github.com/user-attachments/assets/20f660b6-f268-4ce1-92b8-12120c187e4f" />

$ chmod 755 forbreak.sh
 
$ ./forbreak.sh 
 
cat forbreak.sh 
```bash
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
```

 
$ chmod 755 forcontinue.sh
 
$ ./forcontinue.sh 
## OUTPUT
 <img width="528" height="273" alt="542350298-f42fc582-e4b6-4cef-9978-595c994efc2c" src="https://github.com/user-attachments/assets/eb7ede51-ee22-4bfd-96e1-544e5339de9f" />

cat exread.sh 
```bash
#!/bin/bash
# testing the read command
echo -n "Enter your name: "
read name
echo "Hello $name, welcome to my program. "
 ```
 
$ chmod 755 exread.sh 
 
$ ./exread.sh 
## OUTPUT

<img width="491" height="141" alt="542350529-34f91df6-1bdc-4b02-b271-2d081371317a" src="https://github.com/user-attachments/assets/75947ef9-d853-4111-b4f0-47d96efbdf56" />

 cat exread1.sh
```bash
#!/bin/bash
# testing the read command
read -p "Enter your name: " name
echo "Hello $name, welcome to my program. “
``` 
$ chmod 755 exread1.sh 

## OUTPUT
<img width="503" height="132" alt="542350716-f397eba5-3d10-40d1-a8fe-e43968a76319" src="https://github.com/user-attachments/assets/b3adae26-7e77-45c1-8c57-eaf4b470ed76" />



$ ./exread1.sh 
 
cat funcex.sh
```bash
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
```
## OUTPUT
<img width="536" height="268" alt="542351023-0d73791e-a611-495b-a822-1facb51133fb" src="https://github.com/user-attachments/assets/61430a19-fde2-42c2-bfd6-cef8a20d123d" />

 ./funcex.sh 

 
 ./funcex.sh 1 2

 
cat argshift.sh
```bash
#!/bin/bash 
 while (( "$#" )); do 
  echo $1 
  shift 
done
```
$ chmod 777 argshift.sh

## OUTPUT
<img width="475" height="101" alt="542351352-7ff31a90-f5e8-4244-b9c1-d523d95c4ed0" src="https://github.com/user-attachments/assets/8e5dba1f-28d1-4025-90d9-5e4348c36e44" />

$ ./argshift.sh 1 2 3
 
 cat argshift1.sh
```bash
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
```
$ chmod 777 argshift.sh
## OUTPUT
$ ./argshift.sh 1 2 3
 
cat argshift.sh
```bash
#!/bin/bash 
set -x 
while (( "$#" )); do 
  echo $1 
  shift 
done
set +x
```
## OUTPUT
<img width="491" height="136" alt="542351578-e9d4487e-1847-424c-840d-a3b62edf34df" src="https://github.com/user-attachments/assets/55b39d74-9ad9-48e7-bd01-98461483022c" />

 ./argshift.sh 1 2 3
 
 
cat > nc.awk
```bash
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
 ```
cat>data.dat
```bash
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
```
awk -f nc.awk data.dat
## OUTPUT 
 <img width="475" height="55" alt="542354220-ed9ac30c-a577-44af-8c9a-2d6af037dba2" src="https://github.com/user-attachments/assets/e55c773c-1912-4049-8490-2346af13f04d" />

cat > palindrome.sh
```bash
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
```
## OUTPUT 
<img width="523" height="290" alt="542352792-f6f02550-9740-4e1a-9322-0b525fd3817d" src="https://github.com/user-attachments/assets/f9050cb7-771d-4fb8-b628-3d05cc47c8e5" />


# RESULT:
The Commands are executed successfully.
