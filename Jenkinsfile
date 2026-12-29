library identifier: 'library@master', retriever: modernSCM([
	$class: 'GitSCMSource',
	remote: '/var/share/pipeline-library'
])

node {
	env.PROJECT_NAME = 'pb-spf-test'
	env.DOCKER_IMAGE = 'rogerdz/shopify:node-24'
        env.CUSTOM_WEBHOOK_VALIDATE_ENDPOINT = 'https://app-dev.nomgraph.com/api/coding/cicd/validation-result'
	
        def steps = shopifySteps()
	runPipeline(steps)
}

def shopifySteps() {
	return {
    	stage('Build') {
        	// The image unpacks its tools after the container starts, gitleaks near the end, and removes
        	// the archive when done. Without this wait "Detect Secrets" can fail: "gitleaks: not found".
        	sh 'for i in $(seq 1 60); do [ -f /usr/bin/gitleaks.tar.gz ] || exit 0; sleep 1; done; echo "gitleaks was not unpacked in 60 s"; exit 1'
        	sh "node -v"
        	checkout scm
    	}

    	if (env.BRANCH_NAME.startsWith('PR')) {
        	stage('Validate PR') {
            	prChangedFile()
            	validateNodeCode()
        	}
    	} else {
        	stage('Validate Commit') {
            	commitChangedFile(currentBuild)
            	validateNodeCode()
        	}
    	}
	}
}
