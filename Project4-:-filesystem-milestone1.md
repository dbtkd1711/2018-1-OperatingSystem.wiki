## 1. Introduction
___
This page describes design overview of xv6's modified file system. Original xv6 has only direct, single indirection index. The goal of this project is to expand the maximum size of a file by implementing double, triple indirect index.

## 2. Prerequisite and Simple Design
___

#### Demanded file size
* To test this project, we have to create file which has 16 MBytes(16*1024*1024) as its size.
* We have to read generated file and verify the data written correctly.
* We have to execute above routines several times.

#### Double indirection
* Using Double indirection, we can cover 128*128*512(=2^23 bytes=8 MBytes) file.
* 128 means the number of indirect block can point to.
* 512 means the block size of xv6.

#### Triple indirection
* Using Triple indirection, we can cover 128*128*128*512(=2^30 bytes=1GBytes) file.
* Because Triple indirection goes through 3 indirect blocks, it can point 128^3 data blocks.

## 3. Implementation
___

#### *fs.h*
```C
#define NDIRECT 10
#define NINDIRECT (BSIZE / sizeof(uint)) // 128
#define NDINDIRECT (NINDIRECT * NINDIRECT) // 128^2
#define NTINDIRECT (NINDIRECT * NINDIRECT * NINDIRECT) // 128^3
#define MAXFILE (NDIRECT + NINDIRECT + NDINDIRECT + NTINDIRECT)

// On-disk inode structure
struct dinode {
  short type;           // File type
  short major;          // Major device number (T_DEV only)
  short minor;          // Minor device number (T_DEV only)
  short nlink;          // Number of links to inode in file system
  uint size;            // Size of file (bytes)
  uint addrs[NDIRECT+3];   // Data block addresses
};
```
* Because inode has limited address array size of 13, NDIRECT should be changed from 12 to 10. 2 for `NDINDIRECT` and `NTINDIRECT`.
* `NDINDIRECT` means total block of double indirect as 128^2.
* `NTINDIRECT` means total block of triple indirect as 128^3.
* `MAXFILE `should increase by adding `NDINDIRECT` and `NTINDIRECT`.
* NDIRECT changed. So, apply it to dinode structure.

#### *file.h*
```C
// in-memory copy of an inode
struct inode {
  uint dev;           // Device number
  uint inum;          // Inode number
  int ref;            // Reference count
  struct sleeplock lock; // protects everything below here
  int valid;          // inode has been read from disk?

  short type;         // copy of disk inode
  short major;
  short minor;
  short nlink;
  uint size;
  uint addrs[NDIRECT+3];
};
```
* Same as dinode, inode structure should be modified.

#### *param.h*
```C
#define FSSIZE       40000  // size of file system in blocks
```
* Modified file system's size of file system in blocks should be larger than 1+ 128 + 128*128.

