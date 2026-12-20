# nucleus-cdk

The Cell Development Kit (CDK) for the Nucleus platform: Python functions for designing and analyzing synthetic cell experiments. It covers experiment design and liquid-handling calculations, platemaps, and analysis of plate-reader and microscopy data.

```bash
pip install nucleus-cdk
```

The package is in alpha and requires Python 3.12 or later.

## What is in this repository

| Path | What it is |
|---|---|
| [`cdk/`](cdk) | The `nucleus-cdk` Python package. Start with the [package README](cdk/README.md) and the [discovery plate pipeline guide](cdk/docs/discovery_plate_pipeline.md) |
| [`components/`](components) | DNA constructs for building synthetic cells, as GenBank files: PURE genes, promoters, reporters, modules, and MoClo parts |
| [`dna-distribution/`](dna-distribution) | Versioned snapshots of the Nucleus DNA distribution |

The DNA in `components/` and `dna-distribution/` will move to the Nucleus DNA collection. The CDK reads these files for its tests and examples, and will fetch them from there at a pinned version.

## Documentation

Guides and protocols are at [docs.nucleus.engineering](https://docs.nucleus.engineering).

## Contributing

See [how to contribute](https://docs.nucleus.engineering/start/contribute). Development setup for the package is in the [package README](cdk/README.md).

## License

The code in this repository is MIT licensed; see [`LICENSE.md`](LICENSE.md). Nucleus content is licensed by type, and the [license page](https://docs.nucleus.engineering/about/license) is the source of truth.

Nucleus is an open platform for synthetic cell engineering, stewarded by [b.next](https://bnext.bio).
