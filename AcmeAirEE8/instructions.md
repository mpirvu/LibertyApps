# Instructions to install and run AcmeAirEE8 natively

Assumptions: The operating system is Linux. </br>
OpenLiberty will be installed in a directory called `$LIBERTY_ROOT`.


1. Clone `https://github.com/mpirvu/dockerized-apps` git repo into `$HOME/gitrepo` and set an env var called `DOCKERIZED_APPS` to this location. Some files will be copied from this repo into the new OpenLiberty installation.
```
export DOCKERIZED_APPS="$HOME/gitrepo"
git clone https://github.com/mpirvu/dockerized-apps $DOCKERIZED_APPS
```
2. Download OpenLiberty with all the features from https://openliberty.io/start/ </br>
E.g.:
```
wget -P /tmp https://public.dhe.ibm.com/ibmdl/export/pub/software/openliberty/runtime/release/26.0.0.6/openliberty-26.0.0.6.zip
```

3. Select a name for the directory that will hold the new installation and create that directory:
```
export LIBERTY_ROOT="$HOME/OL-26.0.0.6"
mkdir $LIBERTY_ROOT
```

4. Unzip the downloaded package in that directory:
```
unzip /tmp/openliberty-26.0.0.6.zip -d $LIBERTY_ROOT
```

5. Create the acmeair server (this assumes you have the java binary on your path):
```
$LIBERTY_ROOT/wlp/bin/server create acmeairee8
```

6. Check that the `acmeairee8` server directory was created
```
ls $LIBERTY_ROOT/wlp/usr/servers
```

7. Copy the server.xml file to the acmeairee8 server directory
```
cp $DOCKERIZED_APPS/AcmeAirEE8/LibertyContext/LibertyFiles/server.xml $LIBERTY_ROOT/wlp/usr/servers/acmeairee8
```

8. Copy the `war` file of the app into the apps directory
```
cp $DOCKERIZED_APPS/AcmeAirEE8/LibertyContext/LibertyFiles/acmeair-java-2.0.0-SNAPSHOT.war $LIBERTY_ROOT/wlp/usr/servers/acmeairee8/apps
```

9. Verify that the installation succeeded by starting the acmeairee8 server and making sure that there are no error messages.
```
export JAVA_HOME=/path/to/your/JVM
$LIBERTY_ROOT/wlp/bin/server run acmeairee8
# Press Ctrl+C to stop the server
```

10. If not already done so, go to $DOCKERIZED_APPS/AcmeAirEE8/MongoContext and build the mongodb container
```
cd $DOCKERIZED_APPS/AcmeAirEE8/MongoContext
./buildMongo.sh
```

11. If not already done so, go to $DOCKERIZED_APPS/AcmeAirEE8/JMeterContext and build the JMeter container
```
cd $DOCKERIZED_APPS/AcmeAirEE8/JMeterContext
./build_jmeter.sh
```

12. Start the mongo container, start the acmeair server and apply load with JMeter:
```
cd $DOCKERIZED_APPS/AcmeAirEE8/MongoContext && ./startMongo.sh
export JAVA_HOME=/path/to/your/JVM
export JVM_ARGS="desired JVM options"
$LIBERTY_ROOT/wlp/bin/server run acmeairee8

# In another window
cd $DOCKERIZED_APPS/AcmeAirEE8/JMeterContext && ./runJMeter.sh
$LIBERTY_ROOT/wlp/bin/server stop acmeairee8
```

13. For automated runs you can also use the included python script. In this
script you have to change at least the following variables:

| Variable | Meaning |
| --- | --- |
| AppServerLocation | Set it to `$LIBERTY_ROOT/wlp` |
| jvmOptions | Used to set options for the JVM |
| jdks | Paths to JDKs to use |
