To create the manual upload bundle for oss.sonatype.org:

First, build the package, source and jar<br>
```$ mvn -U clean source:jar javadoc:jar compile test package```

Next, switch to the target directory, and rename the snapshot jars to the release jar<br>
```$ cd target 
$ for i in *SNAPSHOT*; do NAME=`echo $i | sed -e 's/-SNAPSHOT//g' -`; mv $i $NAME; done```

Copy the pom file to the target directory.    The pom file must adhere to the sonatype conventions.<br>
```$ cp ../pom.xml disruptor-1.0.0.xml```
 
If building in jdk8, create a hard link to the "main" jar for maven.<br>
```$ ln -f disruptor-1.0.0-jdk8.jar disruptor-1.0.0.jar```

Now, you must have a publicly hosted signing key.   For example, at pgp.mit.edu, sign all bundle files (pom, source jar, doc jar, dist jar):<br>
```$ for i in disruptor-1.0.1*; do gpg -ab $i; done```

Next, verify the contents are signed properly.<br>
```$ for i in *.asc; do gpg --verify $i; done```

Finally, create the bundle for sonatype and upload using the "Bundle upload" interface.<br>
```$ jar -cvf disruptor-1.0.0-bundle.jar disruptor-1.0.0*```