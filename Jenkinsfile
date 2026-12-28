pipeline {
    agent any {
        triggers {
            githubPush()
        }

    environment {
        DEPLOY_SERVER = 'ubuntu@13.207.203.240'
        APP_DIR = '/opt/python-app'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/93Anil/jenkins-automation.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    python3 -m venv venv
                    ./venv/bin/pip install -r requirements.txt
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                    python3 -m py_compile app.py
                '''
            }
        }

        stage('Deploy') {
            steps {
                sshagent(credentials: ['deploy-ssh-key']) {
                    sh '''
                        ssh -o StrictHostKeyChecking=no $DEPLOY_SERVER \
                            "sudo mkdir -p $APP_DIR &&
                             sudo chown ubuntu:ubuntu $APP_DIR"

                        scp -o StrictHostKeyChecking=no \
                            app.py requirements.txt \
                            $DEPLOY_SERVER:$APP_DIR/

                        ssh -o StrictHostKeyChecking=no $DEPLOY_SERVER \
                            "cd $APP_DIR &&
                             python3 -m venv venv &&
                             ./venv/bin/pip install -r requirements.txt"

                        ssh -o StrictHostKeyChecking=no $DEPLOY_SERVER \
                            "sudo tee /etc/systemd/system/python-app.service > /dev/null <<'EOF'
[Unit]
Description=Python Web Application
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/opt/python-app
ExecStart=/opt/python-app/venv/bin/gunicorn --workers 2 --bind 0.0.0.0:5000 app:app
Restart=always

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload &&
sudo systemctl enable python-app &&
sudo systemctl restart python-app"
                    '''
                }
            }
        }
    }
}
}
