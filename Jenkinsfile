pipeline { 
    agent none 
    stages { 
        stage('Built') { 
            agent { label 'Built' } 
            steps { 
                deleteDir() 
                // 1. Check out your active "Test-html" repository
                git url: 'https://github.com/essackrafeek-786/Test-html.git', branch: 'main'
                
                sh ''' 
                echo "Repository files:" 
                ls -la
                ''' 
                // 2. Stash everything checked out from the root directory
                stash name: 'webpage', includes: '**/*' 
            } 
        } 
        stage('Deploy') { 
            agent { label 'Deploy' } 
            steps { 
                deleteDir() 
                unstash 'webpage' 
                sh ''' 
                sudo rm -rf /var/www/html/* 
                
                # Fixed comment style: Copies everything directly to /var/www/html/
                sudo cp -r . /var/www/html/ 
                
                echo "Deployed website files:" 
                ls -la /var/www/html/ 
                ''' 
            } 
        } 
    } 
}
