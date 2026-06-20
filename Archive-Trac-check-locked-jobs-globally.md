# Check Locked Jobs Globally

> Legacy Trac archive page imported from `check_locked_jobs_globally`. Source: [https://genapp.rocks/wiki/wiki/check_locked_jobs_globally](https://genapp.rocks/wiki/wiki/check_locked_jobs_globally). Review age, links, and examples before treating as current.

# to see what jobs are locked

```
$ mongo applicationname
> db.joblock.find()
[only locked jobs will be listed]
> ^C
bye
```
