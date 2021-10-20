This wiki shows how to succeed to a production phase, building and deploying intergraph project on a server.

# Credentials

## Server credentials
Host : sftp://134.93.14.222

user : intergraph

password : Q469daeSYSNRBXgU

## Database credentials

DBHOST=bolt://jlu-buster.mni.thm.de:10211

DBUSER=neo4j

DBPW=1234

# Clone git repository on the server

In order to easily deploy project, we recommand to clone git repo on the server side. 

Once you have done with that, you will only need to `git pull` to retrieve recent commits on master branch.

You will probably need server authorizations to do git commands.

## Clone repository
1. Connect to server via ssh command on a terminal : `ssh intergraph@134.93.14.222`
2. Move to `var/www/html/regesta` directory (it should already exists a cloned project). 
3. Git clone the project : `git clone https://github.com/kuczera/intergraph.git`


# Build app

Frontend: 
Go to the intergraph-frontend folder 

Open `./src/environments/environment.prod.ts` and modify the `apiUrl` variable to listen to corresponding backend url.
In our case, you have to put `http://134.93.14.222:8080` which is the ip address of our server.

Run `ng build --prod` to build the project.
The build artifacts will be stored in the `dist/` directory.

If the frontend is in a subfolder of the server (like in http://134.93.14.222/regesta) you need to modify the produced index.html:
\<base href="/regesta/"\>

Backend:
Make sure that database creditentials are correctly written in `.env` file.
Go to the intergraph-backend folder and run `npm run build`. 
The build artifacts will be stored in the dist/ directory of backend.
Caution: the frontend apiUrl (environment.prod.ts) must match with the backend listen port (index.ts)


# Transfer Front-end static files 

1. Connect to the server adress using sftp protocol.
2. Frontend; Drag files from `dist/` folder to `/var/www/html/regesta` folder.
3. Backend; Drag files from `dist/` folder to `/var/www/html/regesta/intergraph/intergraph-backend/dist` folder.
4. Backend: if the bolt access to the database changed, drag the intergraph-backend/.env file to intergraph-backend/src

# Running Back-end processus

Since static files are uploaded on the server, all we have left is to run backend to allow dialog with database. 

1. Connect to server via ssh command on a terminal : `ssh intergraph@134.93.14.222`
2. Move to /var/www/html/regesta/intergraph/intergraph-backend/dist
3. Type `pm2 start "npm run start" --name "regesta"` command to start backend
