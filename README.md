# CYCW AWOS relay

Unofficial. For a quick look only, **not for flight planning or operations**.

This repository reads the public weather page for Chilliwack Airport (CYCW), British Columbia, about every 15 minutes, and saves the readings in a simple format. It feeds a personal phone widget and keeps an archive for historical reference.

This project is not affiliated with or endorsed by Chilliwack Airport or Mesotech International. For live conditions, see [cycw.awos.live](https://cycw.awos.live/home).

## Where the readings are

Readings are saved on the [`data` branch](../../tree/data), which is created by the first successful run.

| File | What it holds |
| --- | --- |
| `cycw.json` | The latest reading and the past day's reports |
| `history/YYYY-MM.csv` | All saved readings for one month, which opens in Excel |
| `history/index.json` | The list of available months |

- All times are UTC.
- Readings can be late or missing. Always check the observation time.
- Flight categories in the history are calculated by the script from ceiling and visibility, using US definitions.

## Problems and suggestions

Please open an issue. Pull requests are not accepted.

## License

The [MIT License](LICENSE) covers the code only. Weather readings come from the Chilliwack Airport AWOS and belong to their respective owners.
