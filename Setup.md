# U-create Database Services ( UDS )

## How to install project on local
  
    Open CLI and run following commands to set up at local:
   - **Clone the project**
        >
            git clone https://github.com/parshant-ucreate/db_test.git

   - **Set permissions**
       >
            sudo chmod -R 777 { project-storage-path }
            sudo chmod -R 777 { project-bootstrap-path }

   - **Go to project directory**
       >
            cd {project-directory}        

   - **Install the dependencies**    
       >
           composer install
  

## Database installation
- **How to install postgresql ( Ubuntu )**
    >
        sudo apt-get install postgresql postgresql-contrib
- **Which UI being used to connect to DB**
    >
        pgadmin
- **Create  database**
    >
         1. login to pgsql
          sudo psql -h localhost -U postgres    
           2. create database {database_name};

## Post Installation steps
 - **Run database migrations**
    >
        php artisan migrate

- **Start server**
    >
        php artisan serve
        The APP will be running on localhost:8000 now

## Environment Variables 
 Some of configuration are managed by **env variables** so to use the application some of the required env variables are: 
 >
    AWS_ACCESS_KEY_ID=123456
    AWS_SECRET_ACCESS_KEY=123456
    AWS_DEFAULT_REGION=region
    AWS_BUCKET=bucket_name
    BUCKET_URL=https://s3.{region}.amazonaws.com/{bucket_name}/
    DATABASE_LOGS_DIRECTORY='/var/log/postgresql/'
    BACKUP_DEFAULT_TIME = 0 # in minutes