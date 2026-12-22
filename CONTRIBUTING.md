# Contributing to TizenForge

Thank you for your interest in TizenForge.

## Report a bug

Open an issue in the repository of the project. Attach the file of `tizenforge report`, and write the TV model and the software version. The report removes the TV address and the TV ID.

## Change code

1. Read the README of the repository. It tells you how to build and test the project.
2. Make one change for each pull request. Run the checks that the README names before you send it, for example `nix flake check`.
3. Write commit messages as conventional commits, for example `fix: stop the service when the TV turns off`.

Tests on a real TV are welcome. Write the TV model and the software version in the pull request.

## License

The projects are under GPL-3.0-only. The forks keep the licenses of their upstream files. The crate `tizenforge-jpeg2000` of platform is under Apache-2.0 OR MIT, as its upstream code. When you send a change, you agree that it has the license of the files that it changes.
