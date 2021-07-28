# FAT32
```c++
#include <iostream>
#include <fstream>
#include <vector>
#include <string>

#include <openfsl/openfsl.h>
#include <openfsl/fat32/fs_fat32.h>

// Disk I/O abstraction layer
int openDisk();
int readDisk(openFSL::DiskDevice* dd, uint8_t* dest, size_t lba, size_t size);
int writeDisk(openFSL::DiskDevice* dd, uint8_t* src, size_t lba, size_t size);
int closeDisk();

fstream imageFile;

int main(int argc, char** argv) {
    DiskDevice* dd = new DiskDevice(); // Block I/O device class initialization
    openFSL::DiskDevice::DiskParameter parameter;
    parameter.sectorPerTrack = 63;
    parameter.headPerCylinder = 16;
    dd->setDiskParameter(parameter);
    dd->read = readDisk; // bind readDisk function to class
    dd->write = writeDisk; // bind writeDisk function to class
    dd->open = openDisk; // bind openDisk function to class
    dd->close = closeDisk; // bind openDisk function to class
    
    dd->initialize();
    
    // FAT32 class initialization__________ 
    openFSL::FS_FAT32* fat32 = new openFSL::FS_FAT32(dd, "\\/", "::");
    /*                                               ^   ^      ^
                      Disk device class to use in fat32  |      Root directory keyword
                                                         Path separator, ('\\' and '/') */
    
    // FAT32 change directory______________ 
    fat32->chdir("directory1");
    /*           ^
                 Path to go */

    // FAT32 list directory________________
    std::vector<openFSL::FS_FAT32::FileInfo> buf; // buffer to store list
    fat32->listDir(&buf, (openFSL::FS_FAT32::FileAttribute)(openFSL::FS_FAT32::FileAttribute::Directory | openFSL::FS_FAT32::FileAttribute::Archive), 
    ".."); /*      ^     ^ 
    ^              |     List filter (All files with a certain bit set)
    Path to list   List buffer                                          */
    
    delete fat32;
    return 0;
}

int openDisk()
{
    imageFile.open("fat32image.img", ios::in | ios::out | ios::binary);
    return 0;
}

int closeDisk()
{
    imageFile.close();
    return 0;
}

int readDisk(DiskDevice* dd, uint8_t* dest, size_t lba, size_t size)
{
    imageFile.seekg(lba * dd->getBytespersector(), ios::beg);
    if (imageFile.read((char*)dest, size * dd->getBytespersector()).fail())
        return 1;
        
    return imageFile.tellg() == -1 ? 1 : 0;
}

int writeDisk(DiskDevice* dd, uint8_t* src, size_t lba, size_t size)
{
    imageFile.seekp(lba * dd->getBytespersector(), ios::beg);
    if (imageFile.write((char*)src, size * dd->getBytespersector()).fail())
        return 1;
    imageFile.flush();
        
    return imageFile.tellp() == -1 ? 1 : 0;
}
```