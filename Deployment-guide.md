In this guide you will learn how to set up your own JACS instance on [App Engine](https://cloud.google.com/appengine/). This is a step by step guide that tries to cover also the basics

0) Requirements: Python 2.7 and [pip 1.4 or later](http://www.pip-installer.org/en/latest/installing.html)

1) Install the [Google cloud SDK](https://cloud.google.com/sdk/)

2) Create a Cloud project in the  [Google Developers Console](https://console.developers.google.com/project)

3) [Create a Cloud SQL instance](https://cloud.google.com/sql/docs/create-instance)

**NOTE!** \*Be sure to choose MySQL version *5.6.* This is important, otherwise the spatial queries will fail!\*

**CLI** You can also use the command line by running these commands, which will create a Cloud SQL instace called `jacs` (for more information please refer to the [gcloud sql manual](https://cloud.google.com/sdk/gcloud/reference/sql/)):

    $ gcloud config set project YOUR_PROJECT_ID
    $ gcloud sql instances create --database-version="MYSQL_5_6" jacs

4) Now you have a Cloud SQL instance and are ready to check out the jacs code:

    $ git clone https://github.com/google/jacs.git
    $ cd jacs
    $ pip install -r requirements.txt -t lib

5) Test that everything works as expected by launching the local instance server

    $ gcloud preview app run app.yaml

**Note** that you will need to update the api.py file to update the mysql database connection information, so that JACS can connect to your Cloud SQL database. You can also use a local MySQL for the preview app server, when developing.

6) If everything goes as expected shut down the preview app and deploy!

    $ gcloud preview app deploy
