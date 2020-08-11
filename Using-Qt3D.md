Using Qt3D
==========

RBDL-Toolkit uses the Qt3D framework to create 3D scenes displaying the models and other data. In this article i will give a brief overview on how to use Qt3D and give links to some additional resources.

## Basics

Normally when creating 3D scenes as a programmer you need to be familiar with OpenGL and graphics programming, which involves a lot of math and deals with the lower levels of how 3D data is represented in memory. 

With Qt3D you don't need to deal with this. Instead we can describe our scene and our view as a tree of objects, that describe what objects are in the scene, which material they and where the camera is positioned. 

