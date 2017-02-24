# **update the maven pom version**
find . -name 'pom.xml' -print0 | xargs -0 sed -i 's/1.0.0-RELEASE-6/1.0.0-SNAPSHOT-6/g' 