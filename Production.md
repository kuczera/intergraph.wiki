This wiki shows how to succeed to a production phase, building and deploying intergraph project on a server.

# Build Front-end Project

To deploy on production open `./src/environments/environment.prod.ts` and modify the `apiUrl` variable to listen to corresponding backend url.

Run `ng build` to build the project. The build artifacts will be stored in the dist/ directory. 

# Transfer Front-end static files 

1. Connect to the server adress using sftp protocol.
2. Drag static files (including index.html) from dist/ folder to var/www/html/ destination folder.

# Running Back-end processus

Since static files are uploaded on the server, all we have left is to run backend to allow dialog with database. 

1. Connect to server via ssh command on a terminal : `ssh intergraph@134.93.14.222`
2. Move to clone the back-end directory of the project repository (Intergraph clone repository should be place on /var/www/html/)
3. Run `pm2 start "npm run start"` command to start backend
