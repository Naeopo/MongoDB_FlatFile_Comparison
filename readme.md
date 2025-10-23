# Project: Chai (Chat + AI)

This repository contains the source code for the "Chai" command-line AI chat application, developed as part of the DBT230 course.

## Author

**Name:** Edwin DuCharme

## Lab 1: Flat-File Persistence

This lab focuses on building the foundational persistence layer using a simple flat-file (JSON) system. The goal is to establish a performance baseline for file I/O operations, which will serve as a benchmark for subsequent labs involving more advanced database technologies.


## Q1: 
## How append times changed as the number of messages grew for flat files vs MongoDB?

As more messages were added MongoDB became faster than Flat File as a result. You see these performance increases because it's not constantly reading the entire file into memory, and then writing it entirely back to the file.

## The difference in read times for retrieving the full conversation?

The read time for Flat File would be faster cause its not on a network or doing BSON decoding and just parses the JSON file.

## Q2:
## In MongoDBManager, we use the $push operator in append_message(). Research what "atomic operations" means in the context of databases. Why is this important for a chat application where multiple messages might be added rapidly?

Well since its atomic it makes sure that one action is done before being change by another. If this didnt happen this could cause problems if people send messages at the same time then this could cause a conflict. Mongo uses $push, locks the document, adds the new message, then unlocks the document.

## Q3:
## Imagine your chat application goes viral and now has 1 million users, each with an average of 10 conversation threads containing 500 messages each.
## Compare how FlatFileManager and MongoDBManager would handle:

## Finding all threads for a specific user

For FlatFile, each conversation thread would be a seperate JSON file, which would make it slow down as its not as fast as database queries. For MongoDB, all the threads would be stores as documents in its own collection. Then listing these threads would be as simple as querying it.

## Loading a specific conversation

For FlatFile, it has to open and parse the JSON file. This wouldn't be too bad with 500 messages but if conversaions grow this would take much longer to read, the update, then write it back. For MongoDB, each conversation is stored in an array, then again all you would have to do is query. It would also make sure it doesn't overwrite any data.

## Storage organization and file system limits

For FlatFile, since each conversation is a seperate file, millions of files would go to the systems limit very fast. Backing these up would be manual and tedious. Also the file structure would be nested folders by user ID. You need to be very careful with file structure to avoid mishaps. For MongoDB, all the data is stored inside a colletion in the database. It would handle millions of files internally. It would automatically manage its file strucutre. You can scale the storage horizontally with sharding. (I definitely researched MongoDB sharding for this. Didn't really know its file structure well)

## Q4:
## One advantage of the embedded messages design (what we currently use)
It doesn't have a messy file structure and is all in one place. You can easily query to find conversations in the array.

## One advantage of the separate message documents design
Having seperate message documents would make it so multiple clients could write messages at the same time without Mongo locking the whole conversation.

## A scenario where you would choose the separate messages design instead
A chat app with many many users would make it more beneficial. You don't want to constantly lock users out when people are all using it at the same time. MongoDb also has a document size limit. Which could conflict with things on a large scale.

