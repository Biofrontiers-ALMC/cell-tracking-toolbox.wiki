This page lists the types of calculations available.

[[_TOC_]]

## Euclidean

The ``Euclidean`` option calculates the straight-line difference between two points (e.g. between two centroid positions).

The formula used is:

```math
s(\mathbf{a},\mathbf{b}) = \sqrt{\sum^N_{n=1}(a_n - b_n)^2}
```

In MATLAB, this function is written as:

```matlab
score = sqrt(sum((a - b).^2,2));
```

where ``a`` and ``b`` are 1xN vectors.

### Usage examples

Use this score calculation when linking particles by distance.

## Ratio of intersecting pixels over total area

![](/images/score_pxintersect.png)

The ``pxintersect`` options calculates the ratio of the number of intersecting pixels over the total number of pixels between two objects.

The mathematical expression for this operation is:

```math
s(A,B) = \frac{|A \cap B|}{|A| + |B|}
```

where $\cap$ refers to the set intersection and $|$ refers to the number of pixels.

The MATLAB expression for this operation is:

```matlab
score = 1/(nnz(intersect(input1,input2))/nnz(union(input1,input2)));
```

### Usage examples

Use this score calculation when linking objects by overlapping region. The objects must have values similar to the indices corresponding to pixels of a mask.

## Ratio of intersecting pixels over unique area

![](/images/score_pxintersectunique.png)

```math
s(A,B) = \frac{|A \cap B|}{|A| + |B|}
```

The ``pxintersectunique`` options calculates the ratio of the number of intersecting pixels over the total number of pixels in the union of the two objects. This calculation does not calculate the overlapping region twice in the denominator of the ratio.

The mathematical expression for this operation is:

```math
s(A,B) = \frac{|A \cap B|}{|A \cup B|}
```

The MATLAB expression for this operation is:

```matlab
score = 1/(sum(ismember(input1,input2)) / numel(unique([input1,input2])));
```

where $\cap$ refers to the set intersection and $\cup$ refers to the set union operators respectively, while $|$ refers to the number of pixels.

### Usage examples

Use this score calculation when linking objects by overlapping region. The objects must have values similar to the indices corresponding to pixels of a mask.
