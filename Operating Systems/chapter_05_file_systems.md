# File Systems

## File System Interface **IMP**

### File Concepts **IMP**

#### File Definition
- **Named collection** of related information
- **Stored on secondary storage** (persistent)
- **Smallest unit** of logical storage
- **Abstraction** provided by operating system

#### File Attributes **IMP**
- **Name**: Human-readable identifier
- **Identifier**: Unique tag (inode number)
- **Type**: File format information
- **Location**: Pointer to device and location
- **Size**: Current file size in bytes
- **Protection**: Access control information
- **Time stamps**: Creation, modification, access times

**Example File Attributes**:
```
File: document.txt
├── Name: document.txt
├── Inode: 12345
├── Type: Text file
├── Size: 2048 bytes
├── Permissions: rw-r--r--
├── Owner: user1
├── Group: staff
├── Created: 2024-01-15 10:30:00
├── Modified: 2024-01-16 14:20:00
└── Accessed: 2024-01-16 15:45:00
```

#### File Operations **IMP**
- **Create**: Allocate space, create directory entry
- **Write**: Add data to file, update file pointer
- **Read**: Retrieve data from file, update file pointer
- **Reposition (Seek)**: Move file pointer to specific location
- **Delete**: Release space, remove directory entry
- **Truncate**: Reset file size to zero, keep attributes

**System Call Examples**:
```c
#include <fcntl.h>
#include <unistd.h>

// Create/Open file
int fd = open("data.txt", O_CREAT | O_RDWR, 0644);

// Write data
write(fd, "Hello World", 11);

// Seek to beginning
lseek(fd, 0, SEEK_SET);

// Read data
char buffer[100];
read(fd, buffer, 11);

// Close file
close(fd);
```

#### File Types **IMP**

**By Content**:
- **Regular files**: Text, binary, executable
- **Directory files**: Contains file names and pointers
- **Special files**: Device files, pipes, sockets

**By Structure**:
- **Sequential files**: Records in order
- **Direct/Random access**: Records accessed by key
- **Indexed files**: Index structure for fast access

**File Type Identification**:
```bash
# Linux file command
$ file document.txt
document.txt: ASCII text

$ file program.exe  
program.exe: PE32 executable (console) Intel 80386

$ file image.jpg
image.jpg: JPEG image data
```

### File Structure **IMP**

#### Internal Structure
- **Byte sequence**: Unstructured stream of bytes
- **Record sequence**: Fixed or variable length records
- **Tree structure**: Hierarchical organization

#### Access Methods **IMP**

**Sequential Access**:
- **Read/write** in order from beginning
- **Tape-like** access pattern
- **Simple** but limited

```c
// Sequential access example
FILE* file = fopen("data.txt", "r");
char ch;
while ((ch = fgetc(file)) != EOF) {
    printf("%c", ch);  // Process each character in order
}
fclose(file);
```

**Direct/Random Access**:
- **Jump to any record** directly
- **Disk-like** access pattern
- **More flexible** but complex

```c
// Direct access example
FILE* file = fopen("records.dat", "rb+");
struct Record record;

// Jump to 5th record
fseek(file, 4 * sizeof(struct Record), SEEK_SET);
fread(&record, sizeof(struct Record), 1, file);

// Modify and write back
record.value = 100;
fseek(file, 4 * sizeof(struct Record), SEEK_SET);
fwrite(&record, sizeof(struct Record), 1, file);

fclose(file);
```

**Indexed Access**:
- **Index structure** points to records
- **Fast search** capabilities
- **Database-like** access

## Directory Structure **IMP**

### Directory Organization **IMP**

#### Single-Level Directory
- **All files** in one directory
- **Simple implementation**
- **Naming conflicts** and **poor organization**

```
Root Directory:
├── file1.txt
├── program.exe
├── data.dat
├── image.jpg
└── document.pdf
```

**Problems**:
- File name conflicts between users
- Difficult to organize large number of files
- No grouping of related files

#### Two-Level Directory **IMP**
- **Separate directory** for each user
- **Solves naming conflicts**
- **Still limited organization**

```
Root Directory:
├── User1/
│   ├── file1.txt
│   ├── program.exe
│   └── data.dat
├── User2/
│   ├── file1.txt  (different from User1's file1.txt)
│   ├── report.pdf
│   └── image.jpg
└── System/
    ├── kernel.sys
    └── drivers/
```

#### Tree-Structured Directory **IMP**
- **Hierarchical organization**
- **Subdirectories** for better organization
- **Absolute and relative paths**

