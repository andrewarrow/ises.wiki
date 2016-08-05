**It's So Easy Slack**

https://streamable.com/caag

When you run in sync mode it:

1. loops thru all your rooms and writes last 10 messages to the `cache` directory.
2. skips ones with a mute file
3. looks for a `say` file, if found, says each line as you, deletes file.

When you run in read mode it:

1. loops thru every room in cache, sorts by most recent, displays messages
2. to responde, just edit a say file in the right cache/room directory.
3. then sync again