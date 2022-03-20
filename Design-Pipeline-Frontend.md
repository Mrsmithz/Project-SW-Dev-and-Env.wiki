# Pull Code

```
stage('Pull code from branch main') {
            steps {
                git branch: 'main', url: 'https://github.com/Mrsmithz/Project-SW-Dev-and-Env.git'
            }
        }
```
Stage 1  Pull Code มาจาก Branch main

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

Stage 2 download dependency ต่าง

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
Stage 3 ทำการ run unit test

# Create unit test reports
```
stage('Create unit test report') {
            steps {
                dir('frontend') {
                    script {
                        if (!fileExists('reports')) {
                            mkdir reports
                        }
                    }
                    sh 'yarn run unit-test 2> reports/unit.txt'
                    publishHTML([allowMissing: false, alwaysLinkToLastBuild: false, keepAll: true, reportDir: 'reports', reportFiles: 'unit.txt', reportName: 'Unit Test Report', reportTitles: 'Unit Test Report'])
                }
            }
        }
```
Stage 4 สร้าง unit test report

# Run Component Test


```
stage('Run component test') {
            steps {
                dir('frontend') {
                    sh 'yarn component-test'
                }
            }
        }
```
Stage 5 ทำการ run component test

# Create component test report
```
stage('Create component test report') {
            steps {
                dir('frontend') {
                    sh 'yarn run component-test 2> reports/component.txt'
                    publishHTML([allowMissing: false, alwaysLinkToLastBuild: false, keepAll: true, reportDir: 'reports', reportFiles: 'component.txt', reportName: 'Component Test Report', reportTitles: 'Component Test Report'])
                }
            }
        }
```
Stage 6 สร้าง component test report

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
Stage 7 ทำการ build โปรเจค
# Deploy
```
```
Stage 8 Deploy โปรเจค
# Run E2E Test
```
```
Stage 9 ทำการ run E2E test
# Notification
```
```
Stage 10 ทำการแจ้งเตือน