```
Root (/)
├── home/
│   ├── user1/
│   │   ├── documents/
│   │   │   ├── report.txt
│   │   │   └── notes.txt
│   │   └── programs/
│   │       └── hello.c
│   └── user2/
│       └── data/
│           └── database.db
├── usr/
│   ├── bin/
│   │   ├── ls
│   │   └── cat
│   └── lib/
└── etc/
    └── config.conf
```

**Path Examples**:
- **Absolute path**: `/home/user1/documents/report.txt`
- **Relative path**: `documents/report.txt` (from `/home/user1/`)

#### Acyclic Graph Directory **IMP**
- **Shared files** and directories
- **Links** to same file from multiple directories
- **No cycles** allowed

```
Root Directory:
├── user1/
│   ├── project/
│   │   └── shared_data.txt
│   └── backup/ → link to user2/backup/
├── user2/
│   ├── work/
│   │   └── shared_data.txt → link to user1/project/shared_data.txt
│   └── backup/
└── shared/
    └── common.txt
```

**Link Types**:
- **Hard links**: Multiple directory entries point to same inode
- **Soft links (symbolic)**: Directory entry contains path to target

### Directory Implementation **IMP**

#### Linear List **IMP**
- **Simple list** of file names with pointers
- **Sequential search** required
- **Easy implementation** but **poor performance**

```
Directory Entry Structure:
┌─────────────┬──────────┬────────────┐
│ File Name   │ Inode #  │ Attributes │
├─────────────┼──────────┼────────────┤
│ file1.txt   │ 1234     │ ...        │
│ program.exe │ 5678     │ ...        │
│ data.dat    │ 9012     │ ...        │
└─────────────┴──────────┴────────────┘
```

**Operations**:
- **Create file**: Add entry to end of list
- **Delete file**: Remove entry, compact list
- **Search file**: Linear search through list

#### Hash Table **IMP**
- **Hash function** maps file name to bucket
- **Faster search** than linear list
- **Collision handling** required

```
Hash Table Structure:
Hash(filename) → Bucket

Bucket 0: [file1.txt → inode 1234]
Bucket 1: [program.exe → inode 5678] → [data.dat → inode 9012]
Bucket 2: []
Bucket 3: [image.jpg → inode 3456]
...
```

**Hash Function Example**:
```c
int hash_filename(char* filename) {
    int hash = 0;
    for (int i = 0; filename[i]; i++) {
        hash = (hash * 31 + filename[i]) % TABLE_SIZE;
    }
    return hash;
}
```

#### B-Tree **IMP**
- **Balanced tree structure**
- **Logarithmic search time**
- **Efficient for large directories**

```
B-Tree Directory Structure:
                [M, S]
               /   |   \
        [A,F,J]   [P]   [T,X,Z]
       /  |  |  \   |   /  |  |  \
     [A] [F][J] [L][P] [T][X][Z][...]
```

**Advantages**:
- O(log n) search time
- Efficient insertion and deletion
- Good for very large directories

## File System Implementation **IMP**

### File Allocation Methods **IMP**

#### Contiguous Allocation **IMP**
- **Consecutive blocks** allocated to file
- **Simple implementation**
- **External fragmentation** problem

**Directory Entry**:
```
File: data.txt
Start Block: 10
Length: 5 blocks
Blocks used: 10, 11, 12, 13, 14
```

**Advantages**:
- Simple implementation
- Excellent performance for sequential access
- Minimal seek time

**Disadvantages**:
- External fragmentation
- Difficult to grow files
- Need to know file size in advance

**Example**:
```
Disk Blocks:
[0][1][2][3][4][5][6][7][8][9][10][11][12][13][14][15]
 OS  -  -  A  A  -  -  B  B  B   C   C   C   C   C   -

File A: Blocks 3-4 (2 blocks)
File B: Blocks 7-9 (3 blocks)  
File C: Blocks 10-14 (5 blocks)
Free: 0,1,2,5,6,15
```

#### Linked Allocation **IMP**
- **Each block** contains pointer to next block
- **No external fragmentation**
- **Poor random access** performance

**Block Structure**:
```
Block Layout:
┌─────────────────┬──────────────┐
│ Data (508 bytes)│ Next Pointer │
└─────────────────┴──────────────┘
```

**Directory Entry**:
```
File: data.txt
Start Block: 4
End Block: 12
Size: 1500 bytes
```

**File Allocation Table (FAT)**:
```
Block | Next Block
------|----------
  4   |    7
  7   |    2
  2   |    10
  10  |    12
  12  |   EOF
```

