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
