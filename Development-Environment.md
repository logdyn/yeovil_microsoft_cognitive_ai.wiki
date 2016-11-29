# Install Eclipse
Download and extract Eclipse Neon to a suitable location (e.g. C:\Program Files (x86)\eclipse )
Make sure you have a Java 1.8 **JRE** installed in a suitable location (e.g. C:\Program Files\Java\jre1.8.0_102 )

# Install GitHub Desktop
Download the installer and run it
Clone the git repository (Don't have to do this now, I can't remember how I did it ¯\\_(ツ)_/¯ )

# Set up Eclipse
Run Eclipse
Choose/create a workspace location (e.g. C:\Users\%your_username_here%\Documents\Eclipse Workspace )

N.B The Welcome page should now be shown, if not Toolbar >> Help >> Welcome

Select "Checkout projects from Git"

    if (local_repository_exists)
    {
        selectExisitingLocalRepository()
        clickNext()
        
        String exampleLocalRepoPath = "C:\git\yeovil-hospital-healthcare"
        clickAdd(exampleLocalRepoPath)
    }
    else
    {
        String uri = "https://github.com/jsjlewis96/yeovil-hospital-healthcare.git"
        selectCloneUri()
        clickNext()
        
        //No authentication required, URI field = uri var ^^
        cloneUri("Master branch")
    }

    finishCloningWizard("new Java project")
#install addons

windowbuilder - <http://download.eclipse.org/windowbuilder/WB/release/4.6/>

Eclipse Checkstyle Plugin - http://eclipse-cs.sourceforge.net/

Eclipse FindBugs Plugin - http://findbugs.cs.umd.edu/eclipse/

