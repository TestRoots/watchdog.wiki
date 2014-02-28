# Build Process

There is a tutorial on how to use Eclipse Tycho, http://www.vogella.com/tutorials/EclipseTycho/article.html, for building Eclipse Plugins and RCPs by Lars Vogel.

This tutorial features on how to get an update site up and running. http://www.vogella.com/tutorials/EclipsePlugIn/article.html

# Update Site. 
After running maven, the deployable update site is put into git-repo/p2updatesite/target/.

# Testing
A search revealed the following GUI plugin testing tools for Eclipse:
* http://q7.xored.com/ -- Looks extremely professional, "Tycho within a few minutes"
* http://www.eclipse.org/jubula/  -- This seems interesting
* https://wiki.eclipse.org/SWTBot -- The omni-present SWTBot
* http://www.qfs.de/  -- Very German
* https://developers.google.com/java-dev-tools/wintester/html/?hl=de&csw=1 -- Should work with Tycho. Website seems a little out of date.
* http://www.soapui.org/IDE-Plugins/eclipse-plugin.html -- Seems like a small plugin, no big effort behind it?

# Media Semination
* Create Twitter Account TestRoots. Currently owned by a suspicious guy named "Test guy". 
* Create webpage about TestRoots
* Acquire Domain testRoots (see ITS)

# Eclipse says that messes with UI should be done in separate thread in Activator. We don't do that. Unsure if it's a problem.