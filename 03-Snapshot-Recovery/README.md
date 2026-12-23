# Lab 03 – Snapshot Recovery

## Objective
Demonstrate VM rollback after a simulated accidental file deletion.

## Implementation
1. Created /root/test.txt containing sample data on LINUX-01.
2. Captured a snapshot named Before-Delete with virtual machine memory included.
3. Deleted the file and verified it was absent.
4. Restored the snapshot through the ESXi snapshot manager.

## Validation
The original terminal state was restored and test.txt appeared in the directory again. The restored screenshot also shows the pre-deletion file contents from the saved terminal session.

![Snapshot manager](evidence/snapshot-manager.webp)

![File removed](evidence/file-deleted.webp)

![File restored](evidence/file-restored.webp)

## Business relevance
Snapshots can provide a short-term rollback point during maintenance and testing. This was a live-ISO guest, so the captured memory state was essential. Snapshots are not independent backups; a fresh post-restore content checksum was not performed.
