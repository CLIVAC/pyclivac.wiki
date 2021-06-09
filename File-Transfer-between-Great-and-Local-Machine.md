Options for transferring files between great and local machine:
### 1) Map a network drive

**For Windows**: 
- Open Windows Explorer
- Click "Map Network Drive"
- Choose a drive letter that is currently unused (e.g. Z:)
- In the box Folder: type `\\tango.eri.ucsb.edu\<username>`
- Check the box to reconnect at sign-in
- Click Finish
- Enter password

**For Mac**: 
<insert mac instructions here>

This option is really useful for dragging and dropping one or two files.

### 2) Use a file transfer client like FileZilla

- Host is sftp://great.eri.ucsb.edu
- Enter your username and password
- Connect and use the GUI interface to navigate where you want your files/where your files are.

FileZilla allows for other protocols such as ftp. This option is very useful if you have a whole folder of files you want to transfer over a long period of time (big files/lots of little files). This option is also useful if you are downloading data from a server using ftp. If you are uncomfortable with the command line, a file transfer protocol can be your "training wheels" until you are more comfortable with the command line.

### 3) Use command-line protocol such as sftp. 

This is by far the most versatile and secure way to transfer files between great and your local machine (or your local machine and other servers). 

- Simply open your terminal and type `sftp <username>@great.eri.ucsb.edu` 
- Then use commands such as `put` and `get` to copy files between

The `put` command copies files from the local machine to the remote machine and the `get` command copies files from the remote machine to the local machine. You may use unix wildcards to move multiple files of a similar type or naming convention.

<pre>
get <i>remote_path [local-path] </i>
</pre>


or 

<pre>
put <i>local_path [remote-path] </i> 
</pre>


**When initially using sftp for great and you receive the error:**

```
Received message too long 1936684402 Ensure the remote shell produces no output for non-interactive sessions.
```

then you will need to modify your .cshrc on great. ssh to login to great and open your .cshrc using whatever editor you prefer. Locate the following lines (should be near the beginning of the file):

```bash
if ( -f /usr/local/share/dot/cshrc ) then
   source /usr/local/share/dot/cshrc
endif
```

Modify those lines so they read:
```bash
if ( -f /usr/local/share/dot/cshrc ) then
   source /usr/local/share/dot/cshrc > /dev/null
endif
```

This will suppress the text output of this source command so that you can sftp. Save your .cshrc, logout, and try the sftp command again.

#### References
1. https://www.cs.fsu.edu/~myers/howto/commandLineSSH.html
2. https://swcarpentry.github.io/shell-novice/
