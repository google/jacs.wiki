You might want to have a dev version of JACS in addition to a production version so that you can verify that your data looks good before you go live with it.

Here is a quick tutorial on to set it up. Before you start this document assumes that you already [have JACS running](https://github.com/google/jacs/wiki/Deployment-guide).

1. [Create a new dev database](https://cloud.google.com/sql/docs/create-database) in your Cloud SQL instance. Call it `jacs_dev`. You should then push your data to your `jacs_dev` database

2. check out a second copy of jacs (or use Git branches if you're comfortable with that). This will be your dev instance, you can check out JACS with

     $ git clone https://github.com/google/jacs.git jacs_dev

3. Configure your dev instance to talk to the dev database, by modifying the constants in the beginning of `api.py`. Edit the following fields

         _INSTANCE = 'google-cloud-project:cloudsql-instance'
         _GEOMETRY_FIELD = 'geometry'
         _MYSQL_HOST = '192.168.123.123'
         _MYSQL_DATABASE = 'jacs_dev'
         _MYSQL_USER = 'root'
         _MYSQL_PASSWORD = 'changeme'

4. Push your jacs_dev instance

        $ gcloud preview app deploy --version dev

5. You can now access your dev instance at `dev.yourapiaryproject.appspot.com`

Now your dev appengine version will always point to your jacs_dev database and your production data is in the `jacs` database.

To swap the dev to become the new production, you need to do access your cloud sql server and rename the `jacs` database to `jacs-old`, rename your `jacs_dev` to `jacs` and create a new `jacs_dev` database. With the mysql command line you can run the following commands

     $ mysql -h yourmysqlIP -u root -p
     mysql> RENAME DATABASE jacs TO jacs_old;
     mysql> RENAME DATABASE jacs_dev TO jacs;
     mysql> CREATE DATABASE jacs_dev CHARACTER SET utf8;
