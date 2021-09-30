# Main use cases for Markups module

* Placement of a pre-defined set of landmark fiducial points
* Placement of two set of corresponding landmark points (not pre-defined, just whichever points I feel can be confidently identified on both volumes) for fiducial registration
* Defining a curve (MarkupsCurveNode) along which to resample a volume using curved planar reformats. This curve may be created by VMTK, may be resampled, and may be manually modified or programmatically cropped
* Defining the position and orientation of a rectilinear volume using a MarkupsROINode within which to resample a set of registered image volumes
* Defining a MarkupsPlaneNode to be used as a cut plane in Dynamic Modeler
* Defining a MarkupsROINode as an easily interactive ROI volume which will then be used to convert to a model to convert to a segment to use as a modifier to intersect with another segment (e.g. to keep only the part of the segment which is within the original ROI box)
(add your use case here)
