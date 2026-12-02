(transferring-data)=

# Transfer Data

The HPC has a dedicated transfer node that you must use to transfer data to and from the cluster. You cannot transfer data from any other node or the HPC to your local machine. The node name is `<username>@xfer.discovery.neu.edu:` where `<username>` is your Northeastern username to login into the transfer node.

:::{important}
At the moment, only the Discovery transfer node is available for data transfers to and from the cluster. Folder names such as `/projects/foo` on Explorer and `/work/foo` on Discovery are mapped together. Accessing and making changes to `/work/foo` on Discovery will be reflected in `/projects/foo` on Explorer, and vice-versa.
:::

You can also transfer files using Globus. This is highly recommended if you need to transfer large amounts of data. See {ref}`using-globus` for more information.

If you are transferring data from different directories on the HPC, you need to use a compute node (see {ref}`using-srun` or {ref}`using-sbatch`) with SCP, rsync, or the copy command to complete these tasks. You should use the `--constraint=ib` flag which will use the infiniband network for the fastest transfer.

:::{caution}
The `/scratch` space is for temporary file storage only. It is not backed up. If you have directed your output files to `/scratch`, you should transfer your data from `/scratch` to another location as soon as possible. See our [website for more data storage information](https://rc.northeastern.edu/data-storage-options/).
:::

## Transfer via Terminal

:::::{tab-set}
::::{tab-item} SCP

You can use `scp` to transfer files/directories to and from your local machine and the HPC. As an example, you can use this command to transfer a file to your `/scratch` space on the HPC from your local machine:

:::{code-block} bash
scp -i ~/.ssh/<username>-<generationdate> <filename> <username>@xfer.discovery.neu.edu:/scratch/<username>
:::

Where `<username>` is your Northeastern username, and `<username>-<generationdate>` is your ssh-key which you copy to your local machine from the cluster, and `<filename>` is the name of the file in your current directory you want to transfer. So that you know, this command is run on your local machine.

If you want to transfer a directory in your `/scratch` called `test-data` from the HPC to your local machine's current working directory, an example of that command would be:

:::{code-block} bash
scp -r -i ~/.ssh/<username>-<generationdate> <username>@xfer.discovery.neu.edu:/scratch/<username>/test-data .
:::

where `-r` flag is for the recursive transfer because it is a directory. So that you know, this command is run on your local machine.

::::
::::{tab-item} Rsync
You can use the `rsync` command to transfer data to and from the HPC and local machine. You can also use `rsync` to transfer data from different directories on the cluster.

The syntex of `rsync` is

:::{code} bash
rsync [options] <source> <destination>
:::

An example of using rsync to transfer a directory called `test-data` in your current working directory on your local machine to your `/scratch` on the HPC is

:::{code} bash
rsync -av "ssh -i ~/.ssh/<username>-<generationdate>" test-data/ <username>@xfer.discovery.neu.edu:/scratch/<username>
:::

where this command is run on your local machine in the directory that contains `test-data`.

Similarly, `rsync` can be used to copy from the current working directory on the HPC to your current working directory on your local machine:

:::{code} bash
rsync -av "ssh -i ~/.ssh/<username>-<generationdate>"  <username>@xfer.discovery.neu.edu:/scratch/<username>/test-data .
:::

where this command is run on your local machine in the current directory that you want to save the directory `test-data`.

You can also use rsync to copy data from different directories on the HPC:

:::{code-block} bash
srun --partition=short --nodes=1 --ntasks=1 --time=01:05:00 --constraint=ib --pty /bin/bash
rsync -av /scratch/<username>/source_folder /home/<username>/destination_folder
:::

::::
::::{tab-item} sbatch

You can use a sbatch job to complete data transfers by submitting the job to the HPC queue. An example of using `rsync` through a sbatch script is as follows:

:::{code-block} bash
#!/bin/bash
#SBATCH --nodes=1
#SBATCH --ntasks=2
#SBATCH --time=0:05:00
#SBATCH --job-name=DataTransfer
#SBATCH --mem=2G
#SBATCH --partition=short
#SBATCH --constraint=ib
#SBATCH -o %j.out
#SBATCH -e %j.err

rsync -av /scratch/<username>/source_folder /home/<username>/destination_folder
:::

where we are transferring the data from `source_folder` to the `destination_folder`.

::::
::::{tab-item} SSHFS

If you want to use `sshfs`, use it with the dedicated transfer node `xfer.discovery.neu.edu`. It will not work on the login or compute nodes. On a Mac, you will also have to install macFUSE and sshfs (please refer to [macFUSE]) to use the `sshfs` command.

Use this syntax to perform file transfers with `sshfs`:

:::{code-block} bash
sshfs <username>@xfer.discovery.neu.edu:</your/remote/path> <your/local/path> -<options>
:::

For example, this will mount a directory in your `/scratch` named `test-data` to a local directory on your machine `~/mount_point`:

:::{code-block} bash
sshfs -o IdentityFile=~/.ssh/<username>-<generationdate> <username>@xfer.discovery.neu.edu:/scratch/<username>/test-data ~/mount_point
:::

You can interact with the directory from your GUI or use the terminal to perform tasks on it.
::::

::::{tab-item} rclone

Rclone can be used to connect to external databases including dropbox and google drive. Rclone must first be installed on your personal computer and the external database authorised prior to transfering data to/from the cluster. 

## Configure rclone on your personal compute

This is a required step. Install rclone locally (on your personal computer). Rclone can be found here. [https://rclone.org/downloads/](https://rclone.org/downloads/) (Please select the correct executable for your operating system).

Then in terminal run:

:::{code-block} bash
rclone authorize “dropbox”
:::

This will open a browser window asking if you authorize rclone to have access to your dropbox. Say "yes"

After accepting you should see an ‘access token’ on your terminal.

Copy this token. You will need it for Explorer.

## Configuring rclone on Explorer

Start an interactive session either on the terminal from an ssh session or via the Open Ondemand option under "Cluster" and "explorer Shell Access"

:::{code-block} bash
srun --pty /bin/bash
module load rclone/1.72
rclone configure

		n #for new 

		name > mydropbox

		9 or “dropbox”. #select the number or name of the type of storage you would like to configure

		client_id> #hit enter to leave blank

		client_secret> #leave blank

		edit advanced config?

		y

		token> #leave blank

		auth_url> #leave blank

		token_url> #leave blank

		chunk_size> 150M 

		impersonate> #leave blank

		encoding> #leave blank for default

		Remote config

		use auto config?

		n

		result> # paste the token from above into this space. It should start with curly brackets {”access_token”: ”…….”}

		# hit enter
:::

You should now see a little summary showing the name of your remote in square brackets and some of the settings that you specified below:

:::{code-block} bash
[mydropbox]
type = dropbox
chunk_size = 150M
token = {”access_token”:....}

# Hit q to quit
:::


To test that rclone is correctly connected to your dropbox type this:

:::{code-block} bash
# note if you have a lot stored in your dropbox you may want to specify a more specific path here, otherwise it will take a while to load your directory contents
rclone ls mydropbox:  
:::
This command should print out a list of everything in your dropbox.

To copy over all of your files from dropbox to Explorer run the following:
:::{code-bash} bash
rclone copy mydropbox: test_dropbox
:::

:::{note}
The destination to copy your files can be the file path (for example: /scratch/s.caplins/test_dropbox) or a relative path. If the destination folder (test_dropbox) does not already exist it will be created.

Please be aware of all directory quota limits when copying data. Your home directory in particular is not the best location for data transfer. Use /scratch or /projects instead.
:::

## Once rclone is configured move to the transfer node to transfer data

:::{code-block} bash
exit out of login node

ssh -i ~/.ssh/<username>-<generationdate> username@xfer.discovery.neu.edu

module load rclone

rclone copy mydropbox: path/where/you/want/the/file/dropbox # if file dropbox does not exist this will create it
:::
## Or transfer data using rclone in an sbatch script

Here is an example sbatch script you can modify to reflect your database name and transfer location

:::{code-block} bash
#!/bin/bash
#SBATCH --nodes=1
#SBATCH --ntasks=4
#SBATCH --time=12:00:00
#SBATCH --job-name=rclone
#SBATCH --mem=10G
#SBATCH --partition=short
#SBATCH --constraint=ib

module load rclone/1.72.0
rclone copy mydropbox:/path/if/needed /projects/<project_name>/destination_folder
:::

:::::

## Transfer via GUI Application

:::::{tab-set}
::::{tab-item} OOD's File Explorer

You can use OOD's File Explorer application to transfer data from different directories on the HPC and also to transfer data to and from your local machine to the HPC. 
::::
::::{tab-item} MobaXterm

MobaXterm

You can use MobaXterm to transfer data to and from the HPC. Please check out [MobaXterm](https://mobaxterm.mobatek.net/) to download MobaXterm.

Before you begin, make sure you have copied your SSH keys from the cluster to your local computer. See [Copy your SSH Keys from the cluster](https://rc-docs.northeastern.edu/en/latest/connectingtocluster/mac.html#copy-your-ssh-keys-from-the-cluster) for instructions. You will use your private key (`<username>-<generationdate>`, the file without the `.pub` extension).

1. Open MobaXterm.

2. Click **Session**, then select **SFTP**.

3. In the **Remote host** field, type `xfer.discovery.neu.edu`

4. In the **Username** field, type your Northeastern username.

5. In the **Port** field, type 22.

6. Click the **Advanced SFTP settings** tab and check **Use private key**.

7. Click the file icon in the private key field and select your private key from your `.ssh` folder (for example, `s.caplins-20261027T140127Z`). Do not select the `.pub` file.

8. Click **OK**. If MobaXterm asks for a password, leave it blank. Click **No** if prompted to save your password.

Note

If your key was created with a passphrase, MobaXterm will prompt for it when you connect.

You will now be connected to the transfer node and can transfer files through MobaXterm. Please refer to [MobaXterm](https://mobaxterm.mobatek.net/) for further information.
::::
::::{tab-item} FileZilla
FileZilla

You can use FileZilla to transfer data to and from the HPC. Please check out [FileZilla](https://filezilla-project.org/) to download.

Before you begin, make sure you have copied your SSH keys from the cluster to your local computer and set the correct permissions. See [Copy your SSH Keys from the cluster](https://rc-docs.northeastern.edu/en/latest/connectingtocluster/mac.html#copy-your-ssh-keys-from-the-cluster) for instructions. You will use your private key (`<username>-<generationdate>`, the file without the `.pub` extension).

1. Open FileZilla.

2. Go to **File** > **Site Manager** and click **New Site**. Give it a name, such as `Explorer Transfer`.

3. In the **Protocol** drop-down, select **SFTP - SSH File Transfer Protocol**.

4. In the **Host** field, type `xfer.discovery.neu.edu`

5. In the **Port** field, type 22.

6. In the **Logon Type** drop-down, select **Key file**.

7. In the **User** field, type your Northeastern username.

8. Click **Browse** next to the **Key file** field and select your private key from `~/.ssh` (for example, `s.caplins-20261027T140127Z`). Do not select the `.pub` file.

9. Click **Connect**.

Note

`~/.ssh` is a hidden folder. On a Mac, press Cmd+Shift+G in the file dialog and type `~/.ssh`, or press Cmd+Shift+. to show hidden files. On Windows, type `%USERPROFILE%\.ssh` in the file dialog's address bar.

Note

If FileZilla asks whether to convert your key to its own format, click **Yes**. FileZilla will save the converted copy and leave your original key unchanged. Also note that you do not need a password when using a key file.

You will now be connected to the transfer node and can transfer files through FileZilla. Please refer to [FileZilla](https://filezilla-project.org/) for further information.
::::

::::{tab-item} PuTTY
PuTTY

You can use PuTTY and its companion tools (PuTTYgen, PSFTP, and PSCP) to connect to the HPC and transfer data. Please check out [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) to download; the Windows installer (.msi) includes all of these tools.

Before you begin, make sure you have copied your SSH keys from the cluster to your local computer. See [Copy your SSH Keys from the cluster](https://rc-docs.northeastern.edu/en/latest/connectingtocluster/mac.html#copy-your-ssh-keys-from-the-cluster) for instructions. You will use your private key (`<username>-<generationdate>`, the file without the `.pub` extension).

**Step 1: Convert your private key to PuTTY format**

PuTTY cannot use OpenSSH-format keys directly, so you must convert yours to a `.ppk` file once.

1. Open **PuTTYgen** from the Start menu.

2. Click **Load**. In the file dialog, change the file type drop-down to **All Files (\*.\*)**, then select your private key.

3. Click **OK** when PuTTYgen confirms the key was imported successfully.

4. Click **Save private key** and save the file somewhere secure, such as `C:\Users\<you>\.ssh\<username>-<generationdate>.ppk`. If asked about saving without a passphrase, choose whichever fits your security needs.

**Step 2: Create a saved session**

1. Open **PuTTY**.

2. In the **Host Name** field, type `<username>@xfer.discovery.neu.edu`

3. In the **Port** field, type 22 and make sure **Connection type** is **SSH**.

4. In the left pane, go to **Connection** > **SSH** > **Auth** > **Credentials**. Under **Private key file for authentication**, click **Browse** and select your `.ppk` file.

5. Go back to **Session** in the left pane, type a name such as `Explorer Transfer` under **Saved Sessions**, and click **Save**.

**Step 3: Transfer files**

Using PSFTP, open a Command Prompt or PowerShell window and run:

    psftp -i C:\path\to\<username>-<generationdate>.ppk <username>@xfer.discovery.neu.edu

You can then use commands such as `put <filename>` to upload and `get <filename>` to download. Use `lcd` and `cd` to change the local and remote directories, and `put -r` or `get -r` for directories.

Alternatively, using PSCP, a single command transfers a file. This example copies a file to your `/scratch` space:

    pscp -i C:\path\to\<username>-<generationdate>.ppk <filename> <username>@xfer.discovery.neu.edu:/scratch/<username>

To copy a directory from the HPC to your current local directory:

    pscp -r -i C:\path\to\<username>-<generationdate>.ppk <username>@xfer.discovery.neu.edu:/scratch/<username>/test-data .

Note

If you want a graphical interface for browsing and dragging files, use FileZilla or MobaXterm instead, as described in the other tabs.
::::
:::::

[FileZilla]: https://filezilla-project.org/
[MobaXterm]: https://mobaxterm.mobatek.net/
[macFUSE]: https://osxfuse.github.io/
