# Volumetric Colocalization | Measure overlap in both directions

[Use the Fiji interface](FIJI.md) | [Arguments](#arguments) | [Result object](#result-object) | [Worked example](#worked-example) | [Export CSV](#export-csv)

## Quick example

[Install the plugin](FIJI.md#install). [Download Practice.groovy](https://raw.githubusercontent.com/Jay2owe/VolumetricColocalization/main/demo/Practice.groovy) with **Save link as**. Open the file in the Fiji Script Editor, select **Language > Groovy** and click **Run**. The script creates its own input and prints the row count and first row. It requires no plots.

The script defines `analyze(a, b)`. To change settings, edit its opening lines. This is the complete wrapper around the plugin call.

```groovy
def analyze(a, b) {
    def result = volcoloc.VolColoc.run(a, b)
    def table = result.getSummaryTable()
    return [result: result, table: table]
}
```

## Arguments

These are the settings used in this example. Optional alternatives are marked separately.

| Input or setting | Meaning |
| --- | --- |
| `a, b` | Two aligned label stacks with identical dimensions. Zero is background. Use a distinct positive integer per object. |
| `VolColoc.run(a, b)` | Run the standard pair comparison. Check the cutoff column in the summary before comparing datasets. |

## Result object

`run.table` is an ImageJ ResultsTable ready for export. It has **2 rows** in this run. `run.result` holds the plugin output, including details outside the table. The following names apply to `r = run.result` unless stated otherwise. Optional outputs may be empty or unavailable.

| Member | Meaning |
| --- | --- |
| `getSummaryTable()` | One row per direction. Mean overlap is the average fraction covered. The colocalized percentage counts objects passing the threshold. |
| `getDirectionResults()` | Directed comparisons. Pass one entry to getPerObjectTable(direction) or getPartnerDetailTable(direction) for object and partner rows. |
| `getOverlapResult()` | Underlying overlap measurements. |
| `getParameters(), getChannelNames()` | Settings and image identities. |
| `getMultiChannelResults(), getMultiPerObjectTable(multi), getMultiSummaryTable()` | Joint comparisons when enabled. |
| `getBoundingBoxDirectionResults(), getBoundingBoxTable(direction), getBoundingBoxSummaryTable()` | Optional bounding box comparisons. |

## Accessing results

Insert these lines immediately after `def run = analyze(a, b)` in [the script](../demo/Practice.groovy). Row indices start at zero. Use the exact column heading, including spaces and units.

```groovy
def r = run.result
def direction = r.getDirectionResults()[0]
println r.getPerObjectTable(direction).getRowAsString(0)
println run.table.getHeadings()
if (run.table.size()) {
    println run.table.getValue("Object Count", 0)
}
```

## Worked example

The target moves two pixels across each eight-pixel width. Six of eight columns overlap, giving 75% coverage. All four objects pass the default 30% cutoff, so the passing percentage is 100%.

Selected columns from the practice CSV. For longer tables the first two rows and last row are shown.

| Direction | Object Count | Mean Overlap % | Threshold % | Colocalized % |
| --- | --- | --- | --- | --- |
| Source -> Target | 4 | 75 | 30 | 100 |
| Target -> Source | 4 | 75 | 30 | 100 |

To inspect all rows, uncomment `table.show("Measurements")` in the script.

## Export CSV

Insert this after the analysis call. The temporary filename prevents overwriting earlier results. The printed path identifies the saved file.

```groovy
def csv = File.createTempFile("measurements-", ".csv", new File(System.getProperty("user.home")))
run.table.saveAs(csv.path)
println csv.path
```

## Use your own data

Save the downloaded script in your home folder. In a **new** Groovy script, load its method without running the practice input. Replace the example paths or window titles with your own.

```groovy
def script = new GroovyShell(this.class.classLoader).parse(new File(System.getProperty("user.home"), "Practice.groovy"))
def a = ij.WindowManager.getImage("Source")
def b = ij.WindowManager.getImage("Target")
def run = script.analyze(a, b)
def r = run.result
println run.table.size()
```

## Troubleshooting

If the two percentages disagree, compare the cutoff with individual overlap fractions. They measure different properties.
