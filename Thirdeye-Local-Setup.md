### Setup
* ThirdEye is a java based application. Make sure you have [java](https://www.oracle.com/in/java/technologies/javase/javase-jdk8-downloads.html) and [maven](https://maven.apache.org/install.html) installed in your system (java version 8 preferably)

* git clone repo: https://github.com/razorpay/incubator-pinot/

* After clone, `cd thirdeye` (all your work on thirdeye will be in this folder only)

* git checkout `rzp-master` (branch for all the RZP related changes and stability fixes)

* Add env variables in `zshrc or bashrc` file or overwrite the values of (?$MYSQL_HOSTNAME, ?$MYSQL_PORT ...) in the properties `incubator-pinot/thirdeye/thirdeye-dashboard/config/data-sources/data-sources-config.yml`
```
Eg: //?$MYSQL_HOSTNAME:?$MYSQL_PORT/?$THIRDEYE_DATABASE?allowPublicKeyRetrieval=true&

with

jdbc:mysql://localhost:3306/thirdeye?allowPublicKeyRetrieval=true&
```
* Add env variables or overwrite the values in the properties `incubator-pinot/thirdeye/thirdeye-dashboard/config/persistence.yml`

* in `incubator-pinot/thirdeye/thirdeye-frontend/pom.xml`
replace `<arguments>run build:${THIRDEYE_ENV} --prod --output-path=../thirdeye-dashboard/src/main/resources/app</arguments>` with `<arguments>run build --prod --output-path=../thirdeye-dashboard/src/main/resources/app</arguments>`

### To disable Google login or to use default login
* make `authEnabled: false` in `incubator-pinot/thirdeye/thirdeye-dashboard/config/dashboard.yml`

* in `incubator-pinot/thirdeye/thirdeye-frontend/app/pods/components/login-form/template.hbs` replace existing code with 
```
<form id="login-form">
  {{input
  value=username
  class="nacho-login-form__input"
  placeholder="Username"
  id="login-username"}}

  {{input
  value=password
  class="nacho-login-form__input"
  placeholder="Password"
  id="login-password"
  type="password"}}

  <p class="nacho-login__login-error">{{if errorMessage errorMessage}}</p>

  <button type="submit" form="login-form" value="submit" {{action "onLogin"}} class="nacho-login-button">
    Login
  </button>
</form>
```

### To use slack alerts

* set `SLACK_TOKEN` env variable. This should be slack api token. Not webhook url. 
* Alternatively, If you want to use webhook url (which is actually easy to get for yourself following this [link](https://api.slack.com/messaging/webhooks) and make few changes to the code in `commons/ThirdEyeSlackClient.java` please refer to this [code](https://github.com/razorpay/incubator-pinot/blob/9923d049dd1737f2e1d9be5cc02a22f570016952/thirdeye/thirdeye-pinot/src/main/java/org/apache/pinot/thirdeye/notification/commons/ThirdEyeSlackClient.java)
* If this too much, get a test `SLACK_TOKEN` from our IT team
* Alert detection runs on a destination DB. It can be postgres or mysql. Use the steps mentioned [here](https://docs.google.com/document/d/1VaY4L-5uOnjkh2gkkZ6gp6R_Pun9qXjI9pBrfBX1ua8/edit) to create destination db and tables in it
* Use random data [injector](https://github.com/razorpay/incubator-pinot/wiki/Razorpay-Thirdeye-Local-setup#random-data-injector) for creating anomaly data in the destination db and then run both FrontEnd and BackEnd apps of ThirdEye

### Build options
* run `mvn clean install -Dmaven.test.skip=true` for building both thirdeye-frontend and thirdeye-backend
* run `mvn clean install -Dmaven.test.skip=true -DskipTests -Dmaven.javadoc.skip=true -rf :thirdeye` for building only thirdeye-backend. useful for changes made in thirdeye backend code (except `incubator-pinot/thirdeye/thirdeye-frontend`)
* To speed up the exec, following command will run Multi threaded Maven build
`mvn -T 4C clean install -Dmaven.test.skip=true -DskipTests -Dmaven.javadoc.skip=true -rf :thirdeye` for building only thirdeye-backend. useful for changes made in thirdeye backend code (except `incubator-pinot/thirdeye/thirdeye-frontend`)

### Execution
* In terminal and under thirdeye folder, run command `./run-backend.sh` and open another terminal tab/window exec command `./run-frontend.sh` 
* then open http://localhost:1426 in your browser and click on login (default username and password are empty values)

### Random Data Injector
* Note: Make sure postgres is installed locally and "thirdeye" user is created and also "success_rate" table is created in it. (in case of any changes to these, can be configured in RandomDataInjector file)
* To create Anomaly data, execute the java file `thirdeye/thirdeye-pinot/src/main/java/org/apache/pinot/thirdeye/misc/RandomDataInjector.java` by providing local destination-db(postgres for eg) credentials in the file. Refer this [PR](https://github.com/razorpay/incubator-pinot/pull/37). Update username & password of postgres
* To execute RandomDataInjector.java file, 
  * Make sure you are executing from "/incubator-pinot/thirdeye"
  * Download the postgres and sql connectors from [here](https://razorpay.slack.com/archives/CU5GKS8MQ/p1615976361019200)
  * Execute `javac thirdeye-pinot/src/main/java/org/apache/pinot/thirdeye/misc/RandomDataInjector.java` (generates class file in org/apache/pinot/thirdeye/misc folder)
  * Execute `cd thirdeye-pinot/src/main/java`
  * Execute `java -cp .:/Users/UserName/Downloads/mysql-connector-java-5.1.32.jar:/Users/UserName/postgresql-42.2.19.jre6.jar org.apache.pinot.thirdeye.misc.RandomDataInjector` (jar files path is referred from "/Users/UserName/Downloads". if not, change to corresponding folder path)
  * Successful execution results random data insertion to destination-db (success_rate table)
  * Sample random data ingestion looks like [this](https://razorpay.slack.com/archives/CU5GKS8MQ/p1615977755021700?thread_ts=1615976361.019200&cid=CU5GKS8MQ) 

