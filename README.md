# Podsworth for Claude

Podsworth turns recordings into text, cleans podcast audio, and takes a voice out of music. With this plugin, you ask Claude for
that in your own words: "Clean these two tracks of my episode", or "Make subtitles for interview.mp4".

## What is in it

- **The Podsworth connector**, a remote MCP server at `https://api.podsworth.com/mcp`. It cleans podcast recordings from public
  links, or from files that you put on an upload page. You sign in to Podsworth in your browser, and choose there which account
  it uses, live or test mode, what it may do, and a monthly limit.
- **A skill** that tells Claude how to use Podsworth. If the program `podsworth` is on your computer and Claude can run
  commands, the skill uses it. Then Claude can also make transcripts, take a voice out of music, and work with the files on
  your computer. Without the program, it uses the connector.

The plugin starts no program by itself, installs nothing, and has no hooks. You install the program yourself, if you want it:
https://docs.podsworth.com/guides/cli/

## What it sends

The recordings that you name, and your requests about them, go to Podsworth. The plugin sends them nowhere else. Podsworth uses
service providers, for example to store files and for a part of the audio work. If you ask for it, Podsworth also puts the
finished files in your own Google Drive or Dropbox folder.

Podsworth deletes uploaded and processed files 30 days after they're created. You can delete them sooner. If you keep a project,
its files stay until you delete them or close your account. We may keep selected excerpts longer to improve our audio processing,
as described in our Terms of Service. All of it is here: https://podsworth.com/privacy

## What it costs

The plugin is free. Podsworth work uses credits of your Podsworth account: 1 credit is 1 minute of audio. Claude tells you the
price first. Test mode costs nothing.

## Help

Write to support@podsworth.com. You can end the connection on your Podsworth account page at any time.
