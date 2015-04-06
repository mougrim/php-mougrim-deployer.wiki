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
* --before-deploy-script - scripts, run after git checkout tag, not template
* --after-deploy-script - scripts, run after deploy to new tag, as template
* <div>--template-files - files, who needs process as templates.</div>
<div>Available variables, passed to template:
<ul class="task-list">
<li>parameters from config;</li>
<li>parameters from request;</li>
<li>'versions-path' - versions dir path;</li>
<li>'version-path' - new version dir path;</li>
<li>'current-link-path' - current link path.</li>
</ul>
</div>
<div>If we have param variable=value, and template `Text {{ variable }} other text`,
then template converted to `Text value other text`.
You can use nested parameters, for example `{{ template-parameters.nested-variable }}`
Template path is also template, for example `version-path=/project/versions/v1.0.0`
and template path `{{ version-path }}/bin/script.sh` will replaces to `/project/versions/v1.0.0/bin/script.sh`</div>
* --template-parameters - Custom template parameters, passed to templates - files in 'template-files' and commands names
