### 1) gulp watch
Watches style.sass and all the sass-partials and compiles the css
### 2) gulp serve
Watches local changes, runs the sass task, and uses browserSync to dynamically reload your browser
### 3) gulp deploy
Deploys theme, based on config.json. Note: this deploy task is ssh based, so your server needs to allow you to connect over ssh. If you are not on the 11 online team, you'll also need to change the username in gulpfile.js