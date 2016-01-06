### From Ron: peritumoral tractography seeding example
1. DICOM
2. extract b0 and use it for tumor segmentation
3. mask module
error in the island removal, fills it all in
baseline image — why not b0? what is standard here?
4. segment tumor
threshold, erode 1x, save island, dilate 2x (3x)
5. assume no fibers through tumor, seeding here allows outside the tumor
6. UKF with mask, tumor seeding region, dwi
7. play with thresholds.