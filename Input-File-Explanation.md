# X, Y, and Z components of eye position, view direction, and up direction.

eye   eyex eyey eyez

viewdir   vdirx  vdiry  vdirz

updir   upx  upy  upz

# Horizontal fov
hfov   fovh

# Image size
imsize   width  height

# Background color of image, η meaning index of refraction utilized for transparency
bkgcolor r g b η

# Light position, w being type (point or directional), and color
light x y z w r g b

# Material of geometric object. Contains diffuse, specular, and ambient component. Also contains transparency and index of refraction components
mtlcolor Odr Odg Odb Osr Osg Osb ka kd ks n α η

# Texture image file as ASCII.ppm file
texture earthtexture.ppm

# X, Y, and Z, position of sphere and its radius.
sphere   cx  cy  cz  r

# Vertex
v   x1 y1 z1

#Normal vertex
vn   nx1 ny1 nz1

# Texture coordinate
vt   u1 v1

# Each vertex for the face of a triangle
f v1 v2  v3

# Triangle vertices and normal vertices
f   v1//vn1    v2//vn2    v3//vn3

# Flat shaded textured triangle
f   v1/vt1   v2/vt2   v3/vt3

# Smooth shaded texture triangle
f   v1/vt1/vn1     v2/vt2/vn2   v3/vt3/vn3