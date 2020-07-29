# Serverless

## Install Serverless
```bash
npm install -g serverless
```

## Create new service
* In the directory where you develop the service
```bash
serverless create --template aws-nodejs --path my-service
```

## Remote
### Create IAM user
* Go to IAM page > Users > new user
* Grant programmatic access
* Attach existing policies directly > AdministratorAccess
* Ignore tags
* Create User

### Configure serverless with user
```bash
serverless config credentials --provider aws --key xxxxxxxxxxxxxx --secret xxxxxxxxxxxxxx
```

### Configure region
```bash
vi serverless.yml

  stage: dev                                                                    
  region: eu-west-2                               ```
```

### Deploy to aws
```bash
serverless deploy -v

# which will deploy everything and give you the endpoint
endpoints:
  GET - https://v69b1ygn03.execute-api.eu-west-2.amazonaws.com/dev/users/create
```

* and test it
```bash
serverless invoke -f hello -l
```

## Offline
* Configure npm
```bash
npm init
```

* Install offline serverless
```bash
npm install serverless-offline --save-dev

# and configure it
vi serverless.yml

# add these lines
plugins:
  - serverless-offline
```

* Run it locally
```bash
serverless offline start

#this will then give you the available endpoint
http://localhost:3000/dev/users/create
```
