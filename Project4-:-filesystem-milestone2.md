## 1. Introduction
___
Original xv6 has only write, read system call. So, we can only write or read to/from file through the file's offset. The goal of this project is to implement pwrite, pread system call. Then we can write, read file through the offset we set, not only through the file's offset.

## 2. Design
___

#### `write(int fd, void * addr, int n)`
write system call write data to the file. write system call gets the parameters fd, addr, n. `fd` means the filedescriptor of specific file that user want to write to or read from. `addr` means the address of buffer which contains the data user wants to write. `n` means the size of data user wants to write.
#### `pwrite(int fd, void * addr, int n, int off)`
First 3 parameters are same with write system call. Last parameter `off` means the offset where write occurs.
#### `read(int fd, void * addr, int n)`
read system call read data from the file. Parameters are similar to write system call. But `addr` means the address of buffer which contains the data user wants to read from file. `n` means the size of data user wants to read.
#### `pread(int fd, void * addr, int n, int off)`
First 3 parameters are same with read system call. Last parameter `off` means the offset where read occurs.

`read()` and `write()` call `fileread()` and 'filewrite()'. So, we will add `filepread()` and `filepwrite()`. In those 2 functions, we will read or write from/to the file using given offset.

## 3. Implementation
___

#### *sysfile.c*
```C
int
sys_pread(void)
{
  struct file *f;
  int n, off;
  char *p;

  if(argfd(0, 0, &f) < 0 || argint(2, &n) < 0 || argptr(1, &p, n) < 0 || argint(3, &off) < 0)
    return -1;
  return filepread(f, p, n, off);
}
```

```C
int
sys_pwrite(void)
{
  struct file *f;
  int n, off;
  char *p;

  if(argfd(0, 0, &f) < 0 || argint(2, &n) < 0 || argptr(1, &p, n) < 0 || argint(3, &off) < 0)
    return -1;
  return filepwrite(f, p, n, off);
}
```

* Get additional parameter off, and call `filepread(f, p, n, off)` or `filepwrite(f, p, n, off)`.

#### *file.c*
```C
int
filepread(struct file *f, char *addr, int n, int off)
{
  int r;

  if(f->readable == 0)
    return -1;
  if(f->type == FD_PIPE)
    return piperead(f->pipe, addr, n);
  if(f->type == FD_INODE){
    ilock(f->ip);
    r = readi(f->ip, addr, off, n);
    iunlock(f->ip);
    return r;
  }
  panic("filepread");
}
```
* In `fileread`, readi(f->ip, addr, f->off, n) is called. `f->off` is the offset of the file.
* In `filepread`, readi(f->ip, addr, off, n) is called. `off` is passed by `sys_pread`. Then, It reads the data from designated location.

```C
int
filepwrite(struct file *f, char *addr, int n, int off)
{
    ...

    int max = ((MAXOPBLOCKS-1-1-2) / 2) * 512;
    int i = 0;
    while(i < n){
      int n1 = n - i;
      if(n1 > max)
        n1 = max;

      begin_op();
      ilock(f->ip);
      r = writei(f->ip, addr + i, off, n1);
      iunlock(f->ip);
      end_op();

      if(r < 0)
        break;
      if(r != n1)
        panic("short filewrite");
      i += r;
    }
    return i == n ? n : -1;
  }
  panic("filepwrite");
}
```
* In `filewrite`, writei(f->ip, addr+i, f->off, n1) is called. `f->off` is the offset of the file.
* In `filepwrite`, writei(f->ip, addr+i, off, n) is called. `off` is passed by `sys_pwrite`. Then, It writes the data to designated location.

#### *fs.c*
```C
int
writei(struct inode *ip, char *src, uint off, uint n)
{
  ...

  if(off + n < off)
    return -1;
   
   ...
}
```

* Original writei checked if(off > ip->size || off + n < off), then return -1. It means the parameter off should be smaller than file's current size. But now, we can write anywhere in file regardless of current file's size. So, remove this part in `writei()`