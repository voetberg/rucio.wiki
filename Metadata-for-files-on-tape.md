- Adding more info to the db for each file (each replica?) for the ability to co-locate files on tape. 
- Allow better grouping and faster access for retrieval. 

## Reference Material 
- Initial Proposal  - https://fnal.slack.com/files/UD6EVLD7W/F066TRLR4Q4/screenshot_2023-11-21_at_9.14.15___am.png?origin_team=T0438KPE2&origin_channel=CV6UUPR8B
- Some initial plans done by rucio-core - https://indico.cern.ch/event/1329897/contributions/5604948/attachments/2728359/4742194/231005_CTA_CMS_TAPE_ARCHIVE_METADATA.pdf 

## Requirements 
- When adding data to the system, create an additional field for the bytes of each file and the number of files in the dataset/did (?) 
- Add "archive_priority" field - if archive is backed up, these will get pushed towards the front of the buffer
- Add optional hints (levels of the data tree) - don't need to be used but can for each experiment. Gives info about collocation for FTS. 

## Connections 
- Subclass of `PolicyPackageAlgorithms`
- Works with Transfer, FTS3, and Conveyor
- 

## Workflow Diagram 
![image](https://github.com/voetberg/rucio/assets/27649232/89530959-0fa7-4247-b434-6613e4bca9d1)
![image](https://github.com/voetberg/rucio/assets/27649232/7e1dcf82-5fa8-4241-a4b0-360c064c18a0)

