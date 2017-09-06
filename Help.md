This page describes the purpose and usage of each command of the GIN command
line client. The same information can be obtained from the client with the
command
```
gin help <command>
```

### Logging in

USAGE

    gin login [<username>]

DESCRIPTION

    Login to the GIN services

ARGUMENTS

    <username>
        If no username is specified on the command line, you will be
        prompted for it. The login command always prompts for a
        password.


### Logging out

USAGE

    gin logout

DESCRIPTION

    Logout of the GIN services

    This command takes no arguments.


### Creating repositories on the server

USAGE

    gin create [<name>] [<description>]

DESCRIPTION

    Create a new repository on the GIN server.

ARGUMENTS

    <name>
    The name of the repository. If no <name> is provided, you will be prompted
    for one. If you want to provide a description, you need to provide a
    repository name on the command line. Names should contain only alphanumeric
    characters, '-', and '_'.

    <description>
        A repository description (optional). The description should be
        specified as a single argument. For most shells, this means the
        description should be in quotes.

EXAMPLES

    Create a repository. Prompt for name

        $ gin create

    Create a repository named 'example' with a description

        $ gin create example "An example repository"

    Create a repository named 'example' with no description

        $ gin create example

### Viewing the status of local files

USAGE

    gin ls [--short, -s] [<filenames>]...

DESCRIPTION

    List one or more files or the contents of directories and the status of the
    files within it. With no arguments, lists the status of the files under the
    current directory. Directory listings are performed recursively.

    In the short form, the meaning of the status abbreviations is as follows:
        OK: The file is part of the GIN repository and its contents are
        synchronised with the server.
        NC: The local file is a placeholder and its contents have not been
        downloaded.
        MD: The file has been modified locally and the changes have not been
        recorded yet.
        LC: The file has been modified locally, the changes have been recorded
        but they haven't been uploaded.
        ??: The file is not under repository control.

ARGUMENTS

    --short, -s
        Print listing in short form.

    <filenames>
        One or more directories or files to list.

### Unlocking and locking files for editing

USAGE

    gin unlock [<filenames>]...

DESCRIPTION

    Unlock one or more files for editing. Files added to the repository are
    left in a locked state, which allows reading but prevents editing. In order
    to edit or write to a file, it must first be unlocked. When done editing,
    it is recommended that a file be locked again, using the 'lock' command,
    which records changes in the repository.

    After performing an 'upload', 'download', or 'get', affected files are
    reverted to a locked state.

    Unlocking a file takes longer depending on the size of the file.

ARGUMENTS

    <filenames>
        One or more directories or files to unlock.

USAGE

    gin lock [<filenames>]...

DESCRIPTION

    Lock one or more files after editing. After unlocking files for editing,
    using the 'unlock' command, it is recommended that they be locked again.
    This records any changes made and prepares a file for upload to the GIN
    server.

    Locked files are replaced by symbolic links in the working directory.

    After performing an 'upload', 'download', or 'get', affected files are
    reverted to a locked state.

    Unlocking a file takes longer depending on the size of the file.

ARGUMENTS

    <filenames>
        One or more directories or files to lock.
### Retrieving a repository from the server

USAGE

    gin get <repopath>

DESCRIPTION

    Download a remote repository to a new directory and initialise the directory
    with the default options. The local directory is referred to as the 'clone' of
    the repository.

ARGUMENTS

    <repopath>
        The repository path <repopath> must be specified on the command line.
        A repository path is the owner's username, followed by a "/" and the
        repository name.

EXAMPLES

    Get and intialise the repository named 'example' owned by user 'alice'

        $ gin get alice/example

    Get and initialise the repository named 'eegdata' owned by user 'peter'

        $ gin get peter/eegdata


### Uploading changes to the server

USAGE

    gin upload [<filenames>]...

DESCRIPTION

    Upload changes made in a local repository clone to the remote repository on
    the GIN server. This command must be called from within the local
    repository clone. Specific files or directories may be specified.
    All changes made will be sent to the server, including addition of new
    files, modifications and renaming of existing files, and file deletions.

ARGUMENTS

    <filenames>
        One or more directories of files to upload and update.

### Downloading changes from the server

USAGE

    gin download [--content]

DESCRIPTION

    Downloads changes from the remote repository to the local clone. This will
    create new files that were added remotely, delete files that were removed,
    and update files that were changed.

    Optionally downloads the content of all files in the repository. If
    'content' is not specified, new files will be empty placeholders. Content
    of individual files can later be retrieved using the get-content command.

ARGUMENTS

    --content
        Optionally download the content for all files in the repository.

### Retrieving file contents

USAGE

    gin get-content [<filenames>]...

DESCRIPTION

    Download the content of the listed files. The get-content command is
    intended to be used to retrieve the content of placeholder files in a local
    repository. This command must be called from within the local repository
    clone. With no arguments, downloads the content for all files under the
    working directory, recursively.

ARGUMENTS

    <filenames>
        One or more names of files or directories to retrieve.

### Removing local file contents

USAGE

    gin remove-content [<filenames>]...
    gin rmc [<filenames>]...

DESCRIPTION

    Remove the content of local files. This command will not remove the content
    of files that have not been already uploaded to a remote repository, even
    if the user specifies such files exclusively.  Removed content can be
    retrieved from the server by using the 'gin download' command.  With no
    arguments, removes the content of all files under the current working
    directory, as long as they have been safely uploaded to a remote
    repository.

    Note that after removal, placeholder files will remain in the local
    repository. These files appear as 'No Content' when running the 'gin ls'
    command.

ARGUMENTS

    <filenames>
        One or more names of files or directories to remove.

### Listing repositories on the server

USAGE

    gin repos [<username>]
    gin repos -s, --shared-with-me
    gin repos -p, --public


DESCRIPTION

    List repositories on the server that provide read access. If no argument is
    provided, it will list the repositories owned by the logged in user. If no
    user is logged in, it will list all public repositories.

ARGUMENTS

    -s, --shared-with-me
        List all repositories shared with the logged in user.

    -p, --public
        List all public repositories.

    <username>
        The name of the user whose repositories should be listed.  This
        consists of public repositories and repositories shared with the logged
        in user.

### Getting user info

USAGE

    gin info [<username>]

DESCRIPTION

    Print user information. If no argument is provided, it will print the
    information of the currently logged in user.

    Using this command with no argument can also be used to check if a user is
    currently logged in.

ARGUMENTS

    <username>
        The name of the user whose information should be printed. This can be
        the username of the currently logged in user, in which case the command
        will print all the profile information with indicators for which data
        is publicly visible. If it is the username of a different user, only
        the publicly visible information is printed.

### Printing or adding keys

USAGE

    gin keys [-v | --verbose]
    gin keys --add <filename>

DESCRIPTION

    List or add SSH keys. If no argument is provided, it will list the
    description and fingerprint for each key associated with the logged in
    account.

    The command can also be used to add a public key to your account from an
    existing filename (see --add argument).

ARGUMENTS

    -v, --verbose
        Verbose printing. Prints the entire public key when listing.

    --add <filename>
        Specify a filename which contains a public key to be added to the GIN
        server.

EXAMPLES

    Add a public key to your account, as generated from the default ssh-keygen
    command

        $ gin keys --add ~/.ssh/id_rsa.pub
