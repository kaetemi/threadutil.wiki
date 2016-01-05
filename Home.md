yes, this is totally based on node

TODO

move parallel out to async stuff class

series, for loop, etc

thread pool

atomic lock instead of mutex for eventloop funcs (impl custom atomic lock using stl)

setImmediate -> immediate, etc.

FS

EventLoop *e = new EventLoop();
FS *fs = new FS(e);

FS::File *f = fs->open([]() -> void {
    // callback on eventloop e
});

EventLoop FS::File::elocal; -> event loop for the thread all file ops are done on

