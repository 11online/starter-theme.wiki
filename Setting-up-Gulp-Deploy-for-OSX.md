The deploy task uses rsync, which should already be installed. The script is setup for multiple environments (staging and production), so setup your config.json file and to deploy to production run: 
```
gulp deploy --prod
```
To deploy to staging run: 
```
gulp deploy --staging
```
Or since staging is default simply run:
```
gulp deploy
```