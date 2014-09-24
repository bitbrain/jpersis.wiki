Welcome on the JPersis Wiki. On this page you find all chapters regarding this API.

# Table of contents

[I. Why JPersis?](#1-why-jpersis)<br />
[II. Models](#2-models)<br />
[III. Mappers](#3-mappers)<br />
[IV. Example](#4-example)<br />
[V. Drivers](#5-drivers)<br />
[VI. Custom annotations](#6-custom-annotations)<br />
[VII. Custom annotations](#7-name-converters)<br />

<a href="#" name="1-why-jpersis"></a>
# I. Why JPersis?

When using an object oriented language like Java it is time consuming to map data manually from a database to models and vise versa. You have to remember data types, validate input and output and you have to change your code for each use case.

JPersis is an easy to use interface which doesn't need much configuration or has many dependencies. You write your model, create a mapper and just insert and get data from your database.

<a href="#" name="2-models"></a>
# II. Models
A model is a simple Java class with attributes. There are some restrictions to fullfill the role:

* each model has to annotate one and only one field by a ```@PrimaryKey``` annotation
* except ```Date``` no other classes are allowed as field data types
* if a model has a custom field data type, it has to be annotated by ```@Ignored```
* a model needs a public constructor without arguments

<a href="#" name="3-mappers"></a>
# III. Mappers

<a href="#" name="4-example"></a>
# IV. Example

<a href="#" name="5-drivers"></a>
# V. Drivers

<a href="#" name="6-custom-annotations"></a>
# VI. Custom annotations

<a href="#" name="7-name-converters"></a>
# VII. Name converters