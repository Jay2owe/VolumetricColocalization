# Volumetric Colocalization

Measure how much of one object lies inside another.

[Run in Fiji](#run-in-fiji) | [Read and save results](#read-and-save-results) | [Worked example](#worked-example) | [Automation](#automation) | [Numerical results and CSV](Analysis.md)

## Install

In Fiji open **Help > Update... > Manage update sites**. Enable the site at `https://sites.imagej.net/VolumetricColocalization/` or add it with **Add unlisted site**. Apply changes and restart Fiji. Check for **Plugins > Volumetric Colocalization**.

## Prepare your data

Open two matching label stacks. Give each object a positive integer ID and use zero for background. Check voxel spacing.

### Practice images

To make three example stacks without downloading data, run the [practice macro](#create-practice-stacks). Use Practice A and Practice B as labels. A two-pixel offset across an eight-pixel width gives 75% overlap in both directions.

## Run in Fiji

1. Open **Plugins > Volumetric Colocalization**.
2. Choose label input and assign A and B.
3. Request both directions, objects, partners and summary. Set the overlap cutoff and run.

## Settings

The source object supplies the denominator. A partner cutoff controls which individual overlaps appear in the detail table.

## Read and save results

In the saved Volumetric Colocalization folder, open Objects for source rows, partner pairs and summaries. Match source and partner IDs to label values. Multi contains combinations across targets. A header-only table has no matching rows.

## Worked example

Put a 2 by 2 square inside a 4 by 4 square on the same slice. A inside B occupies 4/4 or 100%. B inside A occupies 4/16 or 25%.

### Example output

The target moves two pixels across each eight-pixel width. Six of eight columns overlap, giving 75% coverage. All four objects pass the default 30% cutoff, so the passing percentage is 100%.

| Direction | Object Count | Mean Overlap % | Threshold % | Colocalized % |
| --- | --- | --- | --- | --- |
| Source -> Target | 4 | 75 | 30 | 100 |
| Target -> Source | 4 | 75 | 30 | 100 |

[Reproduce this table with the practice script](Analysis.md#worked-example).

## Automation

[Run a self-contained Groovy example and export measurements](Analysis.md).

Open **Plugins > New > Macro** in Fiji. Replace Labels A and Labels B with the open window titles. The two source thresholds are independent. Paste the command and choose **Run**.

```java
run("Volumetric Colocalization",
    "mode=labels image1=[Labels A] image2=[Labels B] " +
    "name1=GFAP name2=Iba1 threshold1=30 threshold2=40 " +
    "bidirectional objects summary partners multi min_overlap_percent=50");
```

### Create practice stacks

Open **Plugins > New > Macro** and run this block separately. It creates two label images and one raw signal. Use the window names in your analysis.

```java
// Run in Fiji with no project required. Creates three new images, leaving existing images alone.
newImage("Practice A", "16-bit black", 64, 64, 5);
a = getImageID();
newImage("Practice B", "16-bit black", 64, 64, 5);
b = getImageID();
newImage("Practice signal", "16-bit black", 64, 64, 5);
signal = getImageID();
for (z=2; z<=4; z++) {
    for (id=1; id<=4; id++) {
        x = 16 + 32*((id-1)%2);
        y = 16 + 32*floor((id-1)/2);
        selectImage(a);
        setSlice(z);
        square(x-4,y-4,id);
        selectImage(b);
        setSlice(z);
        square(x-2,y-4,id);
        selectImage(signal);
        setSlice(z);
        square(x-4,y-4,50*id);
    }
}
ids = newArray(a,b,signal);
for (i=0; i<ids.length; i++) {
    selectImage(ids[i]);
    setSlice(3);
    resetMinAndMax();
}
function square(left,top,value) {
    for (yy=top; yy<top+8; yy++)
        for (xx=left; xx<left+8; xx++)
            setPixel(xx,yy,value);
}
```

## Troubleshooting

If percentages differ when you reverse direction, compare source volumes. For zero overlap check alignment in Z.

## Command reference

- **Plugins > Volumetric Colocalization**
