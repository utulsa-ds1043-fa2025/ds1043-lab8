# Lab 8: The Sun Also Rises On Demand

Due: 2025-11-18 at 8:00 AM

## Instructions

Create a program (`sunbot.py`) that subscribes to a pub-sub channel specified as a system parameter, listens for requests, and publishes messages with a response.

We will be using the following web services:

- https://sunrise-sunset.org/api (for astronomical data)
- https://nominatim.org/release-docs/latest/api/Overview/ (for place data)
- https://docs.ntfy.sh (for pub-sub)

Your program should recognize the following commands:

- /rollcall - Publish a message with your name
- /timezone [identifier] - Set the timezone to be used for queries (default to 'UTC')
- /suntime [city, state] - Publish a message containing the sunrise and sunset times for the current date at the specified location. If location is not specified, assume the Center of the Universe (i.e. Tulsa, OK)
- /help - Publish a message that contains this list of commands

Read the channel URL in from the command line or run configuration (i.e. using `sys.argv`). This URL should look something like `https://ntfy.sh/utulsa-ds1043/`.

## Implementation Advice

- You should have a main function/block which opens a streaming `GET` request and loops through events. These events will be presented as JSON strings. If the event is a message, check to see if the message starts with any of the defined command strings. If so, parse the message and pass it off to a function that implements that command.
- You can use a dictionary as a "registry" that matches command names to the functions that handle them.
- You will probably want to use [`urllib.parse`](https://docs.python.org/3/library/urllib.parse.html#urllib.parse.urlencode) from the Python standard library to construct your API URLs. A RESTful API URL typically follows the pattern: `https://<domain>/<endpoint>?<parameters>`. Read the documentation to understand what each endpoint does, the kind of HTTP request that should be used for it, and the parameters it supports or data it needs.
- Read the documentation for each API, and follow any guidance provided about request rate limits. You might want to put some sort of hard limit in your code (via something like a constant global) to ensure that requests to your program do not exceed those limits.
- Please do take advantage of MarkDown formatting and setting the `title` property in your request headers.

