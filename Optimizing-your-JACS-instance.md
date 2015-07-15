To optimize your JACS instance you can do so by adjusting the App Engine instance as well as your Cloud SQL instance. First make sure that your App Engine and Cloud SQL instance is on the same continent as you are on, and that the Cloud SQL is set up to follow your App Engine instance.

## Optimizing your App Engine instance
The two most common things to optimize in your App Engine is scale (handle many simultaneous requests) and latency (how long each request takes).

### Scaling App Engine
Read [App Engine Instance Scaling](https://cloud.google.com/appengine/docs/python/modules/#Python_Instance_scaling_and_class).

JACS is a single module, and you con configure it by following the advice above and editing the app.yaml file.

## Optimizing your Cloud SQL instance
Select your Cloud SQL tier depending on the amount of queries per second and the mount of data you have. The bigger the tier the more ram your instance will have.

Also look at the [MySQL server parameters](https://dev.mysql.com/doc/refman/5.6/en/server-parameters.html) some of which you can tweak. Read [Tips for working with MySQL flags](https://cloud.google.com/sql/docs/mysql-flags#tips-heap) to read more about what flags you might want to use.
