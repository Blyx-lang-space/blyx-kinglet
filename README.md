<img src="assets/logo.png" width="112" height="112" alt="A small olive kinglet looks up beneath a brilliant gold crown.">

# Kinglet

Plan a full or single-range HTTP response against a known representation size. This Blyx workflow framework is part of the graphql, rpc and http collection.

An inclusive last byte becomes a read length with a plus one. Handle suffixes, empty resources and unsatisfied offsets explicitly. [IETF RFC 9110, byte ranges](https://www.rfc-editor.org/rfc/rfc9110.html#section-14.1.2)

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-kinglet](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-kinglet.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-kinglet)

## Checkpoint slices across shard boundaries

Map a checkpoint tensor slice to exact, shard-local byte ranges for storage or HTTP range readers. [Commands and worked example](https://github.com/Rahulchaube1/blyx-kinglet/blob/v0.2.0/SCALE.md) · [Measurements and source data](https://www.blyx-lang.space/articles/training-in-factors)

## Editor extension

Install **RahulChaube.blyx-kinglet** to run the worked example and use the framework’s function completions in a Blyx file. Open an empty `.blyx` file, enter `blyx-kinglet-demo`, then choose **Blyx: Run File**. [Editor downloads](https://www.blyx-lang.space/packages/kinglet#editor) · [Download the extension](https://github.com/Rahulchaube1/blyx-kinglet/releases/download/v0.2.0/blyx-kinglet-0.2.0.vsix) · [Starter with framework source](https://github.com/Rahulchaube1/blyx-kinglet/releases/download/v0.2.0/blyx-kinglet-starter-0.2.0.zip)

## Install and run

Install [Blyx 0.2.1](https://www.blyx-lang.space/download) with a Rust toolchain and host linker for native builds.

```sh
git clone --depth 1 --branch v0.2.0 https://github.com/Rahulchaube1/blyx-kinglet.git
cd blyx-kinglet
blyxc native-run example.blyx
blyxc native-run tests.blyx
```

[Run the editable browser example](https://www.blyx-lang.space/play?example=package-kinglet) · [Package page](https://www.blyx-lang.space/packages/kinglet) · [Handbook](https://doc.blyx-lang.space/guide/kinglet)

## Import the module

Run this in the directory containing your application's entry file.

```sh
git clone --depth 1 --branch v0.2.0 https://github.com/Rahulchaube1/blyx-kinglet.git vendor/kinglet
```

```blyx
use vendor::kinglet::kinglet;

fn main() {
    let size = 100.0;
    let mode = 1.0;
    let first = 90.0;
    let last = 200.0;
    let result = kinglet_respond(size, mode, first, last);
    if len(result) == 0 { println!("invalid"); return; }
    let mut i = 0;
    while i < len(result) {
        println!(at(result, i));
        i += 1;
    }
}
```

Expected output

```text
206
90
10
100
```

## API

`kinglet_respond(size, mode, first, last)`

Returns [status, body offset, body length, full length]. Mode 0 sends the full body, 1 uses first/last, 2 uses first as a suffix count. Header parsing and multipart ranges belong to the host. Invalid arguments and nonfinite results return an empty vector. Integers carried in numeric vectors use the exact range from −(2^53−1) to 2^53−1.

| Argument | Domain |
| --- | --- |
| size | A nonnegative exact integer |
| mode | A nonnegative exact integer |
| first | A nonnegative exact integer |
| last | A exact signed integer |

## Run the command-line project

Run the example with your own numbers. Vector arguments accept up to 16 comma-separated entries; use `[]` for an empty vector. The imported API accepts longer vectors. Invalid arguments return a nonzero exit status.

```sh
blyxc native-run project.blyx -- 100 1 90 200
```

## Libraries

- [ByteRange](https://github.com/Rahulchaube1/blyx-byterange/tree/v0.1.0) — Resolve a single inclusive HTTP byte range to an offset and length.
- [SuffixRange](https://github.com/Rahulchaube1/blyx-suffixrange/tree/v0.1.0) — Resolve an HTTP suffix-byte specification without negative offsets.

This release includes identical copies of both library modules so a tagged clone can build offline.

## Verification and contributions

The regression suite in [tests.blyx](tests.blyx) checks the example, boundary cases and invalid inputs. Include a short reproducer and your compiler version in [an issue](https://github.com/Rahulchaube1/blyx-kinglet/issues). The source is dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE). The [artwork notice](assets/NOTICE.txt) records credits for earlier editions.

## Connect with Rahul Chaube

[Portfolio](https://www.rahulchaube1.com/) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Hugging Face](https://huggingface.co/oncody) · [X](https://x.com/RahulChaube_) · [EverestQ](https://www.everestqai.com/) · [Contact](https://www.rahulchaube1.com/contact)

[Blyx website](https://www.blyx-lang.space/) · [BlyxTorch](https://www.blyx-lang.space/packages/blyxtorch) · [Handbook](https://doc.blyx-lang.space/) · [Community](https://www.blyx-lang.space/community)

Support Rahul’s open-source work through [GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) or [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube).

<!-- blyx-installation-check -->
## Check the installation

After extracting the Nest archive, run this command from the directory containing `vendor/`. The check uses the Blyx 0.2.3 general native toolchain.

```sh
blyxc native-run vendor/kinglet/verify_install.blyx
```

On success it prints `kinglet: installation checks passed` and exits with status 0. A failure prints its check number and description on standard error and exits with status 1. The cases exercise the installed implementation with its reference inputs and edge cases.

To call the 9 checks from your own Blyx test program, import `vendor::kinglet::verification` and call `kinglet_verify_install()`. The function returns zero on success or the first failed check number. Pass the number to `kinglet_check_name(code)` to retrieve the description.

The [Blyx framework editor source](https://github.com/Rahulchaube1/blyxxxx/tree/framework-editors-2026.12/editors/frameworks) also documents the editor editions.

<!-- /blyx-installation-check -->

<!-- blyx-batch-api -->
## Batch records

Import `vendor::kinglet::batch` and call `kinglet_batch_record(row)` to apply `kinglet_respond` to one tab-separated record. The columns, in order, are `size`, `mode`, `first`, `last`. Numeric vector fields use comma-separated finite numbers or `[]`. The result starts with zero followed by the operation's numeric output. Boolean decisions use 1 and 0. A positive first value gives the one-based index of a malformed field. Status −1 identifies the wrong column count and −2 an empty vector result from the domain operation.

To process a UTF-8 file, run `blyxc native-run vendor/kinglet/batch_cli.blyx -- vendor/kinglet/batch_sample.tsv` from the extracted Nest package. The first line must match `kinglet_batch_header()`. Every following physical line produces its line number, status and any output fields. The command continues past rejected rows, then exits with 0 for success, 1 for row errors, or 2 for an incorrect header or missing file. It reads one file into memory.

The packaged native executable also accepts `kinglet batch FILE.tsv`.

<!-- blyx-window-api -->
## Read named TSV columns

The batch command also accepts a wider table with the required columns in any order. For this operation include `size, mode, first, last`. Extra fields such as a trace identifier are ignored. Missing or repeated required column names reject the header. A row with a different physical field count receives status −1, and subsequent rows still run. Field-specific errors use the original operation's parameter order.

For imports, call `kinglet_bind_columns(header)` once and pass the result to `kinglet_bound_record(binding, row)` from `vendor::kinglet::window`. An empty binding signals an invalid header. Run `blyxc native-run vendor/kinglet/batch_cli.blyx -- vendor/kinglet/window_sample.tsv` to try a reordered export.

## Import UTF-8 spreadsheet exports

The TSV reader now accepts a UTF-8 byte order mark at the start of the header, including spreadsheet exports with reordered columns. Column names and row data retain their original contents.
