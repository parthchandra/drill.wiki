# Release process
(Based on Venki's original https://gist.github.com/vkorukanti/5abb6b04ee643a36304d)

1. ## Setup
    1. ### GPG 
        You will need a GPG key set up. This key is needed for signing the release.
        1.    Read this : http://www.apache.org/dev/release-signing.html
        1.    Install the gpg2 package
        1.    [OPTIONAL} Install the GUI - https://gpgtools.org/
        1.    Generate and publish your public key to a public server (e.g. [pgp.mit.edu](pgp.mit.edu)). (The GUI makes it easy)
        1.    Remember your passphrase
        1.    Save your private key
        1.    Add your KEY to the KEYS file in the Drill repo.
            1.   Once you have created a GPG key, add to the KEYS file found in the root of drill source as follows: 
                 `(gpg --list-sigs <your name> && gpg --armor --export <your name>) >> KEYS` 
                 (this instruction is also embedded at the beginning of the KEYS file) 
                 The name should be the same as the one used for creating the GPG key. You can use double quotes around the name.
        1.    Have another committer sign your key (and add to the trust chain)

    1. ### Setting up LDAP credentials
        1. Go to http://id.apache.org and login using your apache login, password.  (note that these may be different from your Github login)
        1. Scroll to the bottom to the 'SSH Key' entry and add the SSH key from your  ~/.ssh/id_rsa.pub file.   If you don't have the SSH key,  you should generate it by running ssh-keygen .
        1. Note that you can add more than 1 SSH key corresponding to multiple machines
        1. Enter your Apache password and submit changes
        1. Verify that you can do an sftp to the apache server by running the following: 
         ` sftp <username>@home.apache.org ` 

    1. ### SVN 
       You also need access to Apache SVN. (You need to be a PMC member for this). 
 
    1. ### Setup Maven 
        1. Apache's Maven repository access is documented here 
            http://www.apache.org/dev/publishing-maven-artifacts.html 
            http://www.apache.org/dev/publishing-maven-artifacts.html#dev-env 
        1. Add encrypted password to settings.xml and security-settings.xml 
        1. For deploying maven artifacts, you must add entries to your ~/.m2/settings.xml file as described here: 
    http://www.apache.org/dev/publishing-maven-artifacts.html#dev-env 
        1. In order to encrypt the LDAP password, see here:  
       http://maven.apache.org/guides/mini/guide-encryption.html 
        1. The encrypted master password should be added to ~/.m2/security-settings.xml 
        1. Note that there are 2 variations:  --encrypt-master-password  and --encrypt-password  

 1. ## Manual Release process 

    1. Setup GPG Password env variable 
            read -s GPG_PASSPHRASE

    1. clean up old release directory and clone a new drill repository 

            cd ~/src/release && \
            rm -rf drill/ && \
            git clone https://github.com/apache/drill.git && \
            cd drill

    1. checkout the current release 

            git checkout <git commit>

    1. start by ensuring a complete build runs to completion successfully

            mvn install

    1. clear any release history

            MAVEN_OPTS=-Xmx2g
            mvn release:clean -Papache-release -DpushChanges=false -DskipTests

    1. do the release preparation

            MAVEN_OPTS='-Xmx4g -XX:MaxPermSize=512m' 
            mvn -X release:prepare -Papache-release -DpushChanges=false -DskipTests -Darguments="-Dgpg.passphrase=${GPG_PASSPHRASE}  -DskipTests=true -Dmaven.javadoc.skip=false" -DreleaseVersion=1.4.0 -DdevelopmentVersion=1.5.0-SNAPSHOT -Dtag=drill-1.4.0 

            make sure to change Drill version to the proper one 

    1. push the new tag to your personal github repository 

        You should see 2 new commits on top of the branch and a new `drill-1.4.0` tag

            git push your_repo drill-1.4.0 

    1. perform the release but do the commits to personal repo 

       (Since Apache doesn't allow rollbacks on master if mistakes are made)

            MAVEN_OPTS='-Xmx4g -XX:MaxPermSize=512m' 
            mvn release:perform -DconnectionUrl=scm:git:git@github.com:vkorukanti/drill.git -DskipTests -Darguments="-Dgpg.passphrase=${GPG_PASSPHRASE} -DskipTests=true -DconnectionUrl=scm:git:git@github.com:vkorukanti/drill.git"

    1. deploy the release commit

            git checkout <actual release commit>
            MAVEN_OPTS='-Xmx4g -XX:MaxPermSize=512m' 
            mvn deploy -Papache-release -DskipTests -Dgpg.passphrase=${GPG_PASSPHRASE}

    1. copy release files to a local release staging directory 

            cp ~/src/release/drill/target/apache-drill-1.4.0-src.tar.gz* ~/release/1.4.0-rc0/ && \ 
            cp ~/src/release/drill//target/apache-drill-1.4.0.zip* ~/release/1.4.0-rc0/ \ 
            cp ~/src/release/drill/distribution/target/apache-drill-1.4.0.tar.gz* ~/release/1.4.0-rc0/ \ 
	
    1. check if the artifacts are signed properly 

    1. copy release files to a directory on people.apache.org (or the new home.apache.org) for voting 

            scp ~/release/1.4.0-rc0/* venki@people.apache.org:~/public_html/apache-drill-1.4.0.rc0

 1. ## Automated release
 
    Helper Scripts to automate the Release process 
 
        https://github.com/parthchandra/stuff/blob/master/scripts/drill-release.sh 
        https://github.com/parthchandra/stuff/blob/master/scripts/checksum.sh 
 
    Input for the script can be scripted too : 

        https://github.com/parthchandra/stuff/blob/master/scripts/drill-release-input.sh

    The release script will push the maven artifacts to the maven staging repo. 

 1. ## Publish release candidate and vote 

    1. go to the Apache maven [staging repo](https://repository.apache.org/) and close the new jar release

       This step is done in the Maven gui. 

    1. ### start vote process and complete a successful vote

       If the vote passes, 'release' the repo (which pushes the artifacts to maven central) 

       If the vote fails, 'drop' the repo from the staging repo. 
 
       The close, release and drop steps are performed manually in the gui at repository.apache.org 
       
       see: [Releasing the deployment](https://central.sonatype.org/pages/releasing-the-deployment.html)


 1. ## Failed Vote 

    If the release vote fails, you need to do some cleanup [(see below)](#release-cleanup) before starting another release candidate 

 1. ## Successful Vote 

    1. add the release to dist.apache.org and delete the old version, keeping two most recent. This can only done by a PMC member. 

            svn co https://dist.apache.org/repos/dist/release/drill ~/src/release/drill-dist
            cd ~/src/release/drill-dist
            cp -r ~/release/1.4.0-rc0 1.4.0
            svn add 1.4.0
            svn commit --message "Upload Apache Drill 1.4.0 release."
            svn delete 1.2.0

    1. go to Apache Maven Repo and promote release to production 

    1. wait 24 hours, check download mirrors then send release announcement 

    1. update website to link to new binaries 

    1. create branch for this release and update drill version in master 

    1. Update release date in Apache JIRA 

    1. A PMC member needs to update the release date for new release here: https://reporter.apache.org/addrelease.html?drill

 1. ## Post release 

    1. “What’s New” for the new release 

    1. Update Apache JIRA and add release date for this release. Add new release tag if not already there 

    1. Announce on dev list 

    1. Send announcement to announce@apache.org (see this post for a template: https://lists.apache.org/thread.html/114bda98f7481eaf20a1738e1d31627ca30fbd466c387f73dda42812@%3Cuser.hive.apache.org%3E )


---
## <a name="release-cleanup"></a>release cleanup

1. go to the Apache maven staging repo and drop the jar release

1. delete the tag locally and remotely

	git tag -d drill-1.4.0
	git push your_repo :refs/tags/drill-1.4.0

---
 
 

 
 
 
 
 
 
 