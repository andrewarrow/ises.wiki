**It's So Easy Slack**

When you run in sync mode it:

1. loops thru all your rooms and writes last 10 messages to the `cache` directory.
2. skips ones with a mute file
3. looks for a `say` file, if found, says each line as you, deletes file.


