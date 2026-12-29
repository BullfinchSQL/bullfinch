<p align="center">
  <img src="doc/branding/bullfinch.svg" width="156" alt="BullfinchSQL logo">
</p>
<h1 align="center">BullfinchSQL</h1>
<p align="center">An independent fork of the Firebird relational database</p>
<p align="center">
  <a href="https://github.com/BullfinchSQL/bullfinch/issues">Issues</a> ·
  <a href="https://github.com/BullfinchSQL/bullfinch/pulls">Pull requests</a> ·
  <a href="https://github.com/BullfinchSQL/bullfinch/discussions">Discussions</a>
</p>

BullfinchSQL gives developers a place to review, test and integrate proposed changes to
[Firebird](https://github.com/FirebirdSQL/firebird) while upstream review is still open.
Our goal is to shorten the time between a working patch and a build that others can try.

**Project status** · Early development. Use `main` for testing with disposable copies of your
databases. We aim to preserve compatibility with Firebird clients, SQL and database files.
Verify compatibility with your workload before relying on a particular revision.

## Bring a patch to BullfinchSQL

Already have a Firebird pull request? [Open an issue here](https://github.com/BullfinchSQL/bullfinch/issues)
with a link to the original PR. You can keep working in your existing branch.

- **For a bug fix**, include a minimal reproducer, the affected version and the expected result.
- **For a performance change**, include the query, plan, test data and measurements before and after the patch.
- **For a new feature**, describe the use case and any effects on existing applications, drivers or database files.

We aim to keep review decisions public, preserve authorship and share useful tests and fixes
with the Firebird project. When a patch needs more work, the review should explain what remains
open and how to verify the next revision.

## Build from source

On Linux, install the prerequisites for the [Firebird build toolchain](https://firebirdsql.org/en/building-the-code/),
then run the following commands.

```sh
git clone https://github.com/BullfinchSQL/bullfinch.git
cd bullfinch
./autogen.sh
make
```

Record the exact revision with `git rev-parse HEAD`. For regression testing, see the
[Firebird QA suite](https://github.com/FirebirdSQL/firebird-qa). When comparing a patch
with upstream, use the same test data, server configuration and QA revision for both builds.

## Contribute

For new work, fork this repository, branch from `main` and open a pull request with a test or reproduction steps.
For changes to the on-disk structure (ODS), wire protocol or public API, start a
[design discussion](https://github.com/BullfinchSQL/bullfinch/discussions) first.

Report BullfinchSQL bugs in [our issue tracker](https://github.com/BullfinchSQL/bullfinch/issues).
Include the commit ID, operating system, server mode and steps to reproduce. If the problem also
occurs in Firebird, link the corresponding upstream report when available.

## Origins and licensing

BullfinchSQL is maintained independently of the Firebird Project. It builds on the work of
the Firebird contributors and the original InterBase source code released by Inprise Corporation
on 25 July 2000.

The inherited source code is covered by the [InterBase Public License](https://firebirdsql.org/en/interbase-public-license/)
and the [Initial Developer’s Public License](https://firebirdsql.org/en/initial-developer-s-public-license-version-1-0/),
as applicable. See individual files for copyright and license notices. Third-party components
retain their respective licenses.

[Firebird documentation](https://firebirdsql.org/en/documentation/) · [Upstream source](https://github.com/FirebirdSQL/firebird) · [Project history](https://firebirdsql.org/en/historical-reference/)
