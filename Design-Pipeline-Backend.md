# Pull Code
```
stage('Pull code from branch main') {
    steps {
        git branch: 'main', url: 'https://github.com/Mrsmithz/Project-SW-Dev-and-Env.git'
    }
}

```
Stage 1 Pull Code มาจาก Branch main
# Download dependency
```
stage('Download dependency') {
    steps {
        dir('backend') {
            sh 'npm install'
        }
    }
}
```
Stage 2 ทำการ download dependency
# Run Unit Test
```
```
# Run Component Test
```
```
# Deploy
```
```