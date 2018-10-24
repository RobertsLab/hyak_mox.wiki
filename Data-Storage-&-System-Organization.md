### Hyak (mox) Storage Locations & Capacities
#### 1. User-specific storage
- Storage allocation: 10GB (or 250,000 files)
- Located on your login node (e.g. ```/usr/lusers/UWnetID```)
- To see space and file utilization: `mmlsquota gscratch:home --block-size G`
- For personal data, scripts, and other small files, or files you don't want potentially changed by others.
#### 2. Group-specific storage
- Storage allocation: 5500GB (or 2,475,000 files)
- Located: ```/gscratch/srlab/```
- Shared by all srlab members
- To see space and file utilization: `mmlsquota -j srlab gscratch --block-size G`
#### 3. Temporary storage
- Storage allocation: 200TB (or 200,000,000 files).
- Located: ```/gscratch/scrubbed/```
- Shared by all Hyak (mox) users.
- Files are automatically deleted 30 days after creation.
- To see space and file utilization: `mmlsquota -j scrubbed gscratch --block-size G`

---
### Suggest User Organization
You cshou
