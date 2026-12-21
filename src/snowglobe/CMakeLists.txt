cmake_minimum_required (VERSION 3.10)
project (compiz-snowglobe)

find_package (Compiz REQUIRED)

include (CompizPlugin)
include (CompizCommon)
include (CompizPackage)

add_definitions (-DBOOST_BIND_GLOBAL_PLACEHOLDERS)

include_directories (/usr/include /usr/include/compiz /usr/include/glibmm-2.4 /usr/lib/x86_64-linux-gnu/glibmm-2.4/include /usr/include/sigc++-2.0 /usr/lib/x86_64-linux-gnu/sigc++-2.0/include /usr/include/startup-notification-1.0)
link_directories (/usr/lib/x86_64-linux-gnu)
compiz_plugin (snowglobe PLUGINDEPS opengl composite cube)
target_link_libraries (snowglobe GL)
