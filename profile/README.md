# Open Carrier Data

> **Closed on 2026-12-31.** Open Carrier Data has ended. The data is an archive: nothing is updated or supported, and it should not be shipped in a ROM or an app. Its known faults are in the [README of the database](https://github.com/open-carrier-data/open-carrier-data/blob/main/README.md).

It was a public database of carrier settings for open-source phone systems. It merged
public sources such as AOSP, LineageOS, GNOME's provider list, Apple's carrier
bundles, Google Pixel settings, and Samsung firmware into neutral carrier
profiles, records where every fact came from, and generates the Android files
a ROM can ship.

## Start here

- Database and docs: https://github.com/open-carrier-data/open-carrier-data
- Website: https://open-carrier-data.github.io/
- Use a part of it, or ask something: https://github.com/open-carrier-data/ocd-android/issues
- Current settings from others: https://github.com/LineageOS/android_vendor_apn and https://carrierexplode.com/wiki/datasets
- Latest snapshot index: https://raw.githubusercontent.com/open-carrier-data/open-carrier-data/main/generated/index.json

<!-- status:start (tools/update_profile_status.py rewrites this block) -->
## Status on 2026-11-16

6,411 carrier profiles from 14 source families, from public commit
[`5d283423`](https://github.com/open-carrier-data/open-carrier-data/commit/5d28342309c364dfe81d6531d63f86c31edb7c49).
The oldest source check behind them is from 2026-07-14, and this snapshot
should ship until 2027-01-10. No observation is verified on a phone yet.
<!-- status:end -->

No external user of the data is known.

## License

Software and documentation are Apache-2.0. The project's own rights in the
data are waived under CC0 1.0, subject to upstream terms. See `DATA-LICENSE.md`
in the public repository.
