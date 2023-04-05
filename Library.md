xs grep provides a library for grep-like searches.

# Include to CMake-Project
1. Download xs grep into your projects root directory: `git clone https://github.com/lfreist/xsgrep`
   > If you use git as version control, I recommend including it via git
   modules: `git submodule add https://github.com/lfreist/xsgrep`
2. Copy the following into your projects root `CMakeList.txt`:
   ```cmake
   # CMakeList.txt
   
   # ...
   add_subdirectory(xsgrep)
   include_directories(xsgrep/include)
   # ...
   ```
3. Write your code (I'll provide more details on xs greps API later):
   ```c++
   // main.cpp
   
   #include <xsgrep/grep.h>

   int main() {
       // ...
       Grep grep("Sherlock", "sample.txt");  // search "Sherlock" within "sample.txt"
       auto result = grep.search();
       // ...
   }
   ```
4. Build your project and link xs grep:
   ```cmake
   # CMakeList.txt
   
   # ...
   add_executable(MyProgram main.cpp)
   target_link_libraries(MyProgram PRIVATE libgrep)
   # ...
   ```

# API
## `Grep`
`Grep` is the base object that must be initialized to perform grep-like searches.

### Construction
- `Grep::Grep()`: default constructor
- `Grep::Grep(std::string pattern, std::string file)`: constructor initializing pattern and file
    - `pattern`: The pattern that is searched for
    - `file`: The file that is searched
- `Grep::Grep(Grep::Options options)`: constructor with complete [options](#grepoptions) instance

## `Grep::Options`

## `Grep::Match`
