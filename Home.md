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

Swift Field 25D | Swift Description | Derived Status
----------------|-------------------|---------------
IPRC//CAND |Instruction has been cancelled | Market Cancellation
IPRC//CANP |Pending cancellation | No Change
IPRC//CPRC |A cancellation request from your counterparty for this transaction is pending waiting for your cancellation request | No Change
IPRC//PACK |Acknowledgment of the client instruction | If current status is Sent then Acknowledged else No Change
IPRC//REJT |Instruction has been rejected for further processing | If current status is Sent then Acknowledged else No Change
CPRC//CAND |Cancellation has been completed | Market Cancellation
CPRC//CANP |Cancellation is pending | No Change
CPRC//DEND |Cancellation will not be executed | No Change
CPRC//REJT |Cancellation has been rejected for further processing | No Change
INMH//MACH |Instruction has been matched internally by BP2S | Matched
MTCH//MACH |Instruction has been matched by the CSD | Matched
MTCH//NMAT |Instruction has not been matched | Unmatched
SETT//PENF |Instruction is failing. Settlement at the instructed settlement date is not longer possible | No Change
SETT//PEND |Instruction is pending. Settlement at the instructed settlement date is still possible | No Change
