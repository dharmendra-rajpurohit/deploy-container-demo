```
    Create repository called "deploy-container-ecr" in you git hub 

```

```
Clone the repository 

 git clone https://github.com/drraoailab/deploy-container-ecr.git

```

```
Under project folder 

create "Dockerfile"

```

```

FROM node:14

WORKDIR /usr/src/app

COPY package.json .
RUN npm install 
COPY . .

EXPOSE 3000

CMD ["node", "index.js"]

```


```
Create index.js
```

```
const http = require('http');

const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/html' });
  res.end('<h1>Hello, this is an H1 tag from Node.js!</h1>');
});

const PORT = 3000;
server.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
}
);


```



```
Create package.json
```

```

{
    "name": "docker_nodejs_demo",
    "version": "1.0.0",
    "description": "",
    "main": "index.js",
    "scripts": {
      "test": "echo \"Error: no test specified\" && exit 1"
    },
    "keywords": [],
    "author": "",
    "license": "ISC",
    "dependencies": {
      "config": "^3.3.6",
      "express": "^4.17.1"
    }
  }



```

```

Create Repository under ECR Registry 

name : github-sample

```

```
configure these two ID for actions 

CREATE NEW USER 
 Where User required "AmazonEC2ContainerRegistryFullAccess"


GENERATE 

 AWS_ACCESS_KEY_ID 
 AWS_SECRET_ACCESS_KEY 
 ```


```
add these keys with values in docker project repository

UNDER SECRETS AND VALUES 

```

```
Create Github action flow file 
```

```
name: Build and push image to ECR

on: push
  

jobs:
  
  build:
    
    name: Build Image
    runs-on: ubuntu-latest

   
    steps:

    - name: Check out code
      uses: actions/checkout@v2
    
    - name: Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v1
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: us-east-1

    - name: Login to Amazon ECR
      id: login-ecr
      uses: aws-actions/amazon-ecr-login@v1

    - name: Build, tag, and push image to Amazon ECR
      env:
        ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
        ECR_REPOSITORY: github-sample
        IMAGE_TAG: sample_image
      run: |
        docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG .
        docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG

```

```

RUN ACTIONS BY USING 

IN ROOT DIRECTORY OF YOUR PROJECT 

git add . 
git commit -m "Commit 1"
git push 

```

```

FROM AWS CONTAINER REGISTERY CLICK ON github-sample

UNDER IMAGE URI SECTION 

COPY URL 

LOOKS SIMILAR TO " 048648750621.dkr.ecr.us-east-1.amazonaws.com/github-sample:sample_image"

POST SUCCESSFUL DEPLOYMENT 
```

```

CREATE POD MANIFEST AND DEPLOY IN TO KUBERNETES CLUSTER USING AWS CLI 

```

```
example2.yaml

apiVersion : v1
kind : Pod
metadata :
  name : test-ecr 
  labels :
    app : ecr
    tier : dev

spec :
  containers :
    - name : ecr-container
      image : 048648750621.dkr.ecr.us-east-1.amazonaws.com/github-sample:sample_image

      
```

```
IN AWS CLI 

kubectl create -f example2.yaml
kubectl get po

MAKE SURE POD IS IN RUNNING STATE 

```




