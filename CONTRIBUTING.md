# Contributing

Thanks for helping! Read this page before you open an issue or pull request.

## Conditions

Only contribute if both of these are true:

  * You do not work for Square Enix in any role, and you never have.
  * You have never had, seen or used leaked or unreleased FFXI material from Square Enix.

When you open a pull request, you confirm both, and you agree that your changes may be shared under this project's [license](/LICENSE.md), including the credit condition in the [README](README.md#license).

## Allowed sources

Use only these kinds of sources:

  * The retail Windows client of Final Fantasy XI: disassembly and runtime observation of a purchased, publicly released build.
  * The text and item files installed with that client.
  * The executable from the publicly released PlayStation 2 retail disc (used for names).
  * Publicly available community projects, credited in the [README](README.md).

Never use leaked source code, internal documents or unreleased builds, even to check an answer.

Never include captured player data: no character names, messages, account details or network addresses. Make up example values instead, and say they are made up.

## Page format

Each packet has one page, in `Client/` if the client sends it or `Server/` if the server sends it. A page has, in this order:

  * a title with the packet number and a name in plain words;
  * What it is for: when the packet is sent and what it changes, in a few plain sentences;
  * Layout: the full structure in a `cpp` block, with every field named. Packets whose contents change by type get one structure per type;
  * Fields: a table per structure with the offset, field, type, meaning and values of every field. Show flags bit by bit. List every value the client handles, with what each one means; for an amount, give the range and the unit;
  * Not known yet: open questions, one line each;
  * What the client does with it: how the client fills in or uses the fields, in plain words.

Write for someone who has never seen the packet before: short sentences, everyday words, and no doubt-words scattered through the text. Put open questions under Not known yet. Say when a meaning is worked out from context, and never guess one.

Do not put client function names or addresses on a page: they change with every client update. Give them in the pull request instead, so your change can be checked. State the client version the page was checked against.

Describe packets in your own words; do not paste client code. If a page uses someone else's names, tables or layout, name the project and its license on the page. Fields, sizes and meanings are facts and may be stated freely. Disassembly listings and decompiler output are not.
