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
  # adding meta-data to the entry object:
  entry:
    moredata_entry: text meta

# Tags
# This category add tags to the static publishing only. The PHP side have a different system
tags:
  function:
    TemplateCallback: $TemplateCallback::TemplateCallback::Tags::template_callback
  block:
    SetTemplateCallback: $TemplateCallback::TemplateCallback::Tags::set_template_callback
  modifier:
    mymod: $TemplateCallback::TemplateCallback::Tags::modifier

# Plugin Configuration
# these templates will be displayed in the plugin screen, in blog and system context
blog_config_template: blog_config_template.tmpl
system_config_template: sys_config_template.tmpl
settings:
  rebuild_for_action_stream_events:
    Default: 0
    Scope: blog
  do_auto_expire_events:
    Default: 0
    Scope: system

# Applications
# This will be run before the app started
init_app: $ActionStreams::ActionStreams::Init::init_app
# under applications we put application-specific keys
applications:
  cms:
    methods:
      # shortest way: a method and the handler
      list_profileevent: $ActionStreams::ActionStreams::Plugin::list_profileevent
      # full options
      other_profiles:
        code: $ActionStreams::ActionStreams::Plugin::other_profiles
        # setting this to zero will let users call this even if not logged-in
        requires_login: 0
        # disable direct requests to this method. If not logged-in user is trying
        # to call it, he will redirect to a clean login page, and then to the dashboard.
        no_direct: 1
        # if the method returns error, the error will be returned as JSON and not HTML
        app_mode: JSON
        # disable a method in certain conditions. kind of silly.
        condition: sub { my $app = shift; return $app->param('dialog'); }

```


# Listing Framework


# Applications

* init_app: $ActionStreams::ActionStreams::Init::init_app
* applications: - under this key an application-specific data. under it, there should be the name of the application, and under that the application data categories.
** cms: