## 1. Hake is Make.

`hake <target>` invokes `make <target>`.

At first, Hake will find `Hakefile` for make. If it doesn't exist, `Makefile` can be used.

```console
$ cat Hakefile
run:
    echo 1

$ hake run
1
```

## 2. Name is All You Need.

Hake will do logging everything.
They are associated with a `name` which is an ID for each invoking.

You can pass a name by `--name`, or Hake generates a name automatically.

```console
$ hake --name an_awesome_experiment run

or

$ hake run  # with a auto-generated name.
```

In make, the name can be read as ENV `name`.

```console
run:
    echo $(NAME)
```

## 3. Hyper Parameters

Make can pass parameters

```console
$ cat Makefile
# default values
ALPHA := 1
BETA := 2

run:
    echo $(ALPHA) ${BETA}  # reference

$ make run ALPHA=4
echo 4 2
4 2
```

You can use this also in Hakefile.

## 3.1 Parameter Range

In machine learning, You wanna run experiments with various parameters.
Hake supports you.

### comma is Choice.

```console
$ hake run ALPHA=1,2,3 BETA=4,5
```

This command invokes six experiments (parameters are chosen from Cartesian-product: `(1, 4), (2, 4), (3, 4), (1, 5), (2, 5), (3, 5)`).

### dot-dot is Int-Range.

```console
$ hake run ALPHA=1..3 BETA=4..5
```

`<begin>..<end>` is a closed interval of integers. For example, `1..3` = `1,2,3`.

`<begin>..<second>..<end>` can take skip-width. The skip is the difference `<second>` and `<begin>`.
For example, `1..3..8` = `1,3,5,7` and `0..10..50` is `0,10,20,30,40,50`.

### dot-dot-dot is also Range.

`<begin>...<end>` is an interval `[begin, end]` of float numbers.
Of course, All float numbers of the interval cannot be enumerated (because too large!).
Hake splits it into 10 segments. Then, for example, `0...1` is `0,0.1,0.2 ... 0.9,1`.

If you want specify the step value, `<begin>...<second>...<last>` works.
`0...0.2...1` is `0,0.2,0.4,0.6,0.8,1`.

## 3.2 Parameter Tuning

Since Hake invokes all experiments with ranged parameters by default, the number becomes too large soon.
When your program outputs metric (Accuracy, F1-score, loss...) with proper format, Hake can search good parameters efficiently.

The metric be passed by `--metric`. And if you want to maximize it, put `+` as a prefix. Otherwise, put `-`.

```console
$ hake --metric +acc run  # maximize "acc"

$ hake --metric -loss run  # minimize "loss"
```

## 4. Logging Everything

All standard output in make will be logged and saved as `.hake_log/${name}_${time}.log`

### 4.1 Metric Logging

Metric is special.
Print a JSON in one-line to stdout:

```json
{"metric": "acc", "value": 0.31}
```

Hake detect all `{"metric": ..., "value": ...}`. They are used for parameter tuning or visualize.