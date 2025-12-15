# Reproduce wrong Annotation-Processor version inheritance

This repository contains two almost identical projects. They are reduced to the minimum, so there is no code. Only two annotation processors are configured. In the root project they are configured with full artifact coordinates. In the `child` project only `goupId` and `artifactId` are configured. The only difference between the two projects is that in the `broken` directory the order of the annotation processors in the `child` project is flipped.

## Expected

I would expect both projects to build fine.

## Actual

Building this with Maven 3.9.9 results in success for the `works` directory, where the order of the annotation processors in the `child` project matches the order in the root project.

In the `broken` directory it results in an error. The message indicates, that for dependency resolution the versions of the annotation processors was flipped. It appears that the versions were not mapped in the child project based on the coordinates, but just by the index in the list of paths. This - to me - is counter intuitive and therefor I believe it is a bug.

