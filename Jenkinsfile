pipeline {
    agent any

    stages {
        stage('Execute Playbook') {
            steps {
                ansiblePlaybook(
                    installation: 'ansible',
                    playbook: '/etc/ansible/site.yml',
                    inventory: '/etc/ansible/hosts',
                    disableHostKeyChecking: true
                )
            }
        }
    }
}
