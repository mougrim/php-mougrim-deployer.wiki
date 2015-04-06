To see deploy actions you can run `mougrim-deployer.php help deploy`.
To see deploy action info you can run `mougrim-deployer.php help deploy <action>`. For example replace '\<action\>' to switch.

## Init

Action init have next options:

* --application-path - destination path;
* --user - linux user;
* --group - linux group.

This action init project directory:

* create directory "\<application-path\>";
* create versions directory "\<application-path\>/versions";

For this directories owner user \<user\> and owner group \<group\>.

## Deploy

Action deploy have next options:

* --tag - git tag
* --skip-git - skip git checkout tag, and other work with git for debug or dev deploy
* --skip-deploy-files - skip deploy files to version dir for debug or dev deploy
* --application-path - destination path
* --user - linux user
* --group - linux group
* --before-deploy-script - Scripts, run after git checkout tag, not template
* --after-deploy-script - Scripts, run after deploy to new tag, as template
* --template-files
Files, who needs process as templates.
Available variables, passed to template:

-- parameters from config;
-- parameters from request;
-- 'versions-path' - versions dir path;
-- 'version-path' - new version dir path;
-- 'current-link-path' - current link path.
If we have param variable=value, and template 'Text {{ variable }} other text',
then template converted to 'Text value other text'.
You can use nested parameters, for example {{ template-parameters.nested-variable }}
Template path is also template, for example version-path=/project/versions/v1.0.0
and template path '{{ version-path }}/bin/script.sh' will replaces to '/project/versions/v1.0.0/bin/script.sh'
* --template-parameters - Custom template parameters, passed to templates - files in 'template-files' and commands names
