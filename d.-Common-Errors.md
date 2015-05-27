MongoDB Database 
================
 
MongoDB database package is used to store and retrieve real data of ROSPlan (rosplan_scene_database, and rosplan_scene_message_store nodes). For instance, pose data is stored in MongoDB and retrieved by MoveBase ROSPlan component. For more information about MongoDB, please visit: [ROS MongoDB Tutorial](http://wiki.ros.org/mongodb_store). 
 
#### Common MongoDB Errors
 
The user needs to stop the MongoDB service running in the background by default. If you run the simulation without killing the default MongoDB service, Rosplan_scene_database node would die, and visualisation (rviz) will not be able to store/load create roadmap (/kcl_rosplan/roadmap_server will not be available). to stop default MongoDB service: sudo service mongodb stop. 
 
When simulation and visualisation are not shutdown properly, MongoDB may fail to start, and you may get “Unclean shutdown detected” error. In this case, you need to delete rosplan_knowledge_base/common/mongodb.lock file to clean up database. For more information, please visit: [MongoDB Repair Homepage](http://dochub.mongodb.org/core/repair) 