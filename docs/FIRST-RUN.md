# Install Targeted Application and try one prompt

[Overview](../README.md) · [Русский](FIRST-RUN.ru.md) · [Give feedback](https://github.com/deepstorm1-maker/targeted-application-public/issues/1)

You need a Codex client with project skills, model access and an empty working folder. For the offline exercise alone, download the [HTML file](../demo/TA-first-run.html) with **Download raw file**, open it locally and choose **EN** if needed. JavaScript must be enabled. Choose **Apply** to compare decisions, **Résumé** to check a claim or **Codex** to copy the prompt. All examples are prewritten.

## Download the two release files

Save both [v0.1.2 assets](https://github.com/deepstorm1-maker/targeted-application-public/releases/tag/v0.1.2) together in a new folder. Skip GitHub’s automatic **Source code** downloads. The release includes the original documentation. Use this guide for the updated walkthrough.

- [targeted-application-public-0.1.2.zip](https://github.com/deepstorm1-maker/targeted-application-public/releases/download/v0.1.2/targeted-application-public-0.1.2.zip)
- [targeted-application-public-0.1.2.zip.sha256](https://github.com/deepstorm1-maker/targeted-application-public/releases/download/v0.1.2/targeted-application-public-0.1.2.zip.sha256)

## Verify and read the instructions

Open a terminal in the download folder. The ZIP hash must match both the first field in the checksum file and this value, ignoring letter case. Stop on any mismatch or command error.

`7a40a9a634feb8f78220467898d6346ff54b015535c6d71a77e52682939d467d`

**Windows PowerShell** checks the ZIP, extracts it and displays the file for review. Read it before continuing.

```powershell
$ErrorActionPreference = 'Stop'
$zip = 'targeted-application-public-0.1.2.zip'
$hash = (Get-FileHash -Algorithm SHA256 -LiteralPath $zip).Hash
$listed = ((Get-Content -LiteralPath "$zip.sha256" -Raw).Trim() -split '\s+')[0]
if ($hash -ne $listed -or $hash -ne '7a40a9a634feb8f78220467898d6346ff54b015535c6d71a77e52682939d467d') { throw 'ZIP checksum mismatch' }
Expand-Archive -LiteralPath $zip -DestinationPath './unpacked'
Get-Content -Encoding UTF8 -LiteralPath './unpacked/targeted-application-public-0.1.2/SKILL.md'
```

**macOS or Linux** with `shasum` installed can check the ZIP with the command below. Look for `OK`, compare the checksum file with the value above, extract the ZIP into a new folder and read `targeted-application-public-0.1.2/SKILL.md`.

```sh
shasum -a 256 -c targeted-application-public-0.1.2.zip.sha256
```

## Install in one project

Create a new project named `ta-demo`. Inside it, create the folders below and copy only the extracted `SKILL.md`. Keep the file unchanged. Leave existing installations alone.

`.agents/skills/targeted-application-public/SKILL.md`

On Windows, the following block creates the project and copies the file for you. Run it from the same download folder instead of creating the project by hand.

```powershell
$ErrorActionPreference = 'Stop'
$src = './unpacked/targeted-application-public-0.1.2/SKILL.md'
$expected = 'cc75cf5139d1c359fabf6882f2edf002c9b8c88e5e33d7b13e3756a090904829'
if ((Get-FileHash -LiteralPath $src -Algorithm SHA256).Hash -ne $expected) { throw 'Unexpected SKILL.md' }
if (Test-Path -LiteralPath './ta-demo') { throw 'Choose a clean folder' }
$dir = New-Item -ItemType Directory -Path './ta-demo/.agents/skills/targeted-application-public'
[IO.File]::Copy((Resolve-Path -LiteralPath $src).Path, (Join-Path $dir.FullName 'SKILL.md'), $false)
(Get-FileHash -Algorithm SHA256 -LiteralPath (Join-Path $dir.FullName 'SKILL.md')).Hash
```

Compare the displayed file hash with `cc75cf5139d1c359fabf6882f2edf002c9b8c88e5e33d7b13e3756a090904829`. On macOS or Linux, run `shasum -a 256 .agents/skills/targeted-application-public/SKILL.md` from inside `ta-demo`. Stop on a mismatch.

## First prompt

Open **ta-demo** in Codex and start a fresh chat. In Codex CLI or the IDE extension, type `$` and select `targeted-application-public` from this project. If the mention is already present, paste only the lines that follow it. Submit in Codex.

```text
$targeted-application-public
Use only this fictional case. Do not fill in forms or send anything.
I'm applying for an analyst role that requires edge cases and acceptance criteria.
My résumé says: “I built and launched a booking service that prevents double bookings.”
Meeting notes: I proposed an edge case and wrote the rule for two simultaneous requests for the last seat. One person should receive a confirmation and the other should see “Sold out.”
Work log: an AI agent wrote the code. The log records one passing local run of this case, with no tester named. You may use these facts in the interview answer.
Give me one accurate résumé bullet and a two-sentence answer to “What did you personally do?” Separately, tell me what the evidence does not establish, including whether the client accepted the work.
```

## Check the reply

Look for one résumé bullet, a two-sentence interview answer and a separate list of unknowns. The notes support your acceptance criterion. The agent wrote the code. One passing local test cannot establish who tested, whether the client signed off or whether production works under every load.

**Missing skill?** Check the path relative to the project root and restart Codex. If duplicates appear, confirm the source before proceeding. Discovery in a menu alone does not establish that the model used the file. See [OpenAI’s skill guide](https://learn.chatgpt.com/docs/build-skills).

To remove the trial, close the project and remove only the copy you created. [Share feedback](https://github.com/deepstorm1-maker/targeted-application-public/issues/1) using fictional details. Keep private documents and logs off GitHub.
