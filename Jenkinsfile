pipeline {
    agent none

    parameters {
        choice(name: 'COMPONENT',
               choices: [
                   'component3',
                   'component6',
                   'component7',
                   'mid_scale_component1',
                   'longevity_cluster_1',
                   'longevity_cluster_2'
               ],
               description: 'Select which component or longevity cluster to deploy and run tests for')

        booleanParam(name: 'SKIP_INSTALL', defaultValue: false, description: 'Skip deploy/install step')
        string(name: 'CB_VERSION', defaultValue: '8.5.0', description: 'Couchbase version')
        string(name: 'CB_BUILD', defaultValue: '1130', description: 'Couchbase build number')
        string(name: 'TEST_FILE', defaultValue: 'tests/2i/7.6/test_7_6_gsi_system_test.yml -scope tests/2i/neo/scope_neo_plasma_idx_dgm.yml', description: 'Test file path')

        choice(name: 'UPGRADE_MODE', choices: ['none', 'online', 'offline'],
               description: 'none: just run TEST_FILE. online: rolling swap rebalance through a spare host (UPGRADE_SPARE_HOSTS, or the pool host outside the cluster). offline: in place one node at a time (stop, dpkg -i, start, wait until healthy), in the same order as online. With online/offline, TEST_FILE is the pre-upgrade test (CB_VERSION/CB_BUILD), e.g. tests/upgrade/gsi_query/test_gsi_query_pre_upgrade.yml -scope tests/upgrade/gsi_query/scope_gsi_query_upgrade.yml, and must finish within DURATION; then upgrade.sh runs and POST_UPGRADE_TEST_FILE runs with -skip_setup.')
        booleanParam(name: 'SKIP_PRE_UPGRADE_SETUP_PHASE', defaultValue: false,
                     description: 'Upgrade the cluster that is already running instead of building one: skips the install and ' +
                                  'the pre-upgrade test (TEST_FILE), so the run is upgrade.sh then POST_UPGRADE_TEST_FILE. Needs ' +
                                  'UPGRADE_MODE online/offline and the provider.yaml of that cluster on the client (left by its ' +
                                  'earlier deploy). The source version is read from the cluster (CB_VERSION/CB_BUILD are ignored). ' +
                                  'No pre-upgrade workload runs during the upgrade, and post-upgrade validations compare against ' +
                                  'whatever baseline the last pre-upgrade run on this client captured.')
        booleanParam(name: 'SKIP_POST_UPGRADE_PHASE', defaultValue: false,
                     description: 'Stop after upgrade.sh: POST_UPGRADE_TEST_FILE is not run. The pre-upgrade test leaves its ' +
                                  'background workload containers running for the post-upgrade test to remove, so when the ' +
                                  'pre-upgrade test ran they are left running. With SKIP_PRE_UPGRADE_SETUP_PHASE the run is ' +
                                  'just the upgrade of the existing cluster.')
        string(name: 'UPGRADE_CB_VERSION', defaultValue: '', description: 'Couchbase version to upgrade to')
        string(name: 'UPGRADE_CB_BUILD', defaultValue: '', description: 'Couchbase build number to upgrade to')
        string(name: 'UPGRADE_CB_INSTALL_URL', defaultValue: '', description: 'Optional install URL for the upgrade version (overrides version/build)')
        string(name: 'UPGRADE_SPARE_HOSTS', defaultValue: '', description: 'Optional spare node IPs for online upgrade. Empty: the pool hosts the test keeps out of the cluster are used (e.g. the 12th host of component7 when the scope uses 11)')
        string(name: 'UPGRADE_SWAP_SEED', defaultValue: '', description: 'Optional upgrade.sh --swap-seed: replays the node order of an earlier run (printed as --swap-seed N). Empty: random order')
        choice(name: 'UPGRADE_DEPTH', choices: ['full', 'quick'], description: 'full: every block of the post/pre-upgrade tests. quick: skips plasma holes, BHIVE churn/recall, the post-upgrade rebalances and the long query suite (setup, upgrade and post-upgrade validations only). Read by test YAMLs as {{env `UPGRADE_DEPTH`}}')
        string(name: 'POST_UPGRADE_TEST_FILE', defaultValue: 'tests/upgrade/gsi_query/test_gsi_query_post_upgrade.yml -scope tests/upgrade/gsi_query/scope_gsi_query_upgrade.yml',
               description: 'Test (and -scope) run after the upgrade with -skip_setup; use the same scope as TEST_FILE')
        text(name: 'TEST_ENV', defaultValue: '',
             description: 'Optional extra environment for the test YAMLs, as YAML or JSON (a map of KEY: value), ' +
                          'exported for both the pre- and post-upgrade sequoia runs and read as {{env `KEY`}}. ' +
                          'Use this for the long tail of test tuning flags instead of adding a parameter each time, ' +
                          'e.g.  GSI_BHIVE: true\\nINDEX_REPLICAS: 2 . Keys must be valid env var names; pipeline-managed ' +
                          'variables (UPGRADE_MODE, UPGRADE_DEPTH, UPGRADE_SOURCE_VERSION, ...) ' +
                          'may not be overridden here.')
        string(name: 'SGW_VERSION', defaultValue: '3.2.0', description: 'Sync Gateway version')
        string(name: 'SGW_BUILD', defaultValue: '1234', description: 'Sync Gateway build number')
        string(name: 'CB_INSTALL_URL', defaultValue: '', description: 'Couchbase Server install URL')
        string(name: 'SEQ_PROVISION_BRANCH', defaultValue: 'master', description: 'Branch to checkout for sequoia-provision repo')
        string(name: 'SEQ_REPO_BRANCH', defaultValue: 'master', description: 'Branch to checkout for sequoia repo')
        string(name: 'SEQ_CHERRYPICK', defaultValue: '', description: 'Optional commit hash to cherry-pick in sequoia repo')

        string(name: 'SGW_INSTALL_URL', defaultValue: '', description: 'Sync Gateway install URL')
        booleanParam(name: 'WITH_SGW', defaultValue: false, description: 'Include Sync Gateway')
        booleanParam(name: 'NFS_LONGEVITY_TEST', defaultValue: false, description: 'Fetch NFS server from pool for longevity tests (poolId=nfs_server)')
        booleanParam(name: 'NFS_COMPONENT_TEST', defaultValue: false, description: 'Fetch NFS server from pool for component tests (poolId=nfs_server)')


        string(name: 'SCALE', defaultValue: '1', description: 'Scale parameter for sequoia')
        string(name: 'REPEAT', defaultValue: '1', description: 'Repeat parameter for sequoia')
        string(name: 'DURATION', defaultValue: '604800', description: 'Test duration in seconds')

        booleanParam(name: 'SHOW_TOPOLOGY', defaultValue: true, description: 'Show test topology')
        booleanParam(name: 'COLLECT_ON_ERROR', defaultValue: false, description: 'Collect data on error')
        booleanParam(name: 'STOP_ON_ERROR', defaultValue: false, description: 'Stop test on error')
        booleanParam(name: 'SKIP_CLEANUP', defaultValue: false, description: 'Skip cleanup phase')
        booleanParam(name: 'SKIP_TEARDOWN', defaultValue: true, description: 'Skip teardown phase')
        booleanParam(name: 'SKIP_TEST', defaultValue: false, description: 'Skip test execution')
        booleanParam(name: 'SKIP_SETUP', defaultValue: false,
                     description: 'Skip scope setup (cluster/bucket provisioning). Sequoia also treats this as a resumed run and skips one-time test setup: initial data load, collection creation, xdcr-setup, n2n encryption.')

        string(name: 'LOG_LEVEL', defaultValue: '0', description: 'Logging level (0–5)')

        string(name: 'DOCKER_CREDS_ID', defaultValue: 'sys_test_docker_cred',
               description: 'Jenkins usernamePassword credentials ID for Docker Hub. Set it to refresh the docker login before each test run; leave empty to reuse the existing login on the slave.')

        booleanParam(name: 'START_EAGLE_EYE', defaultValue: false,
                     description: 'After install, stop any running eagle eye (system_test_log_parser) build for this cluster master and start a fresh one')
        string(name: 'EMAIL_RECIPIENTS', defaultValue: '',
               description: 'Comma-separated recipients for the eagle eye run. Leave empty to keep the log parser job default.')

        // Git customization parameters
    }

    stages {
        stage('Select Target VM') {
            steps {
                script {
                    def config = [
                        component3: [vm: 'component-systest-client-3', ip: '172.23.216.124'],
                        component6: [vm: 'component-systest-client-6', ip: '172.23.216.126'],
                        component7: [vm: 'component-systest-client-7', ip: '172.23.216.125'],
                        mid_scale_component1: [vm: 'mid_scale_component-client-1', ip: '172.23.106.226'],
                        longevity_cluster_1: [vm: 'longevity-systest-client-1', ip: '172.23.105.35'],
                        longevity_cluster_2: [vm: 'longevity-systest-client-2', ip: '172.23.216.117']
                    ]

                    env.VM_NAME = config[params.COMPONENT]?.vm
                    env.SLAVE_IP = config[params.COMPONENT]?.ip

                    if (!env.VM_NAME || !env.SLAVE_IP) {
                        error "Unknown component: ${params.COMPONENT}"
                    }

                    echo ">>> Selected component: ${params.COMPONENT}"
                    echo ">>> Target VM: ${env.VM_NAME}"
                    echo ">>> Slave IP: ${env.SLAVE_IP}"
                    currentBuild.description = "Build: ${params.CB_VERSION} - ${params.CB_BUILD} | Component: ${params.COMPONENT} | VM: ${env.VM_NAME} | IP: ${env.SLAVE_IP}"

                }
            }
        }

        stage('Checkout Repositories') {
            agent { label "${env.VM_NAME}" }
            steps {
                script {
                    dir('/root/sequoia-provision') {
                        sh """
                            if [ ! -d .git ]; then
                                git clone https://github.com/couchbaselabs/sequoia-provision.git .
                            fi
                            git cherry-pick --abort || true
                            git reset --hard HEAD
                            git fetch origin
                            git checkout -B ${params.SEQ_PROVISION_BRANCH} origin/${params.SEQ_PROVISION_BRANCH}
                        """
                    }

                    dir('/opt/godev/src/github.com/couchbaselabs/sequoia') {
                        sh """
                            if [ ! -d .git ]; then
                                git clone https://github.com/couchbaselabs/sequoia.git .
                            fi
                            git cherry-pick --abort || true
                            git reset --hard HEAD
                            git fetch origin
                            git checkout -B ${params.SEQ_REPO_BRANCH} origin/${params.SEQ_REPO_BRANCH}
                        """

                        if (params.SEQ_CHERRYPICK?.trim()) {
                            sh """
                                ${params.SEQ_CHERRYPICK} || echo "Cherry-pick failed or conflicts found"
                            """
                        }

                        sh '''
                            export GOROOT=/usr/local/go
                            export GOPATH=/opt/godev
                            export PATH=$PATH:/usr/local/go/bin
                            export PROJECT=couchbaselabs
                            export GO111MODULE=on
                            cd /opt/godev/src/github.com/couchbaselabs/sequoia
                            go version

                            # Verify go.mod exists (should be in repository)
                            if [ ! -f go.mod ]; then
                                echo "ERROR: go.mod not found in repository. Please ensure the branch has go.mod checked in."
                                exit 1
                            fi

                            # Downgrade to compatible versions that work with Go 1.21
                            go get github.com/fsouza/go-dockerclient@v1.9.0
                            go get github.com/docker/docker@v20.10.24+incompatible

                            go mod tidy
                            go build -o sequoia
                        '''
                    }
                }
            }
        }

        stage('Deploy and Run Tests') {
            agent { label "${env.VM_NAME}" }
            steps {
                script {
                    echo ">>> SKIP_INSTALL parameter value: ${params.SKIP_INSTALL}"

                    // Fail fast, before the (multi-hour) install and pre-upgrade test run, when an upgrade is
                    // requested without a target version/build.
                    if (params.UPGRADE_MODE != 'none' &&
                        (!params.UPGRADE_CB_VERSION?.trim() || !(params.UPGRADE_CB_BUILD?.trim() || params.UPGRADE_CB_INSTALL_URL?.trim()))) {
                        error "UPGRADE_CB_VERSION and UPGRADE_CB_BUILD (or UPGRADE_CB_INSTALL_URL) are required for UPGRADE_MODE=${params.UPGRADE_MODE}"
                    }
                    // Upgrade an existing cluster: no install, no pre-upgrade test; upgrade.sh works from the
                    // provider.yaml the cluster's earlier deploy left on this client.
                    def skipPreUpgrade = params.SKIP_PRE_UPGRADE_SETUP_PHASE
                    if (skipPreUpgrade) {
                        if (params.UPGRADE_MODE == 'none') {
                            error 'SKIP_PRE_UPGRADE_SETUP_PHASE needs UPGRADE_MODE online or offline (there is nothing else to run)'
                        }
                        if (sh(returnStatus: true, script: 'grep -qE "^[0-9]+[.][0-9]+[.][0-9]+[.][0-9]+" /root/sequoia-provision/provider.yaml') != 0) {
                            error 'SKIP_PRE_UPGRADE_SETUP_PHASE: /root/sequoia-provision/provider.yaml on this client lists no hosts. ' +
                                  'It is written by deploy.sh; run the pipeline once without this flag to build the cluster.'
                        }
                        echo ">>> SKIP_PRE_UPGRADE_SETUP_PHASE: upgrading the existing cluster (no install, no pre-upgrade test)"
                    }
                    if (params.SKIP_POST_UPGRADE_PHASE && params.UPGRADE_MODE == 'none') {
                        error 'SKIP_POST_UPGRADE_PHASE needs UPGRADE_MODE online or offline (there is no post-upgrade phase otherwise)'
                    }

                    // Shared by deploy.sh and upgrade.sh (which freshly installs spare and swapped-out nodes)
                    def provisionCreds = [
                        usernamePassword(credentialsId: 'root', usernameVariable: 'SSH_USERNAME', passwordVariable: 'SSH_PASSWORD'),
                        usernamePassword(credentialsId: 'qe_db_cluster', usernameVariable: 'CONFIG_USERNAME', passwordVariable: 'CONFIG_PASSWORD'),
                        [$class: 'AmazonWebServicesCredentialsBinding', credentialsId: 'BACKUP_RESTORE_SYSTEMTEST_S3_ACCESS_KEYS', accessKeyVariable: 'AWS_ACCESS_KEY_ID', secretKeyVariable: 'AWS_SECRET_ACCESS_KEY'],
                        usernamePassword(credentialsId: 'BACKUP_RESTORE_SYSTEMTEST_AZURE_ACCESS_KEYS', usernameVariable: 'AZURE_STORAGE_ACCOUNT', passwordVariable: 'AZURE_STORAGE_KEY'),
                        string(credentialsId: 'BACKUP_RESTORE_SYSTEMTEST_AZURE_ENDPOINT', variable: 'AZURE_STORAGE_ENDPOINT'),
                        file(credentialsId: 'BACKUP_RESTORE_SYSTEMTEST_GCP_JSON', variable: 'GCP_SERVICE_ACCOUNT_FILE')
                    ]

                    withCredentials(provisionCreds) {
                        if (skipPreUpgrade) {
                            echo ">>> Skipping deploy/install step: SKIP_PRE_UPGRADE_SETUP_PHASE upgrades the existing cluster"
                        } else if (!params.SKIP_INSTALL) {
                            echo ">>> Starting Couchbase deployment..."
                            dir('/root/sequoia-provision') {
                                sh """
                                    export CONFIG_PASSWORD='${CONFIG_PASSWORD}'
                                    export SSH_PASSWORD='${SSH_PASSWORD}'
                                    export ANSIBLE_SSH_PASSWORD="$SSH_PASSWORD"
                                    export AWS_ACCESS_KEY_ID='${AWS_ACCESS_KEY_ID}'
                                    export AWS_SECRET_ACCESS_KEY='${AWS_SECRET_ACCESS_KEY}'
                                    export AZURE_STORAGE_ACCOUNT='${AZURE_STORAGE_ACCOUNT}'
                                    export AZURE_STORAGE_KEY='${AZURE_STORAGE_KEY}'
                                    export AZURE_STORAGE_ENDPOINT='${AZURE_STORAGE_ENDPOINT}'
                                    export GCP_SERVICE_ACCOUNT_FILE='${GCP_SERVICE_ACCOUNT_FILE}'
                                    ./deploy.sh \
                                        --cb-pool-id ${params.COMPONENT} \
                                        --cb-version ${params.CB_VERSION} \
                                        --cb-build ${params.CB_BUILD} \
                                        --sgw-version ${params.SGW_VERSION} \
                                        --sgw-build ${params.SGW_BUILD} \
                                        --cb-install-url '${params.CB_INSTALL_URL}' \
                                        --sgw-install-url '${params.SGW_INSTALL_URL}' \
                                        --with-sgw ${params.WITH_SGW} \
                                        --nfs-longevity-test ${params.NFS_LONGEVITY_TEST} \
                                        --nfs-component-test ${params.NFS_COMPONENT_TEST}
                                """
                            }
                            echo ">>> Deployment completed successfully"
                        } else {
                            echo ">>> Skipping deploy/install step as SKIP_INSTALL is true"
                        }
                    }

                    echo ">>> Preparing provider file..."
                    sh """
                        cp /root/sequoia-provision/provider.yaml /opt/godev/src/github.com/couchbaselabs/sequoia/providers/file/provider.yml
                    """
                    echo ">>> Provider file ready"

                    // sequoia's image pull reads Docker Hub creds only from
                    // $DOCKER_CONFIG/config.json (falling back to $HOME/.docker/config.json) and
                    // never calls a credential helper. The Jenkins agent's $HOME is not /root, so
                    // DOCKER_CONFIG is pinned below. When DOCKER_CREDS_ID is set we refresh the
                    // login into a dedicated dir that starts empty, so no credsStore/credHelpers
                    // entry can divert the creds into a helper sequoia cannot read.
                    def dockerCfgDir = '/root/.docker'
                    if (params.DOCKER_CREDS_ID?.trim()) {
                        echo ">>> Refreshing Docker Hub login..."
                        try {
                            withCredentials([usernamePassword(credentialsId: params.DOCKER_CREDS_ID,
                                                              usernameVariable: 'DOCKER_USER',
                                                              passwordVariable: 'DOCKER_PASS')]) {
                                withEnv(['DOCKER_CONFIG=/root/.docker-sequoia']) {
                                    sh '''
                                        set +x
                                        mkdir -p "$DOCKER_CONFIG"
                                        printf '{}' > "$DOCKER_CONFIG/config.json"
                                        echo "$DOCKER_PASS" | docker --config "$DOCKER_CONFIG" login --username "$DOCKER_USER" --password-stdin
                                        if ! grep -q 'index.docker.io/v1/' "$DOCKER_CONFIG/config.json"; then
                                            echo "ERROR: docker login stored no usable auth entry in $DOCKER_CONFIG/config.json"
                                            exit 1
                                        fi
                                    '''
                                }
                            }
                            dockerCfgDir = '/root/.docker-sequoia'
                            echo ">>> Docker Hub login refreshed into ${dockerCfgDir}"
                        } catch (err) {
                            echo ">>> WARNING: docker login failed (${err.getMessage()}); falling back to ${dockerCfgDir}"
                        }
                    } else {
                        echo ">>> DOCKER_CREDS_ID not set - reusing existing login at ${dockerCfgDir}"
                    }

                    // The version the cluster runs before the upgrade (UPGRADE_SOURCE_VERSION for the test YAMLs).
                    // An existing cluster's comes from its own REST API, not from CB_VERSION.
                    def sourceVersion = params.CB_VERSION
                    if (skipPreUpgrade) {
                        sourceVersion = existingClusterVersion()
                        currentBuild.description = "Existing cluster: ${sourceVersion} | Component: ${params.COMPONENT} | VM: ${env.VM_NAME} | IP: ${env.SLAVE_IP}"
                    }

                    // An upgrade run's pre and post tests must each run exactly once (a second cycle would redo the
                    // capture or repeat the post-upgrade rebalances), so REPEAT only applies when UPGRADE_MODE=none.
                    def repeat = params.UPGRADE_MODE == 'none' ? params.REPEAT : '0'
                    // sequoia treats -repeat 0 with -duration > 0 as "repeat until the duration expires", so an
                    // upgrade run also drops the duration: each test runs exactly one cycle.
                    def duration = params.UPGRADE_MODE == 'none' ? params.DURATION : '0'
                    // Extra pass-through env for the test YAMLs (parsed and validated once, up front, so a bad
                    // TEST_ENV fails before install/test rather than at the sequoia step).
                    def testEnv = testEnvEntries()
                    if (testEnv) {
                        echo ">>> TEST_ENV for the test runs: ${testEnv.join(', ')}"
                    }
                    // Shard affinity is now a TEST_ENV key (ENABLE_SHARD_AFFINITY: true), not its own parameter;
                    // used here only for the build description label below.
                    def shardAffinity = testEnv.contains('ENABLE_SHARD_AFFINITY=true')
                    def runSequoiaWith = { String testFile, String version, boolean skipSetup, boolean skipCleanup, boolean skipTeardown ->
                        echo ">>> Starting sequoia tests (${testFile}, version ${version})..."
                        dir('/opt/godev/src/github.com/couchbaselabs/sequoia') {
                            // UPGRADE_MODE and UPGRADE_SOURCE_VERSION (the version installed before the upgrade, which the
                            // post-upgrade run cannot see in -version) are read by test YAMLs through the {{env `...`}}
                            // template. Other test knobs (e.g. ENABLE_SHARD_AFFINITY) are supplied via TEST_ENV (appended below).
                            withEnv(["DOCKER_CONFIG=${dockerCfgDir}", "UPGRADE_MODE=${params.UPGRADE_MODE}",
                                     "UPGRADE_DEPTH=${params.UPGRADE_DEPTH ?: 'full'}",
                                     "UPGRADE_SOURCE_VERSION=${sourceVersion}"] + testEnv) {
                                sh """
                                    ./sequoia \
                                        -client ${env.SLAVE_IP}:2375 \
                                        -provider file:provider.yml \
                                        -test ${testFile} \
                                        -scale ${params.SCALE} \
                                        -repeat ${repeat} \
                                        -log_level ${params.LOG_LEVEL} \
                                        -version ${version} \
                                        -skip_setup=${skipSetup} \
                                        -skip_test=${params.SKIP_TEST} \
                                        -skip_teardown=${skipTeardown} \
                                        -skip_cleanup=${skipCleanup} \
                                        -collect_on_error=${params.COLLECT_ON_ERROR} \
                                        -stop_on_error=${params.STOP_ON_ERROR} \
                                        -duration=${duration} \
                                        -show_topology=${params.SHOW_TOPOLOGY}
                                """
                            }
                        }
                    }
                    // For an upgrade the pre-upgrade test's background workload (mutations + queries) must keep
                    // running through the upgrade, so its containers are not cleaned up when that run ends; the
                    // post-upgrade test removes them as its first step. Teardown (which drops buckets and removes
                    // nodes) is always forced off for an upgrade's pre-run regardless of SKIP_TEARDOWN, since it
                    // would destroy exactly the cluster/data upgrade.sh then upgrades; the post-upgrade run honors
                    // the user's SKIP_TEARDOWN setting.
                    def runSequoia = { runSequoiaWith(params.TEST_FILE, params.CB_VERSION, params.SKIP_SETUP,
                                                      params.UPGRADE_MODE != 'none' || params.SKIP_CLEANUP,
                                                      params.UPGRADE_MODE != 'none' ? true : params.SKIP_TEARDOWN) }

                    // The log parser job tracks one cluster, keyed by its master_node param.
                    // deploy.sh writes the pool's master_node=true host first into provider.yaml, and
                    // sequoia treats the first entry as its orchestrator (lib/template.go Orchestrator),
                    // so that IP is the cluster identity both jobs agree on.
                    def startEagleEye = null
                    if (params.START_EAGLE_EYE) {
                        // Deliberately not a build parameter: the same requests carry the
                        // jenkins_qe_infra_user credentials, and curl applies them to whatever host
                        // the URL names, so a caller-supplied value could redirect them anywhere.
                        def logParserUrl = 'http://172.23.121.80/job/system_test_log_parser'

                        def masterNode = sh(
                            script: "grep -m1 -E '^[0-9]+[.][0-9]+[.][0-9]+[.][0-9]+' /opt/godev/src/github.com/couchbaselabs/sequoia/providers/file/provider.yml | tr -d '[:space:]'",
                            returnStdout: true).trim()
                        echo ">>> Cluster master node: ${masterNode}"

                        def syncLogParser = {
                            sh '''
                                set +x
                                if [ -z "$MASTER_NODE" ]; then
                                    echo "ERROR: no master node found in provider.yml"
                                    exit 1
                                fi
                                if ! command -v jq >/dev/null 2>&1; then
                                    echo "ERROR: jq is required to read the log parser build list"
                                    exit 1
                                fi

                                LP_ROOT=$(echo "$LP_URL" | sed 's#/job/.*##')

                                # Keep the password out of argv (visible in ps) by passing it through
                                # curl config files instead of command flags.
                                CFG=$(mktemp)
                                CFG_TRIG=$(mktemp)
                                JAR=$(mktemp)
                                HDRS=$(mktemp)
                                MAIL=$(mktemp)
                                trap 'rm -f "$CFG" "$CFG_TRIG" "$JAR" "$HDRS" "$MAIL"' EXIT
                                chmod 600 "$CFG" "$CFG_TRIG" "$JAR" "$HDRS" "$MAIL"
                                : > "$CFG"
                                printf 'user = "%s:%s"\\n' "$LP_USER" "$LP_PASSWORD" >> "$CFG"
                                # Bound every request. An endpoint that accepts the connection and then
                                # stalls would otherwise hold this branch until the pipeline is aborted.
                                printf 'connect-timeout = 15\\nmax-time = 60\\n' >> "$CFG"
                                # No build token: the jenkins_qe_infra_user login in $CFG authorizes
                                # the POST, so $CFG_TRIG only adds the trigger's own parameters.
                                cat "$CFG" > "$CFG_TRIG"
                                # Recipients come from a build parameter, so the value never reaches
                                # curl-config syntax: it goes into its own file and the config points at
                                # the file, leaving nothing to quote, escape, or inject through.
                                if [ -n "$EMAIL_RECIPIENTS" ]; then
                                    printf '%s' "$EMAIL_RECIPIENTS" > "$MAIL"
                                    printf 'data-urlencode = "email_recipients@%s"\\n' "$MAIL" >> "$CFG_TRIG"
                                    echo ">>> Eagle eye recipients: $EMAIL_RECIPIENTS"
                                else
                                    echo ">>> Eagle eye recipients: job default"
                                fi

                                # This Jenkins has CSRF protection on, and password/basic-auth POSTs are
                                # not exempt the way API-token POSTs are. A crumb alone still 403s: it is
                                # only accepted alongside the session it was issued to, so every call
                                # below shares one cookie jar.
                                CRUMB_JSON=$(curl -sS -K "$CFG" -c "$JAR" -b "$JAR" "$LP_ROOT/crumbIssuer/api/json" || true)
                                CRUMB_FIELD=$(echo "$CRUMB_JSON" | jq -r '.crumbRequestField // empty')
                                CRUMB=$(echo "$CRUMB_JSON" | jq -r '.crumb // empty')
                                if [ -n "$CRUMB" ]; then
                                    CRUMB_HDR="$CRUMB_FIELD: $CRUMB"
                                    echo ">>> CSRF crumb acquired"
                                else
                                    # Harmless placeholder keeps one code path; POSTs may then be refused.
                                    CRUMB_HDR="X-No-Crumb: 1"
                                    echo ">>> WARNING: could not read a CSRF crumb from $LP_ROOT"
                                fi

                                RC=0

                                echo ">>> Looking for running builds with master_node=$MASTER_NODE"
                                RUNNING=$(curl -sS -K "$CFG" -b "$JAR" -c "$JAR" -G "$LP_URL/api/json" --data-urlencode 'tree=builds[number,building,actions[parameters[name,value]]]{0,300}' | jq -r --arg m "$MASTER_NODE" '.builds[] | select(.building) | select(any(.actions[]?.parameters[]?; .name == "master_node" and .value == $m)) | .number')

                                if [ -z "$RUNNING" ]; then
                                    echo ">>> No running build for this master node"
                                else
                                    for b in $RUNNING; do
                                        CODE=$(curl -sS -o /dev/null -w '%{http_code}' -K "$CFG" -b "$JAR" -c "$JAR" -H "$CRUMB_HDR" -X POST "$LP_URL/$b/stop")
                                        echo ">>> stop build #$b -> HTTP $CODE ($LP_URL/$b/)"
                                        case "$CODE" in
                                            2*|3*) ;;
                                            # Warn rather than exit, so a failed stop still lets the
                                            # trigger below run; RC surfaces it as UNSTABLE afterwards.
                                            *) echo ">>> WARNING: could not stop build #$b"; RC=1 ;;
                                        esac
                                    done
                                fi

                                echo ">>> Starting eagle eye for $MASTER_NODE"
                                CODE=$(curl -sS -o /dev/null -D "$HDRS" -w '%{http_code}' -K "$CFG_TRIG" -b "$JAR" -c "$JAR" -H "$CRUMB_HDR" -X POST "$LP_URL/buildWithParameters" --data-urlencode "master_node=$MASTER_NODE")
                                echo ">>> trigger -> HTTP $CODE"
                                case "$CODE" in
                                    2*|3*) echo ">>> Eagle eye started" ;;
                                    *) echo ">>> ERROR: trigger failed"; RC=1; exit $RC ;;
                                esac

                                # buildWithParameters answers with the queue item, not the build. The
                                # build number only exists once the queue item is scheduled, so poll it
                                # briefly to turn the queue link into the real job link.
                                QUEUE_URL=$(awk 'tolower($1) == "location:" { gsub(/\\r/, "", $2); print $2 }' "$HDRS" | tail -1)
                                if [ -z "$QUEUE_URL" ]; then
                                    echo ">>> Eagle eye job: $LP_URL (no queue location returned)"
                                    exit $RC
                                fi

                                BUILD_URL=""
                                i=0
                                while [ $i -lt 20 ]; do
                                    BUILD_URL=$(curl -sS -K "$CFG" -b "$JAR" -c "$JAR" "${QUEUE_URL}api/json" | jq -r '.executable.url // empty')
                                    if [ -n "$BUILD_URL" ]; then
                                        break
                                    fi
                                    i=$((i + 1))
                                    sleep 3
                                done

                                if [ -n "$BUILD_URL" ]; then
                                    echo ">>> Eagle eye job link: $BUILD_URL"
                                    echo ">>> Eagle eye console:  ${BUILD_URL}console"
                                else
                                    echo ">>> Eagle eye still queued, link: $QUEUE_URL"
                                fi

                                exit $RC
                            '''
                        }

                        startEagleEye = { int delayMins ->
                            // ./sequoia holds this stage for the whole DURATION, so eagle eye cannot
                            // simply follow it. Both run as parallel branches on this node, and this
                            // one waits so parsing starts once the cluster is genuinely under load.
                            // 0 starts eagle eye immediately (an existing cluster about to be
                            // upgraded, or a run too short for the delay).
                            if (delayMins > 0) {
                                echo ">>> Eagle eye starts ${delayMins} minute(s) after the test"
                                sleep(time: delayMins, unit: 'MINUTES')
                            }
                            try {
                                // Every call authenticates as jenkins_qe_infra_user; no build token
                                // is used, so the job needs Build permission for that user rather than
                                // "Trigger builds remotely".
                                withEnv(["LP_URL=${logParserUrl}",
                                         "EMAIL_RECIPIENTS=${params.EMAIL_RECIPIENTS}",
                                         "MASTER_NODE=${masterNode}"]) {
                                    withCredentials([usernamePassword(credentialsId: 'jenkins_qe_infra_user',
                                                                      usernameVariable: 'LP_USER',
                                                                      passwordVariable: 'LP_PASSWORD')]) {
                                        syncLogParser()
                                    }
                                }
                            } catch (err) {
                                // A longevity run must not die because log parsing could not be started.
                                echo ">>> WARNING: eagle eye sync failed (${err.getMessage()})"
                                currentBuild.result = 'UNSTABLE'
                            }
                        }
                    }

                    if (skipPreUpgrade) {
                        // No pre-upgrade test to run alongside: eagle eye starts now, before the upgrade
                        echo ">>> Skipping the pre-upgrade test (${params.TEST_FILE}): SKIP_PRE_UPGRADE_SETUP_PHASE"
                        if (startEagleEye != null) {
                            startEagleEye(0)
                        }
                    } else if (startEagleEye != null) {
                        def branches = [:]
                        branches['sequoia'] = runSequoia
                        branches['eagle-eye'] = { startEagleEye(5) }
                        // failFast aborts the eagle eye branch if the test dies during the delay,
                        // so nothing is pointed at a cluster that is no longer running a test. It
                        // cannot fire the other way: startEagleEye swallows its own failures.
                        branches['failFast'] = true
                        parallel(branches)
                    } else {
                        runSequoia()
                    }

                    // TEST_FILE above was the pre-upgrade run (it captures the query baseline under /data on
                    // this slave); upgrade the cluster, then run the post-upgrade test against it.
                    if (params.UPGRADE_MODE != 'none') {
                        // Required target version/build already validated up front, before install.
                        currentBuild.description += " | Upgrade (${params.UPGRADE_MODE}): ${params.UPGRADE_CB_VERSION} - ${params.UPGRADE_CB_BUILD}"
                        if (shardAffinity && params.UPGRADE_MODE == 'online') {
                            currentBuild.description += " | shard affinity"
                        }
                        echo ">>> Starting ${params.UPGRADE_MODE} upgrade to ${params.UPGRADE_CB_VERSION}-${params.UPGRADE_CB_BUILD}..."
                        withCredentials(provisionCreds) {
                            dir('/root/sequoia-provision') {
                                withEnv(["UPGRADE_MODE=${params.UPGRADE_MODE}",
                                         "UPGRADE_CB_VERSION=${params.UPGRADE_CB_VERSION}",
                                         "UPGRADE_CB_BUILD=${params.UPGRADE_CB_BUILD}",
                                         "UPGRADE_CB_INSTALL_URL=${params.UPGRADE_CB_INSTALL_URL}",
                                         "UPGRADE_SPARE_HOSTS=${params.UPGRADE_SPARE_HOSTS}",
                                         "UPGRADE_SWAP_SEED=${params.UPGRADE_SWAP_SEED ?: ''}"]) {
                                    sh '''
                                        export ANSIBLE_SSH_PASSWORD="$SSH_PASSWORD"
                                        ./upgrade.sh \
                                            --mode "$UPGRADE_MODE" \
                                            --provider-file provider.yaml \
                                            --cb-version "$UPGRADE_CB_VERSION" \
                                            --cb-build "$UPGRADE_CB_BUILD" \
                                            --cb-install-url "$UPGRADE_CB_INSTALL_URL" \
                                            --spare-hosts "$UPGRADE_SPARE_HOSTS" \
                                            ${UPGRADE_SWAP_SEED:+--swap-seed "$UPGRADE_SWAP_SEED"}
                                    '''
                                }
                            }
                        }
                        echo ">>> Upgrade completed; refreshing provider file with post-upgrade membership"
                        sh "cp /root/sequoia-provision/provider.yaml /opt/godev/src/github.com/couchbaselabs/sequoia/providers/file/provider.yml"
                        if (params.SKIP_POST_UPGRADE_PHASE) {
                            echo ">>> Skipping the post-upgrade test (${params.POST_UPGRADE_TEST_FILE}): SKIP_POST_UPGRADE_PHASE"
                            if (!skipPreUpgrade) {
                                echo ">>> NOTE: the pre-upgrade test's background workload containers are still running " +
                                     "(the post-upgrade test normally removes them)"
                            }
                        } else {
                            runSequoiaWith(params.POST_UPGRADE_TEST_FILE, params.UPGRADE_CB_VERSION, true, params.SKIP_CLEANUP, params.SKIP_TEARDOWN)
                        }
                    }
                }
            }
        }
    }
}

