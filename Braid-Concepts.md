## Introduction

To understand braid, I came up with concepts / analogies that should make it easy to understand how things work in braid. It is split into three main concepts, these are __Braid__ __Threads__ and __Modifiers__.

### Braids

A Braid is a term that is used to refer to a collection of threads. A braid at it's most basic idea is not just a collection of threads but exposes an api for a specific user and all of the content they have available from their threads plus any additional data they have made available through the use of applying a modifier.

### Threads 

A Thread is a stream of content that is regularly checked and updated dynamically based on its source. A thread is a way of representing the data from a content service. You can give it a name, a description and any additional details that are needed to allow the system to pull entries from that source. With the addition of Modifiers, you can apply modifiers to specific threads that allow you to insert custom data. More on modifiers in the next section.

## Modifiers

### Overview

A Modifier is the part of the system that allows you to apply custom data to the entries that come in from a thread. At the moment, the Modifier can be categorised into types, by doing this people will know that there are common ways of modifying their entries that come in through the system.

### Modifier Types

Like mentioned, modifiers can be placed into types, the idea of these types is a common way of referring to them. The types will be as followed. I'm hoping the name of the modifier types will be fairly self-explanatory.

#### Collection

A collection type modifier allows a person to group entries in a thread together. As an example say we were to to categorise Youtube videos using braid. We would make a modifier called categories based on the modifier type called collection. The system would recognise that modifier and append a blank category to all the entries that modifier is suppose to effect. Once a category property has been filled in, all the effect entries will then be sortable based on that category.

#### Content

A content type modifier grants the ability to append an empty content field to entries within a thread. As an example if you wanted to include a write up of how something was made in a design screenshot maybe taken from Dribbble or Behance. You would be given a way of writing that content again in the admin section based on the modifier type. However all entries when queried from the api will have a content field attached as well as any original content that was pulled in.

#### Date

Allows you to add a date to entries and then allow them to be sorted by them. You can hopefully start to see how you could easily start to make a portfolio site just based on pulling the images from another service then adding modifiers and then filling them in on the admin area of your braids.

#### Image?

This is only a thought at the moment, I've been trying my hardest to not need having to host images and files. Really all braid is, is store references and then puts data together and makes it available all from one unified api.

### How Modifiers Work

Modifiers work by giving you the ability to modify the entries that are taken from a thread. The relationship between a thread and a modifier is a many to many relationship. A user makes a new modifier and then they are able to apply it to multiple threads if they want to. However the idea of a modifier is that modifiers can be stacked onto a thread. Resulting in this many to many relationship.

When a thread is created and pulled into the database. It will only know one thing, this is that it has come from the service specified. When we add a modifier it knows that it will check to see if all of the entries have that modifier set on it. If not it will add a blank version of that modifier to the data in the database. From that point the system also knows that any new entries that are pulled down into the database on the next poll check should have a modifier applied. These modifier properties with then be added automatically on every new pull from the source from that point onwards.