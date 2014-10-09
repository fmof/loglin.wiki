## Naming Lessons

## Defining Lesson Material
There is a standard file format. Each lesson needs three files:

1. `instructions.html`: what students should expect/try to do in this lesson
2. `observations`: a tab-separated listing of type-level observations, including counts of that type and which features fire
3. `settings:` a tab-separated listing of features and their optimal values

### `instructions.html`
The system injects the instruction HTML directly into the page. Therefore, instructions.html should be a partial HTML page, e.g., the top-level node is typically a `<div>`.

### `observations`
The observations file has five tab-separated columns:

1. a count, 
2. a `(row,column)` position (0-indexed), 
3. a conditioning context in which it appears (may be empty for globally normalized models), 
4. features, and 
5. visualization instructions. 

This file provides a "conditional multinomial" view: each different _type_ of object is listed once, per conditioning context, with an associated count. Positions are given as  pairs (0-indexed). Here are the first two lines from [lessons/1/observations](https://github.com/fmof/loglin/blob/master/lessons/1/observations), which describes a globally normalized model:

    count	position	context	features	visualization
    30	0,0		circle,solid	shape=circle,fill=solid
    15	0,1		circle	shape=circle,fill=striped
    10	1,0		solid	shape=triangle,fill=solid
    5	1,1			shape=triangle,fill=striped


The first line says that 30 instances of a `solid circle` (visualization) should appear in the first row and column (position = `0,0`). Both the `circle` and `solid` features fire. In contrast, the second line says that 15 instances of a `striped circle` should appear to the right of the solid circles (first row, second column; position = `0,1`).

Here the context column is empty; however, there still need to be four tabs per line.

For contrast, here is a sample `observations` file for a conditionally-normalized model (from [lessons/13/observations](https://github.com/fmof/loglin/blob/master/lessons/13/observations)):


    count	position	context	features	visualization
    4	0,0	triangle	solid	shape=triangle,fill=solid
    5	0,1	triangle	striped	shape=triangle,fill=striped
    6	0,2	triangle	hollow	shape=triangle,fill=hollow
    100	0,0	circle	solid	shape=circle,fill=solid
    0	0,0	pentagon	solid	shape=pentagon,fill=solid
    0	0,1	pentagon	striped	shape=pentagon,fill=striped
    0	0,2	pentagon	hollow	shape=pentagon,fill=hollow


### `settings`

```
context feature value
        circle  1.1003734519487993
        solid   0.6932745934710376
```
