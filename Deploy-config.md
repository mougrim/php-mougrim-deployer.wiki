All command and actions can configure with config.

Deployer support next config formats:
* `yaml` (require pecl extension [yaml](https://pecl.php.net/package/yaml));
* `php`;
* `json` (may need to install pecl extension [json](https://pecl.php.net/package/json)).

Config format takes from config file extension.

Config may contain params for all commands and actions. If action is multiple, deployer first takes parameters for subactions, then take params for action and replace subactions params. Then deployer takes command params, and replace action params.

For use config add param `--config` to deploy command:

```sh
mougrim-deployer.php deploy --config=deploy/config.yaml --tag=v1.3.2
```

In this example deployer take params for action `index` subaction (`init`, `deploy` and `switch`) in deploy/config.php, and take params.

# Examples

Config examples:
<ul>
<li>
<code>yaml:</code>
<pre lang="yaml"><code>
deploy: # command name
  init: # action name
    # action params
    application-path: "/project"
    user: "myapplicationuser"
    group: "myapplicationgroup"
  deploy: # action name
    # action params
    application-path: "/project"
    user: "myapplicationuser"
    group: "myapplicationgroup"
    before-deploy-script: "composer.phar install"
    after-deploy-script: "{{ version-path }}/deploy/after-deploy.php"
    template-files:
      - "{{ version-path }}/deploy/after-deploy.php"
      - "{{ version-path }}/deploy/after-switch.php"
      - "{{ version-path }}/public/index.php"
    template-parameters:
      debug: 0
      env: "prod"
  switch: # action name
    # action params
    application-path: "/project"
    user: "myapplicationuser"
    group: "myapplicationgroup"
    after-switch-script: "{{ version-path }}/deploy/after-switch.php"
  dev: # action name
    # action params
    before-deploy-script: null
    template-parameters:
      debug: 1
      env: "dev"
</code>
</pre>
</li>
<li>
<code>php:</code>
<pre lang="php"><code>&lt;?php
$applicationPath = '/project';
$user = 'myapplicationuser';
$group = 'myapplicationgroup';
return [
    'deploy' => [ // command name
        'init' => [ // action name
            // action params
            'application-path' => $applicationPath,
            'user' => $user,
            'group' => $group,
        ],
        'deploy' => [ // action name
            // action params
            'application-path' => $applicationPath,
            'user' => $user,
            'group' => $group,
            'before-deploy-script' => 'composer.phar install',
            'after-deploy-script' => '{{ version-path }}/deploy/after-deploy.php',
            'template-files' => [
                '{{ version-path }}/deploy/after-deploy.php',
                '{{ version-path }}/deploy/after-switch.php',
                '{{ version-path }}/public/index.php',
            ],
            'template-parameters' => [
                'debug' => 0,
                'env' => 'prod',
            ],
        ],
        'switch' => [ // action name
            // action params
            'application-path' => $applicationPath,
            'user' => $user,
            'group' => $group,
            'after-switch-script' => '{{ version-path }}/deploy/after-switch.php',
        ],
        'dev' => [ // action name
            // action params
            'before-deploy-script' => null,
            'template-parameters' => [
                'debug' => 1,
                'env' => 'dev',
            ],
        ],
    ],
];
</code>
</pre>
</li>
<li>
<code>json:</code>
<pre lang="json"><code>
{
    "deploy": {
        "init": {
            "application-path": "/project",
            "user": "myapplicationuser",
            "group": "myapplicationgroup"
        },
        "deploy": {
            "application-path": "/project",
            "user": "myapplicationuser",
            "group": "myapplicationgroup",
            "before-deploy-script": "composer.phar install",
            "after-deploy-script": "{{ version-path }}/deploy/after-deploy.php",
            "template-files": [
                "{{ version-path }}/deploy/after-deploy.php",
                "{{ version-path }}/deploy/after-switch.php",
                "{{ version-path }}/public/index.php"
            ],
            "template-parameters": {
                "debug": 0,
                "env": "prod"
            }
        },
        "switch": {
            "application-path": "/project",
            "user": "myapplicationuser",
            "group": "myapplicationgroup",
            "after-switch-script": "{{ version-path }}/deploy/after-switch.php"
        },
        "dev": {
            "before-deploy-script": null,
            "template-parameters": {
                "debug": 1,
                "env": "dev"
            }
        }
    }
}
</code>
</pre>
</li>
</ul>
