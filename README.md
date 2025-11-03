### What is it?

__This repository contains a JSON-file with a list of platforms (operating systems) and their versions for devices like PC, mobile, smart TV and watches.__

The file is required for one of my projects that under in development yet, but anyone can use this file for store and use in their projects (for example, issue tracker).

### Notes

* Remember that this file is created for services that need to receive and store data from it. Therefore, once an object is added, it should NOT be deleted. Renaming an object is only recommended to correct an mistake/typo.
* Considering that there are less than 10 types of devices, platforms and its versions in the world, the value of these IDs is limited to 1 byte (1-255).
* Platforms for desktop doesn't have versions because, for my purposes, storing the desktop OS versions is not necessary (especially for Linux and its 100+ distros 🌚)

### Structure

#### Root

+--------------------+--------------=---------------------------------------------------------------------------------------------------------------------+
| Field              | Type         | Description                                                                                                         |
+--------------------+--------------+---------------------------------------------------------------------------------------------------------------------+
| `version`          | `uint32`     | Version of the data. You must specify the editing date in the YYMMDD format. Example: `251103` means _03 nov. 2025_ |
| `types`            | `Type[]`     | Array of [`Type`](#type) objects representing the device type.                                                      |
| `platforms`        | `Platform[]` | Array of [`Platform`](#platform) objects.                                                                           |
+--------------------+--------------+---------------------------------------------------------------------------------------------------------------------+

#### `Type`

+---------------+--------------+--------------------------------------------------------------------------------------------------------------------------+
| Field         | Type         | Description                                                                                                              |
+---------------+--------------+--------------------------------------------------------------------------------------------------------------------------+
| `id`          | `byte`       | ID of the object.                                                                                                        |
| `name`        | `string`     | Name                                                                                                                     |
+---------------+--------------+--------------------------------------------------------------------------------------------------------------------------+

#### Platform

+---------------+--------------+--------------------------------------------------------------------------------------------------------------------------+
| Field         | Type         | Description                                                                                                              |
+---------------+--------------+--------------------------------------------------------------------------------------------------------------------------+
| `id`          | `byte`       | ID of the object.                                                                                                        |
| `typeId`      | `byte`       | [Type](#type) ID                                                                                                         |
| `name`        | `string`     | Name.                                                                                                                    |
| `versions`    | `Version[]`  | Array of [`Version`](#version) objects.                                                                                  |
+---------------+--------------+--------------------------------------------------------------------------------------------------------------------------+

#### Version

+---------------+--------------+--------------------------------------------------------------------------------------------------------------------------+
| Field         | Type         | Description                                                                                                              |
+---------------+--------------+--------------------------------------------------------------------------------------------------------------------------+
| `id`          | `byte`*      | ID of the object.                                                                                                        |
| `name`        | `string`     | Name                                                                                                                     |
+---------------+--------------+--------------------------------------------------------------------------------------------------------------------------+