**Advantages**:
- No external fragmentation
- Files can grow dynamically
- Simple implementation

**Disadvantages**:
- Poor random access (must follow chain)
- Reliability issues (broken chain)
- Overhead of storing pointers

#### Indexed Allocation **IMP**
- **Index block** contains pointers to data blocks
- **Good random access**
- **No external fragmentation**

**Single-Level Index**:
```
Index Block for file.txt:
┌────┬────┬────┬────┐
│ 4  │ 7  │ 2  │ 10 │  ← Pointers to data blocks
├────┼────┼────┼────┤
│ 12 │ 15 │ 18 │ 20 │
└────┴────┴────┴────┘
```

**Multi-Level Index** (for large files):
```
Inode Structure:
├── Direct pointers (12): Point to data blocks
├── Single indirect: Points to block of pointers
├── Double indirect: Points to block of single indirect blocks
└── Triple indirect: Points to block of double indirect blocks
```

**UNIX Inode Example**:
```
Inode:
├── Direct[0] → Block 100
├── Direct[1] → Block 105
├── ...
├── Direct[11] → Block 200
├── Single Indirect → Block 300
│   ├── Pointer[0] → Block 400
│   ├── Pointer[1] → Block 401
│   └── ...
├── Double Indirect → Block 500
└── Triple Indirect → Block 600
```

**File Size Calculation**:
```
Block size: 4KB
Pointers per block: 1024

Direct blocks: 12 × 4KB = 48KB
Single indirect: 1024 × 4KB = 4MB
Double indirect: 1024 × 1024 × 4KB = 4GB
Triple indirect: 1024 × 1024 × 1024 × 4KB = 4TB

Maximum file size: 48KB + 4MB + 4GB + 4TB ≈ 4TB
```

### Free Space Management **IMP**

#### Bit Vector (Bitmap) **IMP**
- **One bit per block** (0 = free, 1 = allocated)
- **Fast allocation** and deallocation
- **Space efficient** for small disks

**Example**:
```
Disk with 16 blocks:
Bitmap: 1 1 0 1 1 0 0 1 1 1 0 0 0 0 0 1
Block:  0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15

Free blocks: 2, 5, 6, 10, 11, 12, 13, 14
Allocated blocks: 0, 1, 3, 4, 7, 8, 9, 15
```

**Operations**:
```c
// Check if block is free
int is_free(int block_num) {
    return !(bitmap[block_num / 8] & (1 << (block_num % 8)));
}

// Allocate block
void allocate_block(int block_num) {
    bitmap[block_num / 8] |= (1 << (block_num % 8));
}

// Free block
void free_block(int block_num) {
    bitmap[block_num / 8] &= ~(1 << (block_num % 8));
}
```

#### Linked List **IMP**
- **Free blocks** linked together
- **No wasted space** for bitmap
- **Slow allocation** (must traverse list)

**Structure**:
```
Free Block List:
Block 2 → Block 5 → Block 6 → Block 10 → ... → NULL

Each free block contains:
┌─────────────────┬──────────────┐
│ Free space      │ Next Pointer │
└─────────────────┴──────────────┘
```

#### Grouping **IMP**
- **First free block** stores addresses of n other free blocks
- **Last address** points to another block with n addresses
- **Faster than simple linked list**

**Example**:
```
Block 100 (first free block):
├── Address[0] → Block 200
├── Address[1] → Block 205  
├── Address[2] → Block 210
├── ...
├── Address[n-2] → Block 250
└── Address[n-1] → Block 300 (next group)

Block 300:
├── Address[0] → Block 400
├── Address[1] → Block 405
└── ...
```

#### Counting **IMP**
- **Store starting address** and count of consecutive free blocks
- **Efficient** when blocks allocated/freed in groups
- **Compact representation**

**Example**:
```
Free Space Table:
┌───────────┬───────┐
│ Start     │ Count │
├───────────┼───────┤
│ Block 10  │   5   │  (Blocks 10-14 free)
│ Block 20  │   3   │  (Blocks 20-22 free)
│ Block 50  │   8   │  (Blocks 50-57 free)
└───────────┴───────┘
```

## File System Performance and Reliability **IMP**

### Disk Scheduling Algorithms **IMP**

#### FCFS (First-Come, First-Served) **IMP**
- **Process requests** in arrival order
- **Simple** but **poor performance**
- **No optimization** of seek time

