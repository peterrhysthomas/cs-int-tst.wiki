# Testing Kata

This wiki contains a simple case study of a settlement system detailed below. Your exercise is to perform the following

* Understand the functionality being described and write some example tests which would test this functionality
* Review and comment on the coverage that these tests provide
* Think and comment on how these test would be performed - manually or automated?
* Think about the other types of testing which may be required for this solution


# Settlement Status Processing

![Settlements Diagram](https://raw.githubusercontent.com/wiki/peterrhysthomas/cs-int-tst/settlements.tiff)


# Analysis Document

The settlement status is returned in a Swift message MT548.  This message contains a field 25D which will be mapped to a standard set of settlement status values. In the future, other status codes from other sources will also map to these standard values.

### Standard Settlement Matching Status Values & Meanings
Status | Description
-------|------------
Sent|Default value when instruction has been sent but no Swift MT548 has been received
Acknowledged|An acknowledged status is received, this indicates that the instruction has been received by the receiver
Unmatched| The settlement instruction has no matching counterparty instruction
Matched| The settlement instruction has a matching counterparty instruction
Market Cancellation | The settlement instruction has been fully cancelled 


### Swift 25D Mappings

Swift Field 25D |  Derived Status
----------------|---------------
IPRC//CAND | Market Cancellation
IPRC//CANP | No Change
IPRC//CPRC | No Change
IPRC//PACK | If current status is Sent then Acknowledged else No Change
IPRC//REJT | If current status is Sent then Acknowledged else No Change
CPRC//CAND | Market Cancellation
CPRC//CANP | No Change
CPRC//DEND | No Change
CPRC//REJT | No Change
INMH//MACH | Matched
MTCH//MACH | Matched
MTCH//NMAT |Unmatched
SETT//PENF | No Change
SETT//PEND | No Change
