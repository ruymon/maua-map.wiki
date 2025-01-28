## Introduction
This document provides guidelines and conventions for managing map layers used in the project. The layers were built and edited using QGIS software, a powerful open-source geographic information system. This documentation covers layer naming conventions, types of layers, and best practices for maintaining and updating them.

## Setup: Installing QGIS
To work with the map layers, you need to have QGIS installed on your machine. Follow these steps to install QGIS:

1. Download QGIS from the official website: [https://qgis.org/](https://qgis.org)
2. Choose the appropriate version for your operating system (Windows, macOS, Linux).
3. Follow the installation instructions provided on the website.
4. Once installed, open QGIS and ensure that it runs correctly.
5. **Set the Coordinate Reference System (CRS) to EPSG:32723**: This CRS is used to ensure accurate spatial representation for the project, as it is designed for UTM Zone 23S, which covers our area of interest. 
   - For a detailed explanation of the CRS and its importance, refer to our [[Directions System page](https://chatgpt.com/c/67991142-1f5c-8002-bdf5-77d368d54183#)](#).

## Map Layer File Conventions
Proper naming and structuring of map layers ensure clarity, maintainability, and ease of future modifications.

### Naming Conventions
To maintain consistency across the project, the following naming conventions must be followed:

1. **English Standardization:** All file names are in English. Despite the project being for a Brazilian institute, English ensures global accessibility and avoids accent-related issues.
2. **File Naming Pattern:** The naming format for files is:
   
   ```
   [DESCRIPTION]-[LAYER TYPE]-[REVISION DATE].[file-extension]
   ```
   
   This format makes it easy to identify the purpose of each file.

## Layer Types
Each layer type serves a distinct function. The file name includes a descriptor to specify its type.

### 1) Shape Layers
Shape layers store polygon data representing different campus locations. Files using the `shape` suffix are:

#### `buildings-shape-[REVISION DATE].geojson`
Contains polygon data of all buildings on campus.

#### `campus-outline-shape-[REVISION DATE].geojson`
Defines the perimeter of the campus, acting as the base layer for all other layers.

#### `pool-field-shape-[REVISION DATE].geojson`
Stores polygons representing the campus pool and outdoor sports field.

#### `street-shape-[REVISION DATE].geojson`
Represents the internal streets of the campus as polygon shapes.

### 2) Point Layers
Point layers are used to attach information to specific coordinates. These layers differ from the standard naming convention due to their specialized use cases:

#### `buildings-label-points-[REVISION DATE].geojson`
Contains points placed on top of buildings with labels indicating their respective block names. These labels should ideally be sourced from a database.

#### `node-points-[REVISION DATE].csv`
Stores navigation nodes as X,Y coordinates (Longitude, Latitude). The navigation system utilizes Graph Theory, where routes are defined by connecting nodes via edges.

### 3) Outline Layers
Outline layers contain vector line data extracted from the campus blueprint. These layers store various details, such as crosswalks, parking spaces, and building structures. However, since all features are stored as vector lines, distinguishing between them can be challenging. Future improvements should involve breaking these layers into distinct `shape` layers.

#### `blueprint-outline-[REVISION DATE].geojson`
Contains the full vectorized outline of the campus blueprint.

## Best Practices for Maintaining Layers
- **Version Control:** Always use the revision date in the file name to track changes.
- **Backup Files:** Keep backups of previous versions before making significant modifications.
- **Consistent Formatting:** Ensure coordinate data follows the correct projection system used in the project.
- **Layer Separation:** Avoid storing multiple types of features in a single layer; keep data modular for better management.
