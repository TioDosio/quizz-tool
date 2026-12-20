# Question pool format (QPF)

Plain text, one line per item, designed so an LLM spends as few tokens as possible. Save as `.txt` (any extension works).

```
#title Security+ SY0-701 Set 1
#exam SY0-701

[2.3|2]Which protocol encrypts remote shell sessions?
-Telnet
+SSH
-rlogin
-FTP
!SSH encrypts the whole session; the others send cleartext.
```

## Rules

| Line | Meaning |
|---|---|
| `#title X` | Pool name (optional, defaults to file name) |
| `#exam X` | Exam code (optional) |
| `[tag\|diff]text` | Question. Prefix is optional: `[2.3]`, `[2.3\|2]` or none. Difficulty 1 easy, 2 medium, 3 hard |
| any other line before the answers | Continues the question text (logs, code, scenarios) |
| `+option` / `-option` | Correct / wrong option. Two or more `+` = multiple select ("choose N") |
| `=T` / `=F` | True/false |
| `>item` | Ordering: list items in the correct order (shuffled on screen) |
| `~left\|right` | Matching pair. Right values can repeat |
| `!text` | Explanation (optional, may span several `!` lines) |

- Blank lines are optional; a new question starts at the first plain line after answer lines.
- Lines starting with ``` are ignored, so a pasted code block works as-is.
- One answer type per question. Question text lines must not start with `+ - = > ~ ! #`.
- Questions are identified by their content, so the same question in two pools is only asked once and its learning history follows it.

## Prompt: generate a pool

```
Create <N> practice questions for <EXAM> about <TOPIC or "the material below">. Output ONLY the pool inside one code block, no other text.

FORMAT
#title <short pool name>
#exam <exam code>
Blank line between questions. Each question:
[<objective>|<difficulty 1-3>]<question text>
then answer lines of ONE type:
+correct option / -wrong option   (choice; 2+ "+" lines = multiple select)
=T or =F                          (true/false)
>item                             (ordering; list in the correct order)
~left|right                       (matching; one pair per line)
!<explanation, max 25 words>      (optional, last line)

RULES
- Objective = exam objective number, e.g. 2.3. Difficulty 1 easy, 2 medium, 3 hard.
- Mix: about 60% single choice, 15% multiple select, 10% true/false, 10% ordering, 5% matching.
- Choice questions have 4 options with plausible distractors; no "all of the above".
- Only answer lines may start with + - = > ~ !

EXAMPLE
[2.3|2]Which protocol encrypts remote shell sessions?
-Telnet
+SSH
-rlogin
-FTP
!SSH encrypts the whole session; the others send cleartext.
```

## Prompt: follow-up from exported results

Paste the generation prompt above first if it is a new chat, then:

```
Below are my results from a practice quiz. Generate <N> NEW questions (not rewordings of these) that target the concepts I missed and my weak tags, in the same pool format. Include an explanation (!) on every question.

<paste export here>
```
