# Phase 4

## Introduction

This document describes the requirements for the fourth and final phase of the Software Laboratory project.

## Requirements

### Logging

Add logging of any relevant event information into the developed application.
Use the [Simple Logging Facade for Java (SLF4J)](http://www.slf4j.org/manual.html), configured with the binding for the [Simple](http://www.slf4j.org/apidocs/org/slf4j/impl/SimpleLogger.html) implementation.
See [TimeServlet.java](https://github.com/isel-leic-ls/1516-1-common/blob/master/src/main/java/pt/isel/ls/apps/http/TimeServlet.java) for an example.

### Resource creation via the HTTP interface

The main goal for this requirement is to add support for the commands with `POST` method in the HTTP interface.
For that, the representations for the following resources should be augmented with HTML forms:

* `/movies`
* `/movies/{mid}/ratings`
* `/movies/{mid}/reviews`
* `/collections`
* `/collections/{cid}`

Each one of these forms must, when submitted, send a POST request to the associated resource. 
For instance:
* The representation returned on a `GET /movies` request should contain a form with the fields `title` and `releaseYear`.
* This form, when submitted, must send a `POST` request to `/movies` containing these two fields in the body.
* If the `POST` request is successful, i.e. a new movie was created, its response should be a `303 See Other` with the Location header pointing to the created resource (e.g. `/movies/{mid}`).

### Hosting on Heroku

Host the application on the [Heroku](https://www.heroku.com/) and [AppHarbor](https://appharbor.com/) PaaS (Platform as a Service) providers, following the guidelines described in the [Deploying to Heroku](Deploying-to-Heroku) page and the [Using a hosted SQL Server](Using-a-hosted-SQL-Server) page.

### Delivery

The completed project must be delivery until June 18 (end of week 15), via the creation of a 1.0.0 tag on the GitHub repository.
  