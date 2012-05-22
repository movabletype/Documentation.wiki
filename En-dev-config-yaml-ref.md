# The (in)Complete Reference for config.yaml

```yaml
# General
name: Action Streams
id: ActionStreams
key: ActionStreams
author_link: http://www.movabletype.org/
author_name: Six Apart
description: <MT_TRANS phrase="Manages authors' accounts and actions on sites elsewhere around the web">
version: 2.33
plugin_link: http://www.movabletype.org/
l10n_class: ActionStreams::L10N
doc_link: http://www.movabletype.org/plugin/docs

# Database
# increase schema_version every time you change the DB - it will trigger install.
schema_version: 17
# adding objects to MT, but can also add properties to existing objects
object_types:
    # in this case, "profileevent" is the model name, and "ActionStreams::Event" is the Perl class
    profileevent: ActionStreams::Event
```


# Tags


# Listing Framework

# Plugin Configuration

* blog_config_template: blog_config_template.tmpl
* system_config_template: sys_config_template.tmpl
* settings:

# Applications

* init_app: $ActionStreams::ActionStreams::Init::init_app
* applications: - under this key an application-specific data. under it, there should be the name of the application, and under that the application data categories.
** cms: