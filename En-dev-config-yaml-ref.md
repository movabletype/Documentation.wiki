# The (in)Complete Reference for config.yaml

# General

* name: Action Streams
* id: ActionStreams
* key: ActionStreams
* author_link: http://www.movabletype.org/
* author_name: Six Apart
* description: &gt;MT_TRANS phrase="Manages authors' accounts and actions on sites elsewhere around the web"&lt;
* version: 2.33
* plugin_link: http://www.movabletype.org/
* l10n_class: ActionStreams::L10N
* doc_link: http://www.movabletype.org/plugin/docs


# Tags

# Database

* schema_version: 17
* object_types:  - a hash, whose keys are the object model name, and the values are the Perl object class

# Listing Framework

# Plugin Configuration

* blog_config_template: blog_config_template.tmpl
* system_config_template: sys_config_template.tmpl
* settings:

# Applications

* init_app: $ActionStreams::ActionStreams::Init::init_app
