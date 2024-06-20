The settings that can be "auto-configured" through the plugin are divided up in a set
of available configuration yaml files.

Currently, the following files can be added to the `.idea/autoconfig` directory: 
* General IDE configuration (autoconfig.yaml)
* Git VCS settings (autoconfigGit.yaml)
* Java settings (autoconfigJava.yaml)
* Maven settins (autoconfigMaven.yaml)

A good starting point for each of the configuration files is the wizard found in the IDE 
menu `Tools -> Autoconfig -> Create Autoconfig File`. A dialog asks for the desired configuration:  
<img width="455" alt="wizard" src="https://github.com/GEBIT/autoconfig-intellij-plugin/assets/5389406/35ee3a23-faa9-4f44-8241-7bb1ec6c1c87">

Once a file type is selected, the new file is created automatically. All available configuration options can be added by 
pressing `Ctrl+Space` for content assist.  
<img width="883" alt="editor" src="https://github.com/GEBIT/autoconfig-intellij-plugin/assets/5389406/312ecd1c-5c8f-448f-a27b-87133a018f00">

Make sure to observe the Yaml indentation while adding and editing properties.