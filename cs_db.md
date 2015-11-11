<h1>sqlite3</h1>
<h2>Description</h2>
<p>one file with the data</p>
<h2>Positive</h2>
<p>good for the start, transfer of the file together with code via git push/pull</p>
<h2>Negative</h2>
<p>not supported by heroku</p>

<h1>postgresql</h1>
<h2>Description</h2>
<p>database, required for heroku deployment, transfer of the data via database dump</p>
<h2>Code</h2>
<p>get data from heroku</p>
    heroku pg:backups capture</br>
    curl -o latest.dump `heroku pg:backups public-url`</br>
<p>einspielen</p>
    pg_restore --verbose --clean --no-acl --no-owner -U sonja -d aocqa_development latest.dump

<p>Source of information <a href="https://devcenter.heroku.com/articles/heroku-postgres-import-export">heroku</A>