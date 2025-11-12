
- if you know a command, but don’t know how to use it, try the **manual** ([man page](https://en.wikipedia.org/wiki/Man_page))by entering man
- if no man page the use the help command eg. help cd 


```
🟢 Bandit Level 1
- Goal: Read the file named 'readme' in home directory.
- Commands used:
    ls        # to list files
    cat readme   # to display password for next level
- Password for bandit1: 'ZjLjTmM6FvvyRnrb2rfNWOZOTa6ip5If'
```

## 🧭 Step 2: Make sure you're in the correct directory

Check where you are:
```bash
pwd
```
You should see:
```bash
/home/bandit1
```

If not, go there manually:
```bash
cd ~
```

---
## Bandit Level 1 → Level 2

```bash
🟢 Bandit Level 1 → Level 2  
- Goal: Read the file named `-` in home directory  
- Commands used:
  ls -l --  # to safely list all files
  find . -name "-" # to confirm file exists
  cat ./-  # to read file named `-`  
- Password for bandit2: "263JGJPfgU6LtdEvgfWU1XP5yac29mFx"

```

---
## Bandit Level 2 → Level 3
```bash
🟢 Bandit Level 2 → Level 3
- Goal: Read the file named `spaces in this filename` in the home directory.
- SSH Command:
  
  ssh bandit2@bandit.labs.overthewire.org -p 2220

- Username: bandit2  
- Password: [Paste password for Bandit 2 here]

- Commands used:
  
  ls                        # List files
  cat "spaces in this filename"     # Method 1
  cat spaces\ in\ this\ filename    # Method 2

- Password for bandit3: 'MNk8KNH3Usiio41PRUEoDFPqfxLPlSmx'

```

---
## Bandit Level 3 → Level 4
```bash
🟢 Bandit Level 3 → Level 4
- Goal: Find the password in a hidden file inside the `inhere` directory.
- SSH Command:
  
  ssh bandit3@bandit.labs.overthewire.org -p 2220

- Commands used:
  
  Commands used:
cd inhere        # Go to inhere directory
ls -a            # to list all files including hidden file
file *           # Check the type of each file
cat. [TAB]       # to see all the filenames
cat ./-file07    # Read file that is ASCII text
cat .hidden      # Display password from hidden file

- Password for bandit4: '2WmrDFRmJIq3IPxneAaMGhap0pFhF3NJ'

```

---
## Bandit Level 4 → Level 5

**Level Goal:**  
The password for the next level is stored in the only human-readable file in the `inhere` directory.
###### Tools Used  
`ls`, `cd`, `file`, `cat`
###### Steps
1. Navigate to the directory:
   ```bash
   cd inhere
```
2. List all files (some start with `-`, so `ls -al` is helpful):
```bash
    ls -al
```

3. Use the `file` command to identify file types. Since the filenames begin with a dash (`-`), use `./` or `--` to avoid confusion with options:
```bash
  file ./-file*
```
     or
```bash
   file -- *
```
    
4. Identify the file labeled as `ASCII text`. This is the only human-readable file.
    
5. View the contents of that file:
```bash
   cat ./-fileXX
```
    
    Replace `-fileXX` with the correct filename.
    
6. Copy the password and log in to the next level:
```bash
exit
ssh bandit5@bandit.labs.overthewire.org -p 2220
password for bandit5: '4oQYVPkxZOOEOO5pTW81FB8j8lxXGUQw'
```
##### Notes
This level introduces handling filenames that begin with a dash `-`. Using `./filename` or `--` helps treat them as filenames rather than options.

---
## Bandit Level 5 → Level 6
```bash
🟢 Bandit Level 5 → Level 6

Level Goal: 
Find the password stored in a file somewhere under the `inhere` directory. The file has the following properties:

- Human-readable
- Exactly 1033 bytes in size
- Not executable
```
##### Steps
1. Change to the `inhere` directory:
```bash
   cd inhere
```
 2. Use `find` to locate files that are:
    - human-readable                          (will be checked with `file` or `find -readable`)
    - exactly 1033 bytes                      (`-size 1033c`)
    - not executable                             (`! -executable`)

```
find . -type f -size 1033c ! -executable
```
 
 3. You’ll get a relative path to the file. To confirm it's human-readable, use:
```bash
   file ./path/to/file
   ## ./maybehere7/.file2 
```

4. Once verified, print its contents:
```bash
    cat ./path/to/file
    ## cat ./maybehere7/.file2 
```
    
5. Copy the password for the next level and log in:
```bash
   ssh bandit6@bandit.labs.overthewire.org -p 2220
   password for bandit6: 'HWasnPhtq9AVKe0dmk45nxy20cvUa6EG'
```


---
## Bandit Level 6 → Level 7

Level Goal:  
The password for the next level is stored somewhere on the server and has all of the following properties:
- Owned by user bandit7  
- Owned by group bandit6  
- 33 bytes in size  
#### Useful Commands
- find — to search for files based on ownership, size, etc.  
- cat — to read the file content  
- ls -l — to inspect file ownership and permissions  
#### Strategy
Use the find command starting from the root directory (/) with these options:
- -user bandit7 — file is owned by the user bandit7  
- -group bandit6 — file is owned by the group bandit6  
- -size 33c — file is exactly 33 bytes in size (c = bytes)  
- 2>/dev/null — suppress permission denied errors for cleaner output  
#### Command
```bash
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
```
#### Example Output
```bash
/var/lib/dpkg/info/bandit7.password
```
#### To View the Password
```bash
cat /var/lib/dpkg/info/bandit7.password
Password for bandit7: 'morbNTDkSW6jIlUc0ymOdMaLnOlFVAaj'
```

- - -
 
## Bandit Level 7 → Level 8

Level Goal:  
The password for the next level is stored in the file `data.txt`, next to the word `millionth`.
#### Useful Commands
- grep — used to search for text patterns in files
- cat — to view the contents of the file (optional if using grep directly)
#### Strategy
Use grep to search the file `data.txt` for the word `millionth`.  
It will return the line containing the word along with the password.
#### Command
```bash
grep millionth data.txt
```
### Example Output
```bash
millionth    <password>
```

```bash
exit
ssh bandit8@bandit.labs.overthewire.org -p 2220
password for bandit8:  'dfwvzFQi4mU0wfNbFOe9RoWskMLg7eEc'
```

- - -
## Bandit Level 8 → Level 9

Level Goal:  
The password for the next level is stored in the file `data.txt` and is the only line of text that occurs only once.
#### Useful Commands
- sort — to sort the lines of a file
- uniq — to find unique or duplicate lines
- cat — to read file content
- grep — to filter results
#### Strategy
To find the line that appears only once, first sort the file so that duplicate lines are grouped together. Then use `uniq -u` to filter out the line that occurs only once.
#### Command
```bash
sort data.txt | uniq -u
```
#### Explanation
- `sort data.txt` — sorts all lines alphabetically
- `uniq -u` — displays only lines that occur exactly once
- `uniq -d` shows only the lines that are duplicated (i.e., appear more than once), but it only works if the duplicate lines are adjacent to each other.
- So you have to sort the data first
#### Output
```bash
4CKMh1JI91bUIZZPXDqGanal4xvAg0JM
```

```bash
exit
ssh bandit9@bandit.labs.overthewire.org -p 2220
password for bandit9:  '4CKMh1JI91bUIZZPXDqGanal4xvAg0JM'
```

- - -

## Bandit Level 9 → Level 10  
Level Goal:  
The password for the next level is stored in the file `data.txt` in one of the few human-readable strings, preceded by several = characters.
#### Useful Commands  
- `strings` — extracts readable text from binary files  
- `grep` — searches for patterns in text  
#### Strategy  
Use `strings` to extract all readable text from `data.txt`. Then, use `grep` to find the line that contains one or more = characters just before the password
#### Command  
```bash
strings data.txt | grep '='
```
#### Explanation
- `strings data.txt` — filters out non-printable characters, showing only human-readable strings
- `grep '='` — narrows down to lines that contain an = symbol (which the password line has several of)
#### Output
The password will appear on a line with many = signs followed by a readable string.  
That string is the password for the next level.
![[Pasted image 20250608164429.png]]
```bash
exit
ssh bandit9@bandit.labs.overthewire.org -p 2220
password for bandit9:  'FGUW5ilLVJrxX9kMYMmlN4MgbpfMiqey'
```

- - -
## Bandit Level 10 → Level 11  
Level Goal:  
The password for the next level is stored in the file `data.txt`, which contains base64 encoded data.
#### Useful Commands  
- base64 — used to decode or encode base64 data  
- cat — to view the content of the file  
#### Strategy  
Use `base64 -d` (decode) to convert the contents of `data.txt` from base64 to readable text and extract the password.
#### Command  
```bash
cat data.txt | base64 -d
```
#### Explanation
- cat data.txt — prints the content of the file
- base64 -d — decodes the base64 encoded string into readable text
#### Output
The output of the command will be the decoded password for the next level.
```bash
The password is dtR173fZKb0RRsDFSGsg2RWnpNVj3qRr
```

```bash
exit
ssh bandit11@bandit.labs.overthewire.org -p 2220
password for bandit11:  'dtR173fZKb0RRsDFSGsg2RWnpNVj3qRr'
```

- - -

## Bandit Level 11 → Level 12  
Level Goal:  
The password for the next level is stored in the file `data.txt`, where all lowercase (a-z) and uppercase (A-Z) letters have been rotated by 13 positions.
#### Useful Commands  
- cat — to read the file  
- tr — to translate or rotate characters  
#### Strategy  
Use the `tr` command with the ROT13 cipher to rotate the characters by 13 positions and reveal the original password.
#### Command  
```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```
#### Explanation
- cat data.txt — shows the content of the file
- tr 'A-Za-z' 'N-ZA-Mn-za-m' — replaces each letter with the one 13 places after it in the alphabet (ROT13 encoding)
- - 'A-Z' → 'N-ZA-M' rotates uppercase letters by 13 positions.    
- 'a-z' → 'n-za-m' rotates lowercase letters by 13 positions.
#### Output
The decoded output will be the password for the next level.
```bash
The password is 7x16WNeHIi5YkIhWsfFIqoognUTyj9Q4
```

```bash
exit
ssh bandit12@bandit.labs.overthewire.org -p 2220
password for bandit12:  '7x16WNeHIi5YkIhWsfFIqoognUTyj9Q4'
```

- - -
## Bandit Level 12 → Level 13
Level Goal:  
The password for the next level is stored in the file `data.txt`, which is a hexdump of a file that has been repeatedly compressed.

You will need to reverse the hexdump and then identify and decompress the actual file multiple times to get the password.
#### Useful Commands
- `mktemp -d` — create a temporary working directory
- `cp` — copy files
- `mv` — rename files
- `xxd -r` — reverse a hexdump into binary
- `file` — determine file type
- `gunzip`, `bunzip2`, `tar`, `xz`, `cat` — decompress various file formats
#### Strategy
1. Create a temporary working directory inside `/tmp`
2. Copy `data.txt` to your working directory
3. Use `xxd -r` to convert the hexdump to a binary file 
4. Use `file` to identify the type of compression
5. Decompress the file using the appropriate tool
6. Repeat steps 4–5 until you reveal the password
#### Commands
```bash
# Step 1: create a temporary working directory
cd /tmp
mkdir bandit12_work  # or mktemp -d

# Step 2: copy the data.txt file into it
cp ~/data.txt /tmp/bandit12_work/
cd /tmp/bandit12_work

# Step 3: reverse the hexdump
xxd -r data.txt data

# Step 4: identify file type
file data

# Step 5: decompress based on file type (repeat as needed)
mv data data.gz
gunzip data.gz

# Continue inspecting and decompressing each file until you reach the password

```
#### Explanation
- `xxd -r` converts the hexadecimal representation back into raw binary
- `file` helps identify how to decompress the resulting file
- `gunzip`, `bunzip2`, `tar`, and others are used depending on what format is identified

| Output of File                                     . | Action                                  |
| ---------------------------------------------------- | --------------------------------------- |
| gzip compressed                                      | `mv data data.gz + gunzip data.gz`      |
| bzip2 compressed                                     | `mv data data.bz2` + `bunzip2 data.bz2` |
| POSIX tar archive                                    | `mv data data.tar` + `tar -xf data.tar` |
|                                                      |                                         |
Keep repeating until `file <something>` tells you it's ASCII text — that’ll be your password!
![[Pasted image 20250610134142.png]]
![[Pasted image 20250610134205.png]]
```bash
exit
ssh bandit13@bandit.labs.overthewire.org -p 2220
password for bandit13:  'FO5dwFsc0cbaIiH0h8J2eUks2vdTDwAn'
```

- - -

## Bandit Level 13 → Level 14
### 🔐 Goal Recap
- You are currently user `bandit13`.
- You’ve been given a **private SSH key** in a file called `sshkey.private`.
- You need to use that key to **log in as user `bandit14` on localhost**.
- Once logged in as `bandit14`, you can read the password for the next level from `/etc/bandit_pass/bandit14`.
### ✅ Step-by-Step Solution
1. **List the key file**  
    Make sure you see the key:
```bash
   ls # should include: sshkey.private
```
copy the key into a temporary directory you control:

```bash
mkdir /tmp/mytempdir 
cp sshkey.private /tmp/mytempdir/ 
chmod 600 /tmp/mytempdir/sshkey.private 
 ssh -p 2220 -i /tmp/mytempdir/sshkey.private bandit14@localhost
```

1. **Log in as `bandit14` using the key**
 
```bash
  ssh -p 2220 -i /tmp/mytempdir/sshkey.private bandit14@localhost
```
You may be prompted with something like:
```bash
Are you sure you want to continue connecting (yes/no)?
```
Just type `yes` and press Enter.
2. **Once you're in as `bandit14`, read the password**
```bash
cat /etc/bandit_pass/bandit14
```
#### Output
```bash
MU4VWeTyJk8ROof1qqmcBPaLh7lDCPvS
```
#### Explanation

| Number | Permission | Meaning              |
| ------ | ---------- | -------------------- |
| 0      | ---        | no permissions       |
| 1      | --x        | execute only         |
| 2      | -w-        | write only           |
| 4      | r--        | read only            |
| 6      | rw-        | read and write       |
| 7      | rwx        | read, write, execute |
So `chmod 600 file` means:
- Owner: `rw-` (can read and write)
- Group: `---` (no access)
- Others: `---` (no access)
```bash
exit
ssh bandit14@bandit.labs.overthewire.org -p 2220
password for bandit14:  'MU4VWeTyJk8ROof1qqmcBPaLh7lDCPvS'
```

---
## Bandit Level 14 → Level 15
#### Goal:  
You need to send (submit) the password that you obtained in Level 13 to a service running on port 30000 on the same machine (localhost), and the response will be the password for Level 15.
Let’s break this down:
- “localhost” means your current machine (127.0.0.1).
- “port 30000” means a program or service is listening on this port, waiting for input.
- This service expects the password for Level 14 (which you got using the SSH key in the previous level).
- When you send the correct password to that port, the service replies with the password for Level 15.
#### Steps
Assuming you are logged in as bandit14, and you already have the password for bandit14 (let's say it's stored in a file called pass14), you can do this using the nc (netcat) command.

Here’s the typical command:
```bash
cat /etc/bandit_pass/bandit14 | nc localhost 30000
```
Or
🔧 Manual Method Step-by-Step:
1. Log in as bandit14:  
    You should already be logged in using the SSH key from the previous level:
```bash
ssh -i /tmp/mytempdir/sshkey.private bandit14@localhost`
```
2. Once logged in, connect to the service running on port 30000:
```bash
   nc localhost 30000
```
    This opens a direct TCP connection with localhost
3. Now you'll see a blinking cursor or an empty line. At this point, manually type the password for bandit14 (you got this from the previous level) and press Enter.
4. If the password is correct, the service will respond with the password for bandit15.
#### Output
```bash
Correct!
8xCjnmgoKbGLhHFAZlGE5Tmu4M2tKJQo
```
#### Explanation
The `nc` command stands for **netcat**. It’s a powerful networking utility used to:
- Read and write data across network connections
- Test connectivity to ports
- Create TCP or UDP connections
- Act as a server or client in simple network tasks
### 📦 In the Bandit context:
You used `nc localhost 30000` to:
- Open a connection to the local machine (`localhost`) on port `30000`
- Send data (the password)
- Receive a response (the next level’s password)
### 🛠️ General Syntax:
`nc [hostname or IP] [port]`
### 🔍 Common Use Cases:

| Command               | Purpose                                                   |
| --------------------- | --------------------------------------------------------- |
| `nc google.com 80`    | Check if port 80 (HTTP) is open on Google                 |
| `nc -l -p 1234`       | Start a listener (server) on port 1234                    |
| `nc -zv localhost 22` | Scan to see if SSH port 22 is open on localhost           |
| `nc localhost 30000`  | Connect to a local service on port 30000 (used in Bandit) |
#### Output
```bash
exit
ssh bandit15@bandit.labs.overthewire.org -p 2220
password for bandit15:  '8xCjnmgoKbGLhHFAZlGE5Tmu4M2tKJQo'
```

- - -
## Bandit Level 15 → Level 16
Level Goal
The password for the next level can be retrieved by submitting the password of the current level to port 30001 on localhost using SSL/TLS encryption.
### 🔧 Step-by-step manual method

1. **Use the `openssl s_client` command:**
```bash
openssl s_client -connect localhost:30001
```
- This opens an SSL/TLS connection to port `30001` on `localhost`.
2. **Once connected, type or paste the current level's password:**

After the SSL connection is established, your terminal will show a bunch of certificate and handshake info. Wait for the prompt and then type (or paste) the password you got from Level 15.
📌 Note: You must press `Enter` after pasting the password.
3. **You’ll receive the password for Bandit16.**
It might come immediately after sending the password, usually on the next line.
#### Output
```bash
Correct!
kSkvUpMQ7lBYyCM4GBPvCvT1BfWRy0Dx
```

```bash
exit
ssh bandit16@bandit.labs.overthewire.org -p 2220
password for bandit16:  'kSkvUpMQ7lBYyCM4GBPvCvT1BfWRy0Dx'
```

- - -
## Bandit Level 16 → Level 17

#### 🧩 Challenge Summary:
- You're told that a service is running on localhost port 31790.    
- The service gives a private SSH key for bandit17 after SSL negotiation.  
- Your job is to:
    1. Connect to the service.
    2. Save the private key.
    3. Use it to SSH into bandit17.
#### 🧪 Step-by-Step Solution:

1. **Save the password for level 16 in a variable** (optional, but helps)
```bash
export PW=$(cat /etc/bandit_pass/bandit16)`
```
2. **Scan all ports from 31000 to 32000 to see which are open**
Use `nmap`:
```bash
nmap -p31000-32000 localhost
```
3. **Test each open port**:
Use `openssl s_client` for **SSL/TLS ports**:
```bash
echo $PW | openssl s_client -connect localhost:31790
```
For **non-SSL ports**, use `netcat` (`nc`):
```bash
echo $PW | nc localhost 31518
```
 4. **Identify the correct server**
- **Wrong ones**: Just echo the password back.
- **Right one**: Returns the credentials for level 17.
```bash
error:0A0000F4:SSL routines:ossl_statem_client_read_transition:unexpected message
```
That means: ❌ **This port is not expecting an SSL/TLS handshake**, so this is **not** the correct one.
### ❗Expected:
- If it’s **not SSL**, you’ll get an error like “unexpected message” (as in your screenshot).
- If it **is SSL**, the connection will succeed without errors.

#### Output
The correct port gave the private SSH key that will allow us to connect to bandit 17
```bash
-----BEGIN RSA PRIVATE KEY----- MIIEogIBAAKCAQEAvmOkuifmMg6HL2YPIOjon6iWfbp7c3jx34YkYWqUH57SUdyJ imZzeyGC0gtZPGujUSxiJSWI/oTqexh+cAMTSMlOJf7+BrJObArnxd9Y7YT2bRPQ Ja6Lzb558YW3FZl87ORiO+rW4LCDCNd2lUvLE/GL2GWyuKN0K5iCd5TbtJzEkQTu DSt2mcNn4rhAL+JFr56o4T6z8WWAW18BR6yGrMq7Q/kALHYW3OekePQAzL0VUYbW JGTi65CxbCnzc/w4+mqQyvmzpWtMAzJTzAzQxNbkR2MBGySxDLrjg0LWN6sK7wNX x0YVztz/zbIkPjfkU1jHS+9EbVNj+D1XFOJuaQIDAQABAoIBABagpxpM1aoLWfvD KHcj10nqcoBc4oE11aFYQwik7xfW+24pRNuDE6SFthOar69jp5RlLwD1NhPx3iBl J9nOM8OJ0VToum43UOS8YxF8WwhXriYGnc1sskbwpXOUDc9uX4+UESzH22P29ovd d8WErY0gPxun8pbJLmxkAtWNhpMvfe0050vk9TL5wqbu9AlbssgTcCXkMQnPw9nC YNN6DDP2lbcBrvgT9YCNL6C+ZKufD52yOQ9qOkwFTEQpjtF4uNtJom+asvlpmS8A vLY9r60wYSvmZhNqBUrj7lyCtXMIu1kkd4w7F77k+DjHoAXyxcUp1DGL51sOmama +TOWWgECgYEA8JtPxP0GRJ+IQkX262jM3dEIkza8ky5moIwUqYdsx0NxHgRRhORT 8c8hAuRBb2G82so8vUHk/fur85OEfc9TncnCY2crpoqsghifKLxrLgtT+qDpfZnx SatLdt8GfQ85yA7hnWWJ2MxF3NaeSDm75Lsm+tBbAiyc9P2jGRNtMSkCgYEAypHd HCctNi/FwjulhttFx/rHYKhLidZDFYeiE/v45bN4yFm8x7R/b0iE7KaszX+Exdvt SghaTdcG0Knyw1bpJVyusavPzpaJMjdJ6tcFhVAbAjm7enCIvGCSx+X3l5SiWg0A R57hJglezIiVjv3aGwHwvlZvtszK6zV6oXFAu0ECgYAbjo46T4hyP5tJi93V5HDi Ttiek7xRVxUl+iU7rWkGAXFpMLFteQEsRr7PJ/lemmEY5eTDAFMLy9FL2m9oQWCg R8VdwSk8r9FGLS+9aKcV5PI/WEKlwgXinB3OhYimtiG2Cg5JCqIZFHxD6MjEGOiu L8ktHMPvodBwNsSBULpG0QKBgBAplTfC1HOnWiMGOU3KPwYWt0O6CdTkmJOmL8Ni blh9elyZ9FsGxsgtRBXRsqXuz7wtsQAgLHxbdLq/ZJQ7YfzOKU4ZxEnabvXnvWkU YOdjHdSOoKvDQNWu6ucyLRAWFuISeXw9a/9p7ftpxm0TSgyvmfLF2MIAEwyzRqaM 77pBAoGAMmjmIJdjp+Ez8duyn3ieo36yrttF5NSsJLAbxFpdlc1gvtGCWW+9Cq0b dxviW8+TFVEBl1O4f7HVm6EpTscdDxU+bCXWkfjuRb7Dy9GOtt9JPsX8MBTakzh3 vBgsyi/sN3RqRBcGU40fOoZyfAMT8s1m/uYv52O6IgeuZ/ujbjY= 
-----END RSA PRIVATE KEY-----
```
## 🔐 What To Do Now
###### 📝 Step 1: Open a file in vi
In your Bandit16 terminal, run:
`vi bandit17.key`
![[Pasted image 20250612155507.png]]
To prevent this error do:
```bash
cd /tmp
vi bandit17.key
```
This opens the vi text editor to a new file called bandit17.key.
###### 🖊️ Step 2: Enter Insert Mode
Once you're inside vi:
- Press the i key → this puts you in insert mode (you’ll see -- INSERT -- at the bottom if vi shows status)
###### 📋 Step 3: Paste the Private Key
Now paste the entire RSA private key you got from port 31790, starting with:

```bash
-----BEGIN RSA PRIVATE KEY-----`

...all the way to:

-----END RSA PRIVATE KEY-----`

```
(You can right-click or use Shift+Insert to paste into the terminal.)
###### 💾 Step 4: Save and Exit
After pasting:
1. Press Esc to leave insert mode.
2. Type:
```bash
:wq
```
and press Enter.
This writes (saves) the file and quits vi.
###### 🔐 Step 5: Set Correct Permissions
To make sure the key has secure permissions, run:
```bash
chmod 600 bandit17.key`
```
###### 🔑 Step 6: SSH into Bandit17
Now connect to Bandit17 using this private key:
If you're still inside Bandit16's shell:
```bash
ssh -i bandit17.key bandit17@localhost -p 2220
```
otherwise
```bash
ssh -i /tmp/bandit17.key -p 2220 bandit17@bandit.labs.overthewire.org
```
###### 🏁 Password Location:
Once you're in, the password for the next level is in:
```bash
cat /etc/bandit_pass/bandit17
```
###### Output
```bash
EReVavePLFHtFlFsjn3hyzMlvSuSAcRD
```

```bash
exit
ssh bandit17@bandit.labs.overthewire.org -p 2220
password for bandit17:  'EReVavePLFHtFlFsjn3hyzMlvSuSAcRD'
```

- - -
## 🛡️ Bandit Level 17 → 18 – Objective  
📍 Find the only line that differs between two files:
- passwords.old
- passwords.new
🗂️ The password for the next level is the line that was changed in passwords.new.
###### 🧪 Step-by-Step Solution:
1. ✅ SSH into bandit17:
```bash
ssh bandit17@bandit.labs.overthewire.org -p 2220 # Use your password from level 16
```
2. 📁 List the files:
```bash
ls -l
```
You should see:
```bash
passwords.new 
passwords.old`
```
3. 🧠 Use diff to find the difference:
```bash
diff passwords.old passwords.new
```
You’ll get something like:
```bash
42c42 
< abcdefghijklmnopqrstuv 
--- > abcdefghijklmnopqrsXyz`
```
The line prefixed with > (from passwords.new) is the password for bandit18.
4. ✅ Copy the line after the > symbol. That’s the password.
![[Pasted image 20250612161619.png]]
###### Output
```bash
x2gLTTjFwMOhQ8oWNbMN362QKxfRqGlO
```

```bash
exit
ssh bandit18@bandit.labs.overthewire.org -p 2220
password for bandit18:  'x2gLTTjFwMOhQ8oWNbMN362QKxfRqGlO'
```

- - -

## Bandit Level 18 → Level 19
Level Goal The password for the next level is stored in a file readme in the homedirectory. Unfortunately, someone has modified .bashrc to log you out when you log in with SSH.

this one's a clever little trap. 🪤  
You’re getting kicked out as soon as you log in because of a sneaky logout command in .bashrc.
Let’s bypass that.

##### 🛠️ Solution: Bypass the login shell
###### ✅ Use SSH with a direct command to read the file:
You can pass a command to SSH that gets executed immediately. Since it doesn’t launch an interactive shell, it avoids `.bashrc`.
```bash
ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme
```
It will prompt for your password (from level 17 → 18), then directly return the contents of readme — i.e., the password for bandit19.

💡 That’s it! You’ve bypassed the trap.
![[Pasted image 20250612162248.png]]
```bash
exit
ssh bandit19@bandit.labs.overthewire.org -p 2220
password for bandit19:  'cGWpMaKXVwDUNgPAVJbWYuGHVn9zl3j8'
```

- - -

## Bandit Level 19 → Level 20
Use the SUID binary in the home directory to read the password for bandit20, which is located in:
```bash
/etc/bandit_pass/bandit20
```
#### 🧠 What’s a SUID binary?
- A file with the SUID (Set User ID) bit set runs with the permissions of the file’s owner (even if you’re not that user).
- In this level, the binary is owned by bandit20 — so if you run it, you get bandit20's privileges temporarily.
#### 🧪 Step-by-Step Solution:

1. ✅ SSH into bandit19:
```bash
ssh bandit19@bandit.labs.overthewire.org -p 2220 # Use the password from the readme file in Level 18`
```
2. 📁 List files:
```bash
ls -l
```
You’ll see a binary named something like:
```bash
-rwsr-x--- 1 bandit20 bandit19 7320 May  7  2020 bandit20-do
```
🧠 Note: The `s` in `-rws` means the SUID bit is set.
3. ▶️ Run it with no arguments to see usage:
```bash
./bandit20-do
```
It will print something like:
```bash
Run a command as another user.
Usage: ./bandit20-do <command>
```
4. ✅ So run:
```bash
./bandit20-do cat /etc/bandit_pass/bandit20
```
✨ Boom! It will print the password for bandit20.
![[Pasted image 20250612164026.png]]

```bash
exit
ssh bandit20@bandit.labs.overthewire.org -p 2220
password for bandit20:  '0qXahG8ZjOVMN9Ghs7iOWsCfZyXOUbYO'
```

- - -
## Bandit Level 20→ Level 21

#### 🔐 **Level Goal Recap**
- There's a **setuid binary** in the home directory (likely `/home/bandit20/`) that:
    - Connects to `localhost` on a **port you provide** as argument.
    - Sends the **bandit20 password** to that port.
    - Expects to receive that same password back from the server.        
    - If the password matches, it **returns the bandit21 password**.

So, we need to:

1. Create a listener (like a small server).
2. Have it respond with the **correct password** when the binary connects.
3. Run the binary, passing it the port of your server.
4. Read the password it outputs.
#### 🛠️ **Step-by-Step Solution**
##### 1. **Log in as bandit20**

```bash
ssh bandit20@bandit.labs.overthewire.org -p 2220`
```

Enter the password for bandit20 (you got it from level 19)
##### 2. **Check the binary**
```bash
ls -l`
```

You should see something like:

```bash
-rwsr-x--- 1 bandit21 bandit20 7336 May  7 20:14 suconnect
```
`-rwsr-x---` means it’s a **setuid binary**, and runs with **bandit21’s privileges**!
#### 3. **Write a simple TCP server**

Use `nc` (netcat) or `socat` to make a server that waits for a connection and sends the correct password.
##### Option A: Use `nc`

`# Pick a port (e.g., 4444) and start listening 
```bash
# Replace YOUR_BANDIT20_PASSWORD with your actual password from level 19
echo "YOUR_BANDIT20_PASSWORD" | nc -l -p 4444`
```
Leave this terminal running. It will wait for a connection.
#### 4. **In a second terminal: SSH into bandit20 again**
Run the binary and pass the port you picked:
```bash
./suconnect 4444`
```

✅ If everything works, it should print the **bandit21 password**.

```bash
exit
ssh bandit21@bandit.labs.overthewire.org -p 2220
password for bandit21:  'EeoULMCra2q0dSkYj561DX7s1CpBuOBt'
```

---

## Bandit Level 21 → Level 22
Level Goal 
A program is running automatically at regular intervals from cron, the time-based job scheduler. Look in `/etc/cron.d/` for the configuration and see what command is being executed.
1. Go to the cron directory: `cd /etc/cron.d`/
2. List files to see cron jobs: `ls -l`
3. Look for a file related to bandit22: `cronjob_bandit22`
4. View the file to see what script it runs: `cat cronjob_bandit22`
5. View the script it runs: `cat /usr/bin/cronjob_bandit22.sh`
6. This script likely copies a password to a file readable by bandit21. Example
```bash
#!/bin/bash
cat /etc/bandit_pass/bandit22 > /tmp/bandit22_password
chmod 644 /tmp/bandit22_password
```
7. Read the password file: `cat /tmp/bandit22_password`

![[Pasted image 20250616204358.png]]
https://chatgpt.com/share/68503889-e1b4-8011-9b36-cb6224fb5c82
## 🧠 **Concept: What is `cron`?**

`cron` is a system service that runs commands automatically at scheduled times. These commands are defined in **cron jobs**, which are configured in special files located in `/etc/cron.d/`, among other places.
![[Pasted image 20250617122907.png]]
### 📄 Script:
```bash
#!/bin/bash 
cat /etc/bandit_pass/bandit22 > /tmp/bandit22_password chmod 644 /tmp/bandit22_password`
```
### 🔍 Line-by-Line Explanation
So this level is about **finding a cron job** that’s related to the next level (bandit22), **understanding what it does**, and using that to find the password.
#### 🔸 **Line 1: `#!/bin/bash`**
This is called a **shebang**.  
It tells the system: “Hey, use the `bash` shell to interpret the rest of this script.”

It’s standard in all shell scripts and just ensures it runs correctly.
#### 🔸 **Line 2: `cat /etc/bandit_pass/bandit22 > /tmp/bandit22_password`**
##### 📂 `/etc/bandit_pass/bandit22`

- This file contains the **password for bandit22**.
- But **you (bandit21) cannot read it directly**. You don’t have permission.
- Only `bandit22` and `root` can read it.
##### 📌 `cat`
- `cat` just displays the contents of a file. Like:
```bash
cat file.txt`    
```
##### ➡️ `> /tmp/bandit22_password`
- This part is called **redirection**. It means:
- 
> "Take whatever `cat` outputs and **write** it into the file `/tmp/bandit22_password`."

- If `/tmp/bandit22_password` **doesn't exist**, it will be created.
- If it **already exists**, it will be **overwritten**.
##### 🔐 Now here's the key:
- This whole command is run **as bandit22**, because the cron job says:
```bash
  @reboot bandit22 /usr/bin/cronjob_bandit22.sh`
```
- So, **even though you (bandit21) can’t read `/etc/bandit_pass/bandit22`**, the script **can**, because **bandit22 owns it**.
- The script takes that protected password and writes it to a public location:  

/tmp/bandit22_password` — a file in the `/tmp` directory (which all users can access).
#### 🔸 **Line 3: `chmod 644 /tmp/bandit22_password`**
This command **changes file permissions**.
- `chmod` = “change mode” (i.e., file permission bits).
- `644` means:

| type   | permission |
| ------ | ---------- |
| owner  | read+write |
| group  | read only  |
| others | read only  |

In simpler terms:
- The owner (bandit22) can read and write the file.
- **Everyone else (including you as bandit21)** can at least **read it**.
So now, even though the password is private, a readable **copy** of it is sitting in `/tmp`, and **you are allowed to read it**.
### ✅ Result:
- The cron job runs as `bandit22`.
- It extracts the password from a protected location.
- It writes it into `/tmp/bandit22_password` with permissions that **you can read**.
- You simply run: `cat /tmp/bandit22_password`  to get the next level’s password.
### 🧠 Key Takeaway:
You're **bypassing a permission restriction** not by hacking, but by using the fact that a cron job with higher permissions is **leaking the password** into a file you _can_ access.

Let me know if you want a visual or how this could be avoided in real systems (for security reasons)!
```bash
exit
ssh bandit22@bandit.labs.overthewire.org -p 2220
password for bandit22:  'tRae0UfB9v0UzbCdn9cY0gQnds9GF58Q'
```

- - -

## Bandit Level 22 → Level 23

Level Goal 
A program is running automatically at regular intervals from cron, the time-based job scheduler. Look in /etc/cron.d/ for the configuration and see what command is being executed. 

NOTE: Looking at shell scripts written by other people is a very useful skill. The script for this level is intentionally made easy to read. If you are having problems understanding what it does, try executing it to see the debug information it prints.

1. **Login as bandit22**:
2. **Go to cron directory**:
3. **List files**:
4. **View that file**:
5. **Read the script**:
![[Pasted image 20250616211525.png]]
```bash
 #!/bin/bash
myname=$(whoami) mytarget=$(echo I am user $myname | md5sum | cut -d ' ' -f1) cat /tmp/$mytarget`
```
 🔍 Breakdown:
 - It calculates an MD5 hash of the string: `I am user bandit22` 
 - It uses that hash as a filename in `/tmp/`
 - Then it prints the contents of that file
6. **Replicate the MD5 hash logic**:  
```bash
echo I am user bandit22 | md5sum`
```
Output: `4c56ff4f3daff6c6c9b0d1e3f2c41246  -`
7. **Read the file with that hash name**:  `cat /tmp/4c56ff4f3daff6c6c9b0d1e3f2c41246`
 
 🎉 This file contains the password for **bandit23**!


https://chatgpt.com/share/68503f87-8db4-8011-8ff8-19c36cd3328b
```bash
exit
ssh bandit23@bandit.labs.overthewire.org -p 2220
password for bandit23:  '0Zf11ioIjMVN551jX3CmStKLYqjk54Ga'
```

- - -

## Bandit Level 23 → Level 24

Level Goal A program is running automatically at regular intervals from cron, the time-based job scheduler. Look in /etc/cron.d/ for the configuration and see what command is being executed. 

NOTE: This level requires you to create your own first shell-script. This is a very big step and you should be proud of yourself when you beat this level! NOTE 2: Keep in mind that your shell script is removed once executed, so you may want to keep a copy around…


https://chatgpt.com/share/685041ca-9e00-8011-b505-1247919e27f1
1. Login to Bandit Level 23
2. Check the cron directory
3. View what `cronjob_bandit24` does
4. View the contents of the script
Sample output:
```bash
#!/bin/bash
myname=$(whoami) mkdir -p /tmp/$myname cp /bin/bash /tmp/$myname/bash chmod +s /tmp/$myname/bash`
```
So, this script:
- Creates a folder in `/tmp/` with the username of the user running the script (`bandit24`)
- Copies `/bin/bash` to that folder
- Sets the **SUID bit** on it (meaning if you run that bash shell, it runs as `bandit24`!)
 5. ✅**Exploiting it**
You need to **create a script as `bandit23`** that will run under the cron environment of `bandit24`.

That means:
> The cron job is probably running **scripts from a folder you control** (usually `/var/spool/cron` or a personal directory). The best way is to find a writable folder where cronjob reads your script.

But here, what happens is:
🔐 **This cronjob copies a file from `/var/spool/bandit24/`** — more specifically:
In most versions of this level, the script actually **reads a file from `/var/spool/bandit24/`**, such as:
```bash
cat /usr/bin/cronjob_bandit24.sh`
```

```bash
#!/bin/bash 
cd /var/spool/bandit24 for f in *; do     bash "$f"     rm -f "$f" done`
```
![[Pasted image 20250616213854.png]]
This means:
- Cron runs `cronjob_bandit24.sh` as user `bandit24`
- It **executes any script you place in `/var/spool/bandit24/`**
- It only runs scripts **owned by `bandit23`**
- Then deletes it after execution
#### ✅ **What You Need to Do**
Write a shell script as `bandit23`, put it in `/var/spool/bandit24/foo/`, and make sure it:
- Is **owned by `bandit23`**
- Reads the password from `/etc/bandit_pass/bandit24` and saves it somewhere you (bandit23) can access
## 🛠️ **Step-by-step Exploit**

### 📁 Step 1: Make the directory (if it doesn’t exist)
```bash
mkdir -p /var/spool/bandit24/foo`
```
### 📝 Step 2: Create your shell script
```bash
nano /var/spool/bandit24/foo/.pragya_script`
```
Paste this content:
```bash
#!/bin/bash 
cat /etc/bandit_pass/bandit24 > /tmp/bandit24_pass`

```
### 🔒 Step 3: Set permissions
```bash
# +x makes the file executable
chmod +x /var/spool/bandit24/foo/.pragya_script`
```
**Do NOT use `sudo` or `chown` — you're already `bandit23`, so the ownership will be correct.**
### ⏳ Step 4: Wait ~1 minute

Wait for the cron job to execute your script.
### 📂 Step 5: Check the output
```bash
cat /tmp/bandit24_pass
```
You should see the password for `bandit24`.

```bash
exit
ssh bandit24@bandit.labs.overthewire.org -p 2220
password for bandit24:  'gb8KRRCsshuZXI0tUuR6ypOFjiZbf3G8'
```

---

## Bandit Level 24 → Level 25

![[Pasted image 20250616220322.png]]

3. 🔁 **Go to a writable directory:**
```bash
cd /tmp
```
4. **Paste the following script into nano:**
```bash
#!/bin/bash

# Store the password for Bandit24
password="REPLACE_WITH_BANDIT24_PASSWORD"

# Open a persistent connection using a coprocess
exec 3<>/dev/tcp/localhost/30002

# Loop through all 4-digit pin codes
for pin in $(seq -w 0000 9999); do
    echo "Trying PIN: $pin"

    # Send the password and the pin
    echo "$password $pin" >&3

    # Read response from the server
    read -r response <&3

    # Check if response contains the password for Bandit25
    if [[ $response == The\ password\ for* ]]; then
        echo "Success!"
        echo "$response"
        break
    fi
done

# Close the connection
exec 3<&-
exec 3>&-

```
5. **Save and exit nano:**
- Press `Ctrl + O` → then `Enter` to save.
- Press `Ctrl + X` to exit.
 6. **Make the script executable:**
```bash
chmod +x bruteforce.sh
```
7. **Run the script:**
```bash
./bruteforce.sh
```
This will pipe all the password-pin combinations into the service on port `30002`, and eventually you'll get the Bandit25 password.

## OR
### Simply run the following inline command
```bash
for pin in $(seq -w 0000 9999); do echo "gb8KRRCsshuZXI0tUuR6ypOFjiZbf3G8 $pin"; sleep 0.01; done | nc localhost 30002

```
This will:
- Use the **correct password**
- Try all 4-digit pins (`0000` to `9999`)
- Eventually print:
```bash
Correct! The password for bandit25 is: <the-password>
```
![[Pasted image 20250616221126.png]]
![[Pasted image 20250616221134.png]]
![[Pasted image 20250616221145.png]]

```bash
exit
ssh bandit25@bandit.labs.overthewire.org -p 2220
password for bandit25:  'iCi86ttT4KSNe1armKiwbQNmB3YJP3q4'
```

- - -
