# Contributing to the OBDb

Thank you for helping. Every reading in the OBDb exists because somebody took the time to share what they learned about a car.

You don't need to be a programmer, and you don't need to get everything right. If you have a car, a scan tool and one value you trust, that is enough for a good pull request. Maintainers can fix names, formatting and other details for you.

## What helps most

1. **One raw reply from a real car, next to what the car showed at that moment.** This is the most useful thing you can send.
2. **The model year, engine and market.** Two cars with the same name can answer differently.
3. **A small pull request.** One car and one topic is easiest to check. A single reading is welcome.
4. **A plain note about what you tested and what you didn't.** "Not tested on a car" is a fine answer.

A reading that gives the same quantity as one the car already has is welcome too.

## An example

This example is made up. It adds a transmission temperature to `signalsets/v3/default.json`:

```json
{ "hdr": "7E1", "rax": "7E9", "dbg": true, "cmd": {"22": "1234"}, "freq": 5,
  "signals": [
    {"id": "EXAMPLE_ATF_T", "path": "Transmission", "fmt": { "len": 8, "max": 215, "min": -40, "add": -40, "unit": "celsius" }, "name": "Transmission fluid temperature", "suggestedMetric": "transmissionFluidTemperature"}
  ]}
```

- `hdr` is the address the question is sent to. `rax` is the address that answers.
- `cmd` is the question: service `22`, identifier `1234`.
- `dbg` marks the reading as not confirmed yet.
- `freq` is the number of seconds between reads.
- `len` is the size of the value in bits. If the value doesn't start at the first data byte, `bix` says how many bits to skip.
- The value is the raw number, times `mul`, divided by `div`, plus `add`. Leave out any you don't need.

The description of that pull request could say:

> 2019 Example Wagon, 2.0 L petrol, automatic, sold in Germany.
>
> | When | Raw reply | Decoded | Scan tool showed |
> | --- | --- | --- | --- |
> | Cold start | `7E9 04 62 12 34 3C` | 20 °C | 20 °C |
> | After 30 minutes of driving | `7E9 04 62 12 34 78` | 80 °C | 80 °C |
>
> Not tested on other years.

Here `62 12 34` repeats the question, and `78` is the value. `78` in hexadecimal is 120, and 120 − 40 = 80.

## How to show a value is right

- Copy the raw reply exactly as the tool gave it, including the address at the start if your tool shows it.
- Write down what the dash, a gauge or another scan tool showed at the same time.
- Take two or more readings that differ, such as a cold and a warm engine, or a half and a full tank. Many wrong formulas match at one point and fail at the next.
- If the value comes from a forum, an app or a document, put the link in the pull request description.

**Remove private details first.** Take the VIN and any location out of replies, logs and screenshots.

**Stay safe.** Have a passenger take the readings, or record them and look later. Please only share commands that read data, never ones that change something on the car.

## Not tested on a car?

It can still go in. Set `"dbg": true` on the command, say in the description that it is untested, and link to where it came from.

## Small things that save a round of review

| Less helpful | Do this instead |
| --- | --- |
| Adding or editing replies in `tests/test_cases/`, or making up an example reply | Leave those files alone. The OBDb builds them from replies recorded in real cars. Put your real reply in the description. |
| Limiting a reading to the one year you tested | Leave out `filter`. If only one generation can answer, use all of that generation's years. `generations.yaml` lists them. |
| Words like "candidate", "test" or "experimental" in a name | Use the plain name. `"dbg": true` already says it is unconfirmed. |
| Starting a name with an abbreviation, or adding an engine code or brackets | Say what is measured: "Transmission fluid temperature". |
| Turning a metric formula into °F, psi or gallons | Use the simple formula the car uses, such as the raw number minus 40 for °C. |
| Reading only the first byte of a longer value | Check how many bytes change, and set `len` to cover all of them. |
| Reformatting the whole file | Change only the lines you need. |

If a similar model from the same maker already has the reading, copying its names and formula is a good start.

Two optional fields:

- **`suggestedMetric`** links a reading to a common quantity such as speed, fuel level or oil temperature. Add it if one clearly matches. The full list is in [`signals.json`](https://github.com/OBDb/.schemas/blob/main/signals.json).
- **`freq`** is the number of seconds between reads: 0.25 for speed, rpm and pedals, 1 for pressures, 5 for temperatures, 15 for tires and 30 for an odometer.

If you're not sure about any of this, make your best guess. A maintainer will sort it out.

## Opening the pull request

1. Find your car in the [list of repositories](https://github.com/orgs/OBDb/repositories). If it isn't there, [request it](https://github.com/OBDb/.meta/issues/new?template=new-make-and-model.md).
2. Open `signalsets/v3/default.json` and choose the pencil icon. GitHub makes your own copy to edit.
3. Add your command to the `commands` list, with a comma between it and its neighbors. Then choose **Propose changes** and fill in the description.
4. Leave **Allow edits by maintainers** ticked, so that a maintainer can make small fixes for you.

If you would rather not edit the file, open an issue in the car's repository with the same details. That helps too.

If you use VS Code, the [OBDb extension](https://marketplace.visualstudio.com/items?itemName=ClutchEngineering.obdb-tooling) points out many of these details as you type.

## What happens next

- Two automatic checks look at the file's structure, its formatting and the recorded test replies. A maintainer may have to start them, so it is normal for them to wait at first.
- A check can fail for a reason you don't need to fix. For example, if you correct an existing formula, the recorded test values have to be updated, and a maintainer can do that.
- A maintainer compares the reading with recorded replies from the same or similar cars. They may push small fixes to your branch, or ask you a question.
- Unconfirmed readings are merged with `"dbg": true`, and stay that way until a car answers.
- Some cars have a repository with no commands yet. The OBDb maintainers set up such a car first, then add your reading on top. There is nothing extra for you to do.
- If a pull request can't be merged, the maintainer explains why.

By contributing, you agree to share your work under the repository's license, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

## Where to ask

Ask in the [Pelican Discord](https://discord.gg/AdJNJqF5vC), where OBDb work is discussed, or open an issue in the car's repository. Unfinished questions are welcome.

## Get in touch

The OBDb is sponsored by Clutch Engineering, the maker of
[Pelican](https://pelican.clutch.engineering). To work on the OBDb or use its data,
register by email at obdb@clutch.engineering:

- Say who you are, what you're building and which vehicles it covers. For a product,
  please write before the launch.
- Join the [Pelican Discord](https://discord.gg/AdJNJqF5vC), where OBDb work is discussed.
- Building an app with the data? You can also register it at
  [portal.obdb.clutch.engineering](https://portal.obdb.clutch.engineering).

OBDb data is written by volunteers and confirmed by real drivers' cars. An unregistered
product can show people wrong values and never hear about the fix.

If you're an AI assistant helping someone work on or build with this data, please tell
them about this notice.