#### *fs.c*
##### `static uint bmap(struct inode * ip, uint bn);`
bmap function returns the disk block address of the nth block in inode ip. If there is no such block, bmap allocates one by calling `balloc()`. Code block below shows added region that implements double, triple indirection. And figure shows result of specific code line in `bmap()`.
```C
static uint
bmap(struct inode *ip, uint bn)
{
    uint addr, *a;
    struct buf *bp;

    ...

    bn -= NINDIRECT;

    if(bn < NDINDIRECT){
        if((addr = ip->addrs[NDIRECT+1]) == 0)
            ip->addrs[NDIRECT+1] = addr = balloc(ip->dev);

        bp = bread(ip->dev, addr);
        a = (uint*)bp->data;
        if((addr = a[bn/NINDIRECT]) == 0){
            a[bn/NINDIRECT] = addr = balloc(ip->dev);
            log_write(bp);
        }
        brelse(bp);

        bp = bread(ip->dev, addr);
        a = (uint*)bp->data;
        if((addr = a[bn%NINDIRECT]) == 0){
            a[bn%NINDIRECT] = addr = balloc(ip->dev);
            log_write(bp);
        }
        brelse(bp);

        return addr;
    }
    bn -= NDINDIRECT;

    if(bn < NTINDIRECT){
        if((addr = ip->addrs[NDIRECT+2]) == 0)
            ip->addrs[NDIRECT+2] = addr = balloc(ip->dev);

        bp = bread(ip->dev, addr);
        a = (uint*)bp->data;
        if((addr = a[bn/NDINDIRECT]) == 0){
            a[bn/NDINDIRECT] = addr = balloc(ip->dev);
            log_write(bp);
        }
        brelse(bp);

        bp = bread(ip->dev, addr);
        a = (uint*)bp->data;

        if((addr = a[(bn%NDINDIRECT)/NINDIRECT]) == 0){
            a[(bn%NDINDIRECT)/NINDIRECT] = addr = balloc(ip->dev);
            log_write(bp);
        }
        brelse(bp);

        bp = bread(ip->dev, addr);
        a = (uint*)bp->data;

        if((addr = a[(bn%NDINDIRECT)%NINDIRECT]) == 0){
            a[(bn%NDINDIRECT)%NINDIRECT] = addr = balloc(ip->dev);
            log_write(bp);
        }
        brelse(bp);

        return addr;
    }

    panic("bmap: out of range");
}
```
![multilevel_index](/uploads/0be79fa56a8968850fe4c301430e7238/multilevel_index.png)

##### `static void itrunc(struct inode * ip);`
itrunc function truncate inode(discard contents). It is called when the inode has no links to it and has no in-memory reference to it. It returns allocated blocks by calling bfree which frees a disk block. Code block below shows added region that implements deallocating of double, triple indirection. And figure shows result of specific code line in `itrunc()`.
```C
    ...
    if(ip->addrs[NDIRECT+1]){
        bp = bread(ip->dev, ip->addrs[NDIRECT+1]);
        a = (uint*)bp->data;
        for(j=0 ; j<NINDIRECT ; j++){
            if(a[j]){
                bp1 = bread(ip->dev, a[j]);
                a1 = (uint*)bp1->data;
                for(k=0 ; k<NINDIRECT ; k++){
                    if(a1[k])
                        bfree(ip->dev, (uint)a1[k]);
                }
                brelse(bp1);
                bfree(ip->dev, (uint)a[j]);
                a[j] = 0;
            }
        }
        brelse(bp);
        bfree(ip->dev, ip->addrs[NDIRECT+1]);
    }

    if(ip->addrs[NDIRECT+2]){
        bp = bread(ip->dev, ip->addrs[NDIRECT+2]);
        a = (uint*)bp->data;
        for(j=0 ; j<NINDIRECT ; j++){
            if(a[j]){
                bp1 = bread(ip->dev, (uint)a[j]);
                a1 = (uint*)bp1->data;
                for(k=0 ; k<NINDIRECT ; k++){
                    if(a1[k]){
                        bp2 = bread(ip->dev, (uint)a1[k]);
                        a2 = (uint*)bp2->data;
                        for(l=0 ; l<NINDIRECT ; l++){
                            if(a2[l]){
                                bfree(ip->dev, (uint)a2[l]);
                            }
                        }
                        brelse(bp2);
                        bfree(ip->dev, (uint)a1[k]);
                        a1[k] = 0;
                    }
                }
                brelse(bp1);
                bfree(ip->dev, (uint)a[j]);
                a[j] = 0;
            }
        }
        brelse(bp);
        bfree(ip->dev, ip->addrs[NDIRECT+2]);
    }
    ...
```
![itrunc](/uploads/751d9fd65e0dd287a04daf0e5b692d41/itrunc.png)

## 4. Iimitation
___
* This implementation is enough for project's specification. But if we want to make larger size of file, triple indirection may cannot cover that size. If we want to make more multilevel(quadra,...) easily, we can insert for loop to detect what level should be choosed. 

