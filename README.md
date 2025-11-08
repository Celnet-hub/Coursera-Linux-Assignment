# Coursera-Linux-Assignment

## Description
In this scenario, As one of ABC Inc.'s most trusted Linux developers, I have been tasked with creating a script called `backup.sh` which runs every day and automatically backs up any encrypted password files that have been updated in the past 24 hours.

## Source File

```bash
wget https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBM-LX0117EN-SkillsNetwork/labs/Final%20Project/important-documents.zip

```

## Unzip the archived file

```bash
unzip -DDo important-documents.zip

```

## Create a crontab that runs every one minute

- grant execute permission to user
`chmod u+x backup.sh`

- Move bash script to bin folder 
`mv backup.sh /usr/local/bin/backup.sh`

- run `crontab -e` and insert the following command
```bash
* * * * * /usr/local/bin/backup.sh /home/project/important-documents /home/project
```

Remember to comment your cron job to avoid resource constraints