# Lecture 06 – Basic Linux Commands

**Course:** GCP Zero to Production  
**Section:** 01 – GCP Fundamentals  
**Instructor:** Rushi (Lead DevOps & Cloud)  
**Training:** RushiInfotech

---

## 1. Introduction

Linux commands help cloud administrators manage servers, files, directories and software packages from the terminal.

**Prerequisites:** An Ubuntu VM, an SSH connection, sudo permissions for software installation, and internet access to package repositories and download sites.

Create a separate practice directory before running the file-management commands:

```bash
cd ~
mkdir -p linux-lab
cd linux-lab
pwd
```

> Practice as a normal user. Run only the commands needed for each exercise. Examples that modify or delete files assume you are in your practice directory unless an absolute path is shown.

## 2. Date, Calendar and General Commands

| Command | Explanation |
| --- | --- |
| `date` | Displays the current system date and time. |
| `cal` | Displays the calendar for the current month. |
| `cal 2 2027` | Displays the calendar for February 2027. |
| `cal 2027` | Displays the calendar for the entire year 2027. |
| `cal 3000` | Displays the calendar for the year 3000. |
| `history` | Displays previously executed shell commands. |
| `clear` | Clears the terminal display without deleting command history. |
| `java` | Invokes the Java launcher; requires Java to be installed and normally needs arguments. |
| `java -version` | Displays the installed Java version. |
| `jenkins` | Invokes the Jenkins command if available; not a reliable service-status check. |
| `systemctl status jenkins` | Checks Jenkins service status if installed as a systemd service. |

## 3. Installing Linux Packages

Ubuntu uses APT to manage software packages.

| Command | Explanation |
| --- | --- |
| `sudo apt-get update` | Refreshes the package index; does not upgrade installed packages. |
| `sudo apt-get install ncal` | Installs the package that provides the `cal` command on Ubuntu 24.04. |
| `sudo apt-get update && sudo apt-get install ncal` | Refreshes the package index and installs `ncal` only if the update succeeds. |
| `sudo apt-get install git` | Installs Git. |
| `sudo apt-get install unzip` | Installs the utility used to extract ZIP files. |
| `sudo apt-get install wget` | Installs the utility used to download files. |
| `sudo su` | Opens a root shell. Use individual `sudo` commands instead whenever possible. |
| `exit` | Exits the current shell; returns to the normal user if inside a root shell, otherwise may disconnect SSH. |

> `sudo apt-get install cal` may fail because the package is named `ncal` on Ubuntu 24.04. Package installation requires network access to the repositories.

## 4. Creating Files and Directories

| Command | Explanation |
| --- | --- |
| `touch file1` | Creates an empty file named `file1` if it does not exist. |
| `touch file2` | Creates an empty file named `file2`. |
| `touch file3 file4` | Creates two files with a single command. |
| `mkdir dir1` | Creates a directory named `dir1`. |
| `mkdir dir2 dir3` | Creates two directories with a single command. |
| `mkdir -p dir1/dir2` | Creates nested directories, including missing parent directories. |

**Note:** If a file already exists, `touch` updates its timestamps rather than erasing its contents.

## 5. Listing Files and Directories

| Command | Explanation |
| --- | --- |
| `ls` | Lists visible files and directories in the current directory. |
| `ls -l` | Displays details such as permissions, owner, size and modification time. |
| `ls -lt` | Displays detailed output sorted by modification time, newest first. |
| `ls -ltr` | Displays detailed output sorted by modification time, oldest first. |
| `ls -la` | Displays detailed output including hidden files and directories. |

| Option | Meaning |
| --- | --- |
| `-l` | Long listing format. |
| `-t` | Sort by modification time. |
| `-r` | Reverse the sort order. |
| `-a` | Include hidden entries, including `.` and `..`. |

## 6. Renaming and Moving Files and Directories

| Command | Explanation |
| --- | --- |
| `mv file1 text1` | Renames `file1` to `text1`, assuming `text1` does not already exist as a directory. |
| `mv dir3 mydir4` | Renames `dir3` to `mydir4`, assuming `mydir4` does not already exist. |
| `mv file4 dir2/` | Moves `file4` into the existing directory `dir2`. |
| `mv mydir4 dir2/` | Moves `mydir4` into the existing directory `dir2`. |
| `mv -i file2 dir2/` | Moves a file and asks before overwriting an existing destination file. |

> Check the destination before using `mv`. It can overwrite existing files. The last three examples are additional practice; they are independent of the deletion examples below.

## 7. Deleting Files and Directories