// Version (x.y.z) the existing cluster runs, for SKIP_PRE_UPGRADE_SETUP_PHASE: read from /pools/default on the first
// provider.yaml host (the cluster master, as for upgrade.sh), with upgrade.sh's REST defaults. A mixed cluster (an
// earlier upgrade stopped halfway) reports its lowest version; a cluster already on the target is refused.
def existingClusterVersion() {
    def out = ''
    try {
        out = sh(returnStdout: true, script: '''#!/bin/bash
            set -eo pipefail
            MASTER=$(grep -m1 -E '^[0-9]+[.][0-9]+[.][0-9]+[.][0-9]+' /root/sequoia-provision/provider.yaml | tr -d '[:space:]')
            echo ">>> Reading the existing cluster's version from $MASTER" >&2
            curl -sS -f --connect-timeout 15 --max-time 60 -u "Administrator:${CB_REST_PASSWORD:-password}" \
                "http://$MASTER:8091/pools/default" \
                | jq -r '.nodes[] | select(.clusterMembership == "active") | .version' \
                | sed -E 's/-(enterprise|community|columnar)$//' | sort -uV
        ''').trim()
    } catch (Exception e) {
        error "SKIP_PRE_UPGRADE_SETUP_PHASE: cannot read the cluster version from the first host in provider.yaml " +
              "(${e.message}). Is the cluster up, and is provider.yaml from this cluster?"
    }
    def versions = out ? out.split('\n') : []
    if (versions.length == 0) {
        error 'SKIP_PRE_UPGRADE_SETUP_PHASE: the cluster reports no active nodes'
    }
    echo ">>> Existing cluster versions: ${versions.join(', ')}"
    if (versions.length > 1) {
        echo ">>> WARNING: mixed-version cluster; using the lowest (${versions[0]}) as the source version"
    }
    def version = versions[0].split('-')[0]
    def target = params.UPGRADE_CB_VERSION.trim()
    if (versions.length == 1 && version == target &&
        (!params.UPGRADE_CB_BUILD?.trim() || versions[0] == "${target}-${params.UPGRADE_CB_BUILD.trim()}")) {
        error "SKIP_PRE_UPGRADE_SETUP_PHASE: the cluster is already on ${versions[0]}, the upgrade target"
    }
    return version
}

