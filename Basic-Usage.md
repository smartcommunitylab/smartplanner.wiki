# Setup 
In this guide, we explain the step by step procedure to setup 'SmartPlanner' engine.

# 1 Setup OpenTripPlanner (OTP)
   OpenTripPlanner (OTP) is an open source multi-modal trip planner which runs on Linux, Mac, Windows, or potentially any platform with a Java virtual machine.
   
## 1.1 Building from Source
		In order to build OTP locally from its source code, it is required to have the following software/tools/framework.
		- Git, a version control system
		- Java Development Kit (>=7)
		- Maven, a build and dependency management system
		
		You will also need a reliable internet connection so Maven can fetch all of OTP's dependencies (the libraries it uses).
		
		mkdir smartplanner
		cd smartplanner
		git clone -b sco-0.15.0 https://github.com/smartcommunitylab/OpenTripPlanner.git
		
		
		Then switch to the newly cloned OpenTripPlanner repository directory and start a build procedure. Please confirm that you are on the 'sco-0.15.0' branch:
		
		cd OpenTripPlanner 
		git status
		On branch sco-0.15.0
		Your branch is up-to-date with 'origin/sco-0.15.0'.
		nothing to commit, working directory clean
		mvn clean package
				
		Maven should then be able to download all the libraries and other dependencies necessary to compile OTP. If all goes well you should see a success message like the following:
		
		[INFO] ------------------------------------------------------------------------
		[INFO] BUILD SUCCESS
		[INFO] ------------------------------------------------------------------------
		[INFO] Total time: 42.164s
		[INFO] Finished at: Tue Jun 18 19:35:48 CET 2017
		[INFO] Final Memory: 88M/695M
		[INFO] ------------------------------------------------------------------------
		
		This build process should produce a JAR file called otp-1.1.0-SNAPSHOT in the target/ directory which contains all the compiled OTP classes and their dependencies (the external libraries they use). 
		
##  1.2 Pre-built JARs
		
		One can skip step 1.1 and download the built otp.jar file from here.
		
		https://github.com/smartcommunitylab/OpenTripPlanner/releases/download/otp-0.15.0/otp.zip
		
##  Structure
	Create a <router>, lib directory for e.g. trentino, bilbao inside to the smartplanner directory as shown below.
	
	smartplanner
		|- trentino
		`- lib
	
	In case of source build, copy from 'target' directory 'otp-1.1.0-SNAPSHOT' file inside to the 'lib' folder and rename it as otp.jar.
	In case you have downloaded the pre-build jars, simply unzip the distribution file(otp.zip) and copy the extracted 'otp.jar' file inside to the 'lib' folder.
		
## 1.3 Build Routing Graph
		
### 1.3.1 Data sources
		
		First you'll need GTFS data to build a transit network. Transport agencies throughout the world provide GTFS schedules to the public. GTFS data exchange is an archive of feeds, Google maintains a list of some public feeds and this site also provides an extensive catalog. You'll usually want to fetch the data directly from transit operators or agencies to be sure you have the most up-to-date version. If you know of a feed you want to work with, download it and put it inside to the <router> directory created in previous step. The file's name must end in .zip for OTP to detect it.

		Please validate the GTFS file to make sure it meets all the requirements of GTFS specification using the feed validator tool.
		
		https://github.com/google/transitfeed/wiki/FeedValidator
		
		You'll also need OpenStreetMap data to build a road network for walking, cycling, and driving. OpenStreetMap is a global database that rivals or surpasses the quality of commercial maps in many locations. Several services extract smaller geographic regions from this database. A collection of continually updated Metro Extracts for urban areas around the world was originally compiled by Michal Migurski and now maintained by Mapzen. Geofabrik provides extracts for larger areas like countries or states, from which you can prepare your own smaller bounding-box extracts using Osmosis or osmconvert. OSM data can be delivered as XML or in the more compact binary PBF format. OpenTripPlanner can consume both, but we always work with PBF since it's smaller and faster.

		Download OSM PBF data for the same geographic region as your GTFS feed and put it inside the <router> folder along with GTFS.
		
		
		1.3.2 Configuration
		
		Each router within that instance is configured using two other JSON files placed alongside the input files (OSM, GTFS, elevation data etc.) in the router's directory. These router-level config files are named build-config.json and router-config.json. Each configuration option within each of these files is optional, as are all three of the files themselves. If any option or an entire file is missing, reasonable defaults will be applied.
		
#### 1.3.2.1 Graph build configuration
		
		Create build.config file inside to the <router> folder. The OTP during the graph building phase reads this configuration file to ovveride default router build configuration.
		
		{
			transit:true,
			parentStopLinking:true,
			stationTransfers:true,
			subwayAccessTime:2.0,
			streets:true,
			embedRouterConfig:true,
			areaVisibility:true,
			matchBusRoutesToStreets:false,
			fetchElevationUS:false
		}
		
		Note:
		
		subwayAccessTime: the boarding locations for some modes of transport such as subways can be slow to reach from the street. When planning a trip, we need to allow additional time to reach these locations to properly inform the passenger. For example, this helps avoid suggesting short bus rides between two subway rides as a way to improve travel time. You can specify how long it takes to reach a subway platform. One such property is configured using 'subwayAccessTime' as shown in above snippet.
		
		stationTransfers : allows tranferring within stations. During the graph build, OTP create preferential connections between each pair of stops in the same station to favor in-station transfers:
				
#### 1.3.2.2 
		
		This section covers all options that can be set for each router using the router-config.json file. These options can be applied by the OTP server without rebuilding the graph. Create router.config file inside to the <router> folder. The OTP during the launch phase read this configuration file to override default routing configuration.
		
		{
		routingDefaults: {
			transitIndex: true
		}
		}
		
		Note: 

		transitIndex: enables 'Transit Index' RESTful API that provides information derived from the input GTFS feed(s). Examples include routes serving a particular stop, upcoming vehicles at a particular stop, upcoming stops on a given trip, etc. This API is complemented with additional operations at the level of smartplanner engine as explained in section below.
		
		1.3.2. Build Graph.
		
		Start the grap build process:
		
		java -Xmx2G -Duser.timezone=Europe/Rome -jar lib/otp.jar --basePath . --build <router>
		
		Note: replace <router> with the one in your routing context for e.g. trentino, bilbao etc. GTFS and OSM data sets are often very large, and OTP is relatively memory-hungry. You will need at least 1GB of memory, and several gigabytes for larger inputs. One can tune the -Xmx parameter as per the context. In case of large data extracts it can be set to 4G.
		
		It will take sometime to build the routing graph.
		
## 1.4 Start up OTP
	
		Start the OTP instance:
		
		java -Duser.timezone=Europe/Rome -jar otp.jar --basePath . --graphs . --port 7575 --securePort 8585 --server --router <router>
		
		Note: replace <router> with with the one in your routing context.
		
		you'll see a Grizzly server running message. At this point you can open http://localhost:7575/ in a web browser. You should be presented with a web client that will interact with your local OpenTripPlanner instance. Select OSM layer as can be seen in image below.
			

# 2 Setup SmartPlanner
## 2.1 Building from Source.
## 2.2 Pre-built JARs.
## 2.3 Configuration.
## 2.4 Launch

# 3 Swagger API
