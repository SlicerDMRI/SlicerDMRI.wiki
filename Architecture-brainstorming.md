* Duplicated code. See http://na-mic.org/Mantis/view.php?id=2336
Consolidate enumeration of tensor math and display scalar invariants. Perhaps we need one file to define many scalar invariants, as these will be extended. Also some are not used.

* Display node architecture is complex. Node references have an extra layer. Tractography->Display->Tensor Properties and also Color, etc. Lots of bookkeeping for creation/deletion.

* Check if any hard-coded things inside the Models module and elsewhere for if it is a FiberBundle node. Core "knows about" FiberBundle nodes. Test. Apparently nothing links to FiberBundle classes, just tests strings for equality to node type.

* Implementing hierarchy in Tractography Display "approx 1 month Alex time"

* Currently. tractography goes through the Models Display Manager. To remove this dependency, make a Tractography Display Manager.

* Additional data types need I/O factories as tractography does.

* Consider creating plugins for Subject hierarchy for DWI, DTI, tractography