// The JSON object as a plain map. JsonSlurper is the parser the sandbox allows without approval (JsonSlurperClassic is
// not), but its maps are not serializable, so they must not leave this @NonCPS method; a nested one becomes [:].
@NonCPS
def readJsonMap(String text) {
    def json = new groovy.json.JsonSlurper().parseText(text)
    def plain = [:]
    for (name in new ArrayList(json.keySet())) {
        def item = json[name]
        plain[name] = (item instanceof Map || item instanceof List) ? [:] : item
    }
    return plain
}

// Read TEST_ENV into a [KEY: value] map of strings ([:] when it is empty): one "KEY: value" per line (YAML style, with
// optional quotes and # comments) or a flat JSON object. Parsed here rather than with readYaml, which needs the
// Pipeline Utility Steps plugin. The values become environment variables, so nested maps and lists are rejected.
// Keep the copies in Jenkinsfile and Jenkinsfile_upgrade_series the same.
def parseTestEnv() {
    def raw = (params.TEST_ENV ?: '').trim()
    def result = [:]
    if (!raw) {
        return result
    }
    if (raw.startsWith('{')) {
        def json = null
        try {
            json = readJsonMap(raw)
        } catch (Exception e) {
            error "TEST_ENV is not valid JSON: ${e.message}"
        }
        def names = new ArrayList(json.keySet())
        for (int i = 0; i < names.size(); i++) {
            def item = json[names[i]]
            if (item instanceof Map) {
                error "TEST_ENV '${names[i]}' must be a single value, not a map or list"
            }
            result[names[i].trim()] = (item == null) ? '' : item.toString()
        }
        return result
    }
    def lines = raw.replace('\r', '').split('\n') as List
    for (int i = 0; i < lines.size(); i++) {
        def line = lines[i].trim()
        if (!line || line.startsWith('#') || line == '---') {
            continue
        }
        def colon = line.indexOf(':')
        // The first line lost its indentation to raw.trim(), so any indented line is a nested value
        if (colon < 1 || line.startsWith('- ') || lines[i].startsWith(' ') || lines[i].startsWith('\t') ||
            (colon + 1 < line.length() && line.substring(colon + 1, colon + 2).trim())) {
            error "TEST_ENV line '${line}' is not 'KEY: value' (one per line, not indented, with a space after the colon)"
        }
        def key = line.substring(0, colon).trim()
        def value = line.substring(colon + 1).trim()
        def quote = value ? value.substring(0, 1) : ''
        if (quote == '"' || quote == "'") {
            def end = value.indexOf(quote, 1)
            def rest = (end < 0) ? 'unclosed' : value.substring(end + 1).trim()
            if (rest && !rest.startsWith('#')) {
                error "TEST_ENV line '${line}' has an unclosed quote or text after the closing quote"
            }
            value = value.substring(1, end)
        } else {
            def comment = value.startsWith('#') ? 0 : value.indexOf(' #')
            if (comment >= 0) {
                value = value.substring(0, comment).trim()
            }
            if (value.startsWith('[') || value.startsWith('{') || value.startsWith('|') || value.startsWith('>')) {
                error "TEST_ENV '${key}' must be a single value, not a map, list or block (quote it if it is plain text)"
            }
            // As YAML reads them: True/TRUE are true, null is empty
            if (['true', 'false'].contains(value.toLowerCase())) {
                value = value.toLowerCase()
            } else if (['null', '~'].contains(value)) {
                value = ''
            }
        }
        result[key] = value
    }
    return result
}