**Example**:
```
Request queue: 98, 183, 37, 122, 14, 124, 65, 67
Current head position: 53

Seek sequence: 53 → 98 → 183 → 37 → 122 → 14 → 124 → 65 → 67
Total seek distance: 45+85+146+85+108+110+59+2 = 640 cylinders
```

#### SSTF (Shortest Seek Time First) **IMP**
- **Select request** with minimum seek time
- **Better performance** than FCFS
- **Starvation possible** for distant requests

**Example**:
```
Request queue: 98, 183, 37, 122, 14, 124, 65, 67
Current head position: 53

Seek sequence: 53 → 65 → 67 → 37 → 14 → 98 → 122 → 124 → 183
Total seek distance: 12+2+30+23+84+24+2+59 = 236 cylinders
```

#### SCAN (Elevator Algorithm) **IMP**
- **Move in one direction** until end of disk
- **Service requests** along the way
- **Reverse direction** and repeat

**Example**:
```
Request queue: 98, 183, 37, 122, 14, 124, 65, 67
Current head position: 53, moving toward higher cylinders

Seek sequence: 53 → 65 → 67 → 98 → 122 → 124 → 183 → 37 → 14
Total seek distance: 12+2+31+24+2+59+146+23 = 299 cylinders
```

#### C-SCAN (Circular SCAN) **IMP**
- **Move in one direction** only
- **Jump to beginning** when reaching end
- **More uniform wait times**

**Example**:
```
Request queue: 98, 183, 37, 122, 14, 124, 65, 67
Current head position: 53, moving toward higher cylinders

Seek sequence: 53 → 65 → 67 → 98 → 122 → 124 → 183 → 14 → 37
Total seek distance: 12+2+31+24+2+59+(183-14)+23 = 322 cylinders
```

#### LOOK and C-LOOK **IMP**
- **Similar to SCAN/C-SCAN**
- **Don't go to end** of disk
- **Reverse when no more requests** in direction

### File System Consistency **IMP**

#### Journaling **IMP**
- **Log changes** before applying them
- **Recovery possible** after system crash
- **Metadata journaling** vs **full data journaling**

**Journal Structure**:
```
Journal Entry:
├── Transaction ID
├── Operation type (create, delete, modify)
├── Target inode/block
├── Old data (for rollback)
├── New data
└── Checksum
```

**Recovery Process**:
1. **Scan journal** for incomplete transactions
2. **Replay committed** transactions
3. **Rollback uncommitted** transactions
4. **Mark journal** entries as processed

#### Backup and Recovery **IMP**

**Backup Strategies**:
- **Full backup**: Complete file system copy
- **Incremental backup**: Only changed files since last backup
- **Differential backup**: Changed files since last full backup

**Example Backup Schedule**:
```
Sunday: Full backup
Monday: Incremental (changes since Sunday)
Tuesday: Incremental (changes since Monday)
Wednesday: Incremental (changes since Tuesday)
Thursday: Incremental (changes since Wednesday)
Friday: Incremental (changes since Thursday)
Saturday: Incremental (changes since Friday)
```

#### RAID Systems **IMP**

**RAID 0 (Striping)**:
- **Data striped** across multiple disks
- **No redundancy**
- **High performance**, **no fault tolerance**

**RAID 1 (Mirroring)**:
- **Data duplicated** on two disks
- **100% redundancy**
- **Fault tolerant**, **expensive**

**RAID 5 (Striping with Parity)**:
- **Data and parity** striped across disks
- **Can survive one disk failure**
- **Good balance** of performance and redundancy

**RAID 6 (Double Parity)**:
- **Two parity blocks** per stripe
- **Can survive two disk failures**
- **Higher redundancy** than RAID 5

## Key Interview Points **IMP**

### File System Types **IMP**
- **FAT32**: Simple, compatible, 4GB file limit
- **NTFS**: Advanced features, journaling, large files
- **ext4**: Linux standard, journaling, extents
- **ZFS**: Copy-on-write, snapshots, compression

### Inode Structure **IMP**
- **Metadata storage** for files
- **Direct and indirect pointers**
- **File size limitations**
- **Hard link counting**

### File System Mounting **IMP**
- **Attach file system** to directory tree
- **Mount point** becomes root of mounted file system
- **Unmounting** before removal

### Common Interview Questions **IMP**
- File allocation methods comparison
- Directory implementation strategies
- Disk scheduling algorithm analysis
- RAID levels and their trade-offs
- Journaling benefits and overhead
- File system consistency mechanisms
- Inode structure and file size limits
- Hard links vs soft links differences