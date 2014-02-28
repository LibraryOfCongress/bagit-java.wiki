1.  Remove -SNAPSHOT from the version in pom.xml.
2.  `mvn clean install`
3.  Replace zip files:
```
git rm *.zip
cp target/*.zip .
git add *.zip
```
4.  Commit and push:
```
git commit -am "version 4.9.0"
git push
```
5.  Tag and push to origin:
```
git tag -a bagit-4.9.0 -m "version 4.9.0"
git push origin bagit-4.9.0
```
6.  Deploy to sonatype staging:
```
mvn gpg:sign-and-deploy-file -Durl=https://oss.sonatype.org/service/local/staging/deploy/maven2/ -DrepositoryId=sonatype-nexus-staging -DpomFile=pom.xml -Dfile=target/bagit-4.9.0.jar
mvn gpg:sign-and-deploy-file -Durl=https://oss.sonatype.org/service/local/staging/deploy/maven2/ -DrepositoryId=sonatype-nexus-staging -DpomFile=pom.xml -Dfile=target/bagit-4.9.0-javadoc.jar -Dclassifier=javadoc
mvn gpg:sign-and-deploy-file -Durl=https://oss.sonatype.org/service/local/staging/deploy/maven2/ -DrepositoryId=sonatype-nexus-staging -DpomFile=pom.xml -Dfile=target/bagit-4.9.0-sources.jar -Dclassifier=sources
mvn gpg:sign-and-deploy-file -Durl=https://oss.sonatype.org/service/local/staging/deploy/maven2/ -DrepositoryId=sonatype-nexus-staging -DpomFile=pom.xml -Dfile=target/bagit-4.9.0-tests.jar -Dclassifier=tests
mvn gpg:sign-and-deploy-file -Durl=https://oss.sonatype.org/service/local/staging/deploy/maven2/ -DrepositoryId=sonatype-nexus-staging -DpomFile=pom.xml -Dfile=target/bagit-4.9.0-test-sources.jar -Dclassifier=test-sources
mvn gpg:sign-and-deploy-file -Durl=https://oss.sonatype.org/service/local/staging/deploy/maven2/ -DrepositoryId=sonatype-nexus-staging -DpomFile=pom.xml -Dfile=target/bagit-4.9.0-bin.zip -Dclassifier=bin -Dpackaging=zip
```
7.  Log into https://oss.sonatype.org/
8.  Click Staging Repositories.
9.  Select the govloc-* staging repository and click Close.
10.  Refresh and click Release.
11.  Generate an md5 sum for the zips:  `md5sum *.zip`
12.  Goto https://github.com/LibraryOfCongress/bagit-java/releases and click Draft a new release.
13.  For drafting the release, select the appropriate tag, enter "bil 4.9.0 release" as the title, paste the version's release changes in the description and the previously generated md5 sums.
14.  Attach both of the zips as binaries.
15.  Click Publish Release.
16.  Bump version and add -SNAPSHOT in pom.xml.
17.  `git commit -am "bump to next development version"`
18.  `git push origin master`