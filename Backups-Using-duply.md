## Backups

The items to be backed up are listed in the "exclude" file in the duply profile.  (As the duply documentation states, this is the duplicity globbing file and the file name is misleading.)

- /home/ubuntu/dev - contains the local git repository and working directory for our custom version of BBB.  Also contains the BBB development tools.  (Since we may not to commit changes to even the local git repository, backing up saves our changes.)
- /var/bigbluebutton - contains the meeting recordings, configurations, etc.
- /var/www/bigbluebutton-default/chats - chat transcripts
- /etc/bigbluebutton - contains nginx configuration.  The development instructions recommend putting custom nginx configurations in this folder.
- /usr/share/red5/webapps - contains custom Red5 web applications

/etc/duply/bbb/exclude should contain:

````
+ /home/ubuntu/dev
+ /var/bigbluebutton
+ /var/www/bigbluebutton/default/chats
+ /etc/bigbluebutton
+ /usr/share/red5/webapps
- **
````

and /etc/duply/bbb/exclude should contain:

````
# The S3 destination followed by bucket name, and AWS credentials
TARGET="s3://s3.amazonaws.com/example.com/"
TARGET_USER="IAM_USER_ACCESS_KEY_ID"
TARGET_PASS="IAM_USER_SECRET_ACCESS_KEY"

# Your GPG key
GPG_KEY=YOUR_GPG_KEY
GPG_PW=YOUR_GPG_PASSWORD

# How long to keep backups for
#MAX_AGE="1M"

# How many full backups to retain
MAX_FULL_BACKUPS=2

# How often to run a full backup
MAX_FULLBKP_AGE=1W
DUPL_PARAMS="$DUPL_PARAMS --full-if-older-than $MAX_FULLBKP_AGE "

# Reduce number of files in S3 bucket by increasing volume size from default of 25MB
VOLSIZE=250
DUPL_PARAMS="$DUPL_PARAMS --volsize $VOLSIZE "

# The source of your backup (back up everything specified in ./exclude)
SOURCE=/
````

These definitions can be interleaved with the comments in the generated file.

The /etc/duply/bbb/conf file can be created by entering

````shell
sudo mkdir /etc/duply
sudo duply bbb create
````

After editing the files, check for validity using

````shell
sudo duply bbb status
````

and then back up /etc/duply/bbb so you have it when restoring the backups made with this duply profile.

(Note that you could use multiple duply profiles with differing retention schemes, performing full backups less often on items that do not change often, such as the custom code, and more frequently on meeting recordings.)