| Command | Explanation |
| --- | --- |
| `rm text1` | Deletes the file named `text1`. |
| `rm file2 file3` | Deletes two files with one command. |
| `rm dir1` | Normally fails because `dir1` is a directory. |
| `rmdir dir1` | Deletes `dir1` only if it is empty. |
| `rm mydir4` | Normally fails because `mydir4` is a directory. |
| `rm -r mydir4` | Deletes the directory and its contents recursively. |
| `rm -ri mydir4` | Deletes recursively with confirmation prompts. |
| `rm -rf mydir4` | Forces recursive deletion without confirmation. Use extreme caution. |
| `rm -rf *` | Recursively deletes entries matched by `*` in the current directory without confirmation. Hidden entries are normally not matched. **Do not run this as a beginner exercise.** |

| Option | Meaning |
| --- | --- |
| `-r` | Recursively process directories and their contents. |
| `-f` | Force deletion without prompting; ignore missing files. |
| `-i` | Ask for confirmation before removal. |

> **Warning:** `rm` normally does not move files to a recycle bin. Always verify your location with `pwd` and inspect the target with `ls` before deleting. Never practice wildcard deletion in `/`, `/etc`, `/opt` or your home directory. Do not use `sudo` for lab file deletion.

## 8. Directory Navigation

| Command | Explanation |
| --- | --- |
| `pwd` | Displays the current working directory. |
| `cd dir1` | Enters `dir1` inside the current directory. |
| `cd dir2/` | Enters `dir2` inside the current directory. |
| `cd ..` | Moves one level up to the parent directory. |
| `cd /` | Moves to the root directory of the Linux filesystem. |
| `cd` | Returns to the current user's home directory. |
| `cd ~` | Returns to the current user's home directory. |
| `cd -` | Returns to the previous working directory. |
| `cd /etc/` | Moves to the system configuration directory. |
| `cd /opt/` | Moves to the directory commonly used for optional application software. |
| `cd opt/` | Enters the `opt` directory relative to the current location (for example, from `/`). |
| `cd etc/` | Enters the `etc` directory relative to the current location (for example, from `/`). |

### Important Linux directories

| Directory | Purpose |
| --- | --- |
| `/` | Root of the filesystem. |
| `/home` | Common location for regular users' home directories. |
| `/root` | Home directory of the root user. |
| `/etc` | System configuration files. |
| `/opt` | Optional or third-party application software. |

**Absolute path:** Starts from `/`, for example `/etc/`.  
**Relative path:** Starts from the current directory, for example `dir1/`.

**Correction:** `cd /-` and `cd /~` are not the correct shortcuts for previous and home directories. Use `cd -` and `cd ~` respectively.

## 9. Downloading and Extracting Software – Apache Maven Example

In this example, Maven 3.10.2 is used to demonstrate `wget`, `unzip`, `tar` and `mv`. This is an archive-handling exercise, not a full Maven or Java installation.

For a safe practice lab, download and extract the files inside your home directory rather than working as root in `/opt`.

```bash
cd ~/linux-lab
mkdir -p downloads
cd downloads
sudo apt-get install wget unzip
```

| Command | Explanation |
| --- | --- |
| `wget https://dlcdn.apache.org/maven/maven-3/3.10.2/binaries/apache-maven-3.10.2-bin.zip` | Downloads the Maven ZIP archive. |
| `ls` | Verifies that the downloaded file exists. |
| `unzip apache-maven-3.10.2-bin.zip` | Extracts the ZIP archive. |
| `mv apache-maven-3.10.2 maven` | Renames the extracted directory to `maven`, if the destination does not exist. |
| `wget https://dlcdn.apache.org/maven/maven-3/3.10.2/binaries/apache-maven-3.10.2-bin.tar.gz` | Downloads the compressed TAR archive as an alternative. |
| `tar -xzvf apache-maven-3.10.2-bin.tar.gz` | Extracts the gzip-compressed TAR archive. GNU tar can also auto-detect compression when using `tar -xvf`. |

| TAR option | Meaning |
| --- | --- |
| `-x` | Extract files. |
| `-z` | Use gzip compression. |
| `-v` | Display file names during extraction. |
| `-f` | Use the specified archive file. |

> Choose either ZIP or TAR.GZ for the extraction exercise; both contain the same software. Verify the archive against the official checksum before extraction. If the version is no longer on the mirror, use the official Maven download or archive page. To actually run Maven, a compatible Java installation and appropriate environment configuration are required.

These commands are reference examples from the administrator demonstration, not additional steps to repeat. The archive must exist in the current directory; avoid overwriting an existing Maven installation.

## 10. Student Practical Assignment

Perform the following inside a new practice directory:

```bash
cd ~
mkdir -p linux-assignment
cd linux-assignment
touch flipkart amazon myntra
mkdir dev qa prod
mv flipkart flipkart.txt
mv amazon dev/
ls -ltr
cd dev
pwd
ls
cd ..
rm -i flipkart.txt
rmdir qa
history
```


**RushiInfotech | GCP Zero to Production**
