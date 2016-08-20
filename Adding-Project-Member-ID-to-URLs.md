Including the Project Member ID in URLs allows you to associate survey and form information with an Open Humans member.

## In the post-sharing URL

An [on-site project]() can send users to a URL after they join and authorize the project.

If this URL includes "PROJECT_MEMBER_ID" within it, this will be replaced that with the member's [[Project Member ID]]. For example:

```
http://www.example.com/?id=PROJECT_MEMBER_ID
```

This allows you to direct them to an external survey you operate (e.g. using Google Forms). You can [[record their Project Member ID|Recording Project Member ID in surveys]] to connect their responses to corresponding data in Open Humans.

## In messages sent through Open Humans

Your project can send messages through Open Humans. (This enables you to communicate with project members without having access to their email.)

If this message includes ``{{ PROJECT_MEMBER_ID }}`` within it, this will be replaced with the member's [[Project Member ID]]. This enables you to include it in a URL, for example:

```
Thanks for joining our project!

We have a follow-up survey we'd like you to complete: http://www.example.com/?id={{ PROJECT_MEMBER_ID }}

Sincerely,

Our Project
```