# Pull Code

```
stage('Pull code from branch main') {
            steps {
                git branch: 'main', url: 'https://github.com/Mrsmithz/Project-SW-Dev-and-Env.git'
            }
        }
```

# Download dependency

```
stage('Download dependency') {
            steps {
                dir('frontend') {
                    sh 'yarn install'
                }
            }
        }
```

# Run Unit Test

```
stage('Run unit test') {
            steps {
                dir('frontend') {
                    sh 'yarn unit-test'
                }
            }
        }
```

# Run Component Test


```
stage('Create unit test report') {
            steps {
                dir('frontend') {
                    sh 'yarn unit-test'
                    publishHTML([allowMissing: false, alwaysLinkToLastBuild: false, keepAll: true, reportDir: './reports', reportFiles: 'index.html', reportName: 'Unit Test Report', reportTitles: 'Unit Test Report'])
                }
            }
        }
```

# Build
```
stage('Build') {
            steps {
                dir('frontend') {
                    sh 'yarn build'
                }
            }
        }
```
# Deploy
# Run E2E Test
# Notification