// TEST_ENV (extra KEY: value environment for the test YAMLs, see parseTestEnv) as a list of
// "KEY=value" strings for withEnv. Keys must be valid environment variable names, and keys the pipeline
// manages itself are rejected so a free-form override can't silently change pipeline behavior. Returns []
// when TEST_ENV is empty.
def testEnvEntries() {
    def parsed = parseTestEnv()
    def reserved = ['DOCKER_CONFIG', 'UPGRADE_MODE', 'UPGRADE_DEPTH',
                    'UPGRADE_SOURCE_VERSION', 'UPGRADE_CB_VERSION', 'UPGRADE_CB_BUILD', 'UPGRADE_CB_INSTALL_URL',
                    'UPGRADE_SPARE_HOSTS', 'UPGRADE_SWAP_SEED']
    def entries = []
    def names = new ArrayList(parsed.keySet())
    for (int i = 0; i < names.size(); i++) {
        def key = names[i]
        if (!key) {
            error "TEST_ENV has an entry with an empty key"
        }
        if (!(key ==~ /[A-Za-z_][A-Za-z0-9_]*/)) {
            error "TEST_ENV key '${key}' is not a valid environment variable name"
        }
        if (reserved.contains(key)) {
            error "TEST_ENV may not set '${key}': it is pipeline-managed, use its own parameter"
        }
        entries << "${key}=${parsed[key]}".toString()
    }
    return entries
}
