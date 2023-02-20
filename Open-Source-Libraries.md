These are libraries I have developed for the engine that have been open-sourced. I expect the APIs of these libraries to be stable and think they can be useful to other people.

# ThreadPool
https://github.com/WindowsVista42/ThreadPool

## Features
- Thread pool for sending work to multiple threads
- Performant
- Simple API

## Code Example
The entire API is just a few functions. For brevity, I am showing them here without documentation.

```c++
using VoidFunctionPtr = void (*)();
struct ThreadPool;

ThreadPool* create_thread_pool(int thread_count, int queue_size = 1024);
void destroy_thread_pool(ThreadPool* thread_pool);

void thread_pool_push(ThreadPool* thread_pool, VoidFunctionPtr work_function_ptr);
bool thread_pool_is_finished(ThreadPool* thread_pool);
void thread_pool_start(ThreadPool* thread_pool);
void thread_pool_join(ThreadPool* thread_pool);
int thread_pool_thread_count(ThreadPool* thread_pool);
```

# QuarkPackage
https://github.com/WindowsVista42/QuarkPackage

## Features
- Package format for read-only data
- Performant
- Simple API

**Note:** The library currently doesn't support compression, but will in the future.

## Code Example
Reading and writing a package is only a couple of lines of code.
```c++
  PackageFlags flags = {};
  flags.compression_mode = CompressionMode::None;
  PackageInfo package_info = create_package_info(flags, 1024 * 1024); // 1 MB

  uint64_t apple_data = 5;
  add_package_entry_from_memory(&package_info, "apple", 8, &apple_data);
  save_package(&package_info, "my_package.package"); // save package to disk

  Package package;
  load_package(&package, "my_package.package"); // load package from disk
  uint64_t loaded_apple_data = *(uint64_t*)get_package_entry(package, "apple");

  printf("%d\n", loaded_apple_data); // prints 5
```