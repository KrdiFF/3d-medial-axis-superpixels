# 3D reconstruction from silhouettes: superpixels, medial axis, visual hull

MATLAB pipeline that goes from 36 calibrated photos of an object to a
triangulated surface mesh. SLIC superpixels, seed placement, superpixel
merging, silhouette extraction, the 2D medial axis and the visual-hull carving
of a 3D Delaunay tetrahedralisation are written from scratch; MATLAB provides
the Delaunay triangulations and region properties.

![final surface mesh](results/Part_4_maillage_final_surfacique.png)

Team project, image and vision course at ENSEEIHT (2025), by
[Elouan](https://github.com/lbelouan) and Yanis.

## Pipeline

**1. Superpixels (SLIC).** The image is converted to CIE Lab. Seeds are placed
on a regular grid of step `S = sqrt(N_pixels / numSuperpixels)`, then moved to
the lowest Sobel gradient in their 3x3 neighbourhood so that no seed sits on an
edge. SLIC runs a local k-means in (L, a, b, x, y), searching `2S x 2S` around
each centre, with `m` weighting spatial against colour distance. Superpixels
smaller than a fraction of the mean size are merged into a neighbour to
restore connectivity.

**2. Silhouette.** Two binarisations are compared: thresholds on the mean Lab
colour of each superpixel, and a threshold on superpixel compactness
(perimeter² / area). The compactness criterion gives the cleaner mask.

![segmentation](results/Part_2_Segmentation_Binarisation.png)

**3. Medial axis.** The silhouette contour is sampled and triangulated
(Delaunay). The circumcentres of the triangles that fall inside the mask
approximate the medial axis. Their circumscribed circles cover the silhouette,
which is the check used to validate the filtering.

![medial axis](results/Part_3_Axe_median.png)

**4. 3D reconstruction.** 3D points are triangulated by SVD (DLT) from the 2D
tracks of `viff.xy` and the 36 projection matrices. Their 3D Delaunay
tetrahedralisation is then carved: a tetrahedron is kept only if five
barycentres (the centroid and four points biased towards each vertex) project
inside the silhouette in every view. Faces shared by two kept tetrahedra are
interior. Dropping them leaves the surface mesh.

| step                             |  count |
| -------------------------------- | -----: |
| tetrahedra after Delaunay        | 16,678 |
| tetrahedra kept after carving    | 11,078 |
| faces of the kept tetrahedra     | 44,296 |
| surface faces                    |  3,582 |

| before carving | after carving |
| :---: | :---: |
| ![delaunay](results/Part_4_Tetraedrisation.png) | ![carved](results/Part_4_Tedraedrisation_filtre.png) |

Step 4 uses the 36 silhouette masks provided with the assignment
(`data/mask.mat`), not the ones from steps 1–2. The superpixel masks of step 2
have a few holes inside the body, and a hole would carve away tetrahedra that
belong to the object.

## Running it

Requirements: MATLAB with the Image Processing Toolbox (`rgb2lab`).

The 36 input photos are not in the repository. They are the *Dinosaur*
sequence of the Oxford VGG multi-view datasets
(<https://www.robots.ox.ac.uk/~vgg/data/mview/>), which also supplies the
camera matrices and 2D tracks stored in `data/`. Put `viff.000.ppm` …
`viff.035.ppm` in `data/images/`, then from the repository root:

```matlab
run_segmentation_medial_axis   % steps 1-3, on the first view
run_reconstruction_3d          % step 4
```

Main parameters:

| parameter          | role                                   | in the code | range tried |
| ------------------ | -------------------------------------- | ----------: | ----------- |
| `numSuperpixels`   | number of SLIC seeds                   |         200 | 200–400     |
| `m`                | colour vs spatial weight in SLIC       |          12 | 8–12        |
| `max_iterations`   | SLIC iterations                        |         150 | 100–150     |
| `seuil_connexite`  | merge threshold, fraction of mean size |         0.5 | 0.2–0.5     |
| `seuil_compacite`  | threshold on perimeter² / area         |         215 | 150–250     |

The first four are set in `run_segmentation_medial_axis.m`, the last one in
`src/Segmentation_compacite.m`.

## Layout

```text
run_segmentation_medial_axis.m   steps 1-3
run_reconstruction_3d.m          step 4
src/                             SLIC, gradient seeding, connectivity, masks, medial axis
data/                            projection matrices, 2D tracks, reference masks
results/                         figures above
docs/                            report (French) and assignment
```

Function and variable names are in French, as in the original submission. The
pseudo-code of each function is in [the report](docs/Rapport_final.pdf).

## Possible improvements

- Feed the superpixel masks into step 4 after a morphological closing, to make
  the pipeline end-to-end.
- Replace `DelaunayTri`, deprecated in recent MATLAB releases, with
  `delaunayTriangulation`.
- Vectorise the carving loop: all barycentres of all tetrahedra can be projected
  in one matrix product per view.

## License

MIT, see [LICENSE](LICENSE).
