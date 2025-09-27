# 🐚 Unix Shell Implementation

A complete Unix shell implementation in C featuring pipes, redirections, built-in commands, process management, and advanced command parsing with full POSIX compatibility.

## ✨ Features

- **Complete Shell Functionality**: Full Unix shell with command execution
- **Pipe Implementation**: Multi-level piping with process chaining
- **Redirection Support**: Input/output redirection with file operations
- **Built-in Commands**: cd, setenv, unsetenv, exit, and more
- **Process Management**: Fork, exec, wait with proper signal handling
- **Advanced Parsing**: Complex command parsing with operators
- **Environment Variables**: Full environment management
- **Signal Handling**: Proper signal processing and cleanup

## 🚀 Quick Start

### Prerequisites
- GCC compiler
- Make build system
- Unix-like system (Linux/macOS)

### Installation
```bash
git clone <your-repo-url>
cd unix-shell-implementation
make
```

### Usage
```bash
# Run the shell
./42sh

# Execute commands
$ ls -la
$ cat file.txt | grep "pattern"
$ echo "hello" > output.txt
$ cd /path/to/directory
```

## 🏗️ Architecture

### Core Components
- **Command Parser**: Lexical and syntactic analysis
- **Process Manager**: Fork, exec, wait implementation
- **Pipe System**: Inter-process communication
- **Redirection Handler**: File I/O management
- **Built-in Commands**: Shell-specific functions

### Data Structures
```c
typedef struct Pipe {
    char *str;
    int separ;
    struct Pipe *next;
} Pipe;
```

## 🔧 Built-in Commands

### Environment Management
- **cd**: Change directory with path resolution
- **setenv**: Set environment variables
- **unsetenv**: Remove environment variables
- **env**: Display current environment

### Shell Control
- **exit**: Terminate shell with exit code
- **history**: Command history management
- **alias**: Command aliasing system

### Information
- **pwd**: Print working directory
- **which**: Locate command executables
- **help**: Built-in command help

## 🔗 Pipe Implementation

### Multi-Level Piping
```bash
# Simple pipe
command1 | command2

# Multiple pipes
command1 | command2 | command3 | command4

# Complex combinations
ls -la | grep ".txt" | wc -l
```

### Technical Details
- **Process Chaining**: Sequential process creation
- **File Descriptor Management**: Proper fd handling
- **Buffer Management**: Efficient data flow
- **Error Propagation**: Error handling across pipes

## 📁 Redirection Support

### Input Redirection
```bash
# File input
command < input.txt

# Here document
command << EOF
text content
EOF
```

### Output Redirection
```bash
# Overwrite
command > output.txt

# Append
command >> output.txt

# Error redirection
command 2> error.txt
```

### Combined Redirections
```bash
# Input and output
command < input.txt > output.txt

# All streams
command >& output.txt
```

## 🧵 Process Management

### Process Execution
- **Fork**: Process creation and management
- **Exec**: Program execution with argument passing
- **Wait**: Process synchronization and cleanup
- **Signal Handling**: Proper signal processing

### Process States
- **Foreground**: Blocking process execution
- **Background**: Non-blocking process execution
- **Suspended**: Process pause and resume
- **Terminated**: Clean process cleanup

## 🔍 Command Parsing

### Lexical Analysis
- **Token Recognition**: Command, arguments, operators
- **Operator Detection**: Pipes, redirections, separators
- **Quoting Support**: Single and double quotes
- **Escape Sequences**: Character escaping

### Syntactic Analysis
- **Command Structure**: Parsing command syntax
- **Operator Precedence**: Proper operator handling
- **Error Detection**: Syntax error identification
- **Tree Construction**: Abstract syntax tree

## 🛡️ Error Handling

### Input Validation
- **Syntax Errors**: Invalid command syntax
- **File Errors**: Missing files or permissions
- **Process Errors**: Execution failures
- **Permission Errors**: Access control validation

### Error Recovery
- **Graceful Degradation**: Partial execution recovery
- **Error Messages**: Clear error reporting
- **State Restoration**: Environment state recovery
- **Cleanup**: Resource deallocation

## 📊 Performance Features

### Optimization
- **Command Caching**: Frequent command optimization
- **Path Optimization**: Fast executable location
- **Memory Management**: Efficient resource usage
- **Process Pooling**: Reusable process resources

### Memory Management
- **Dynamic Allocation**: Smart memory allocation
- **Leak Prevention**: Proper resource cleanup
- **Buffer Management**: Efficient buffer handling
- **Garbage Collection**: Automatic cleanup

## 🛠️ Build System

### Compilation
```bash
make          # Build the project
make clean    # Clean build artifacts
make re       # Clean and rebuild
```

### Build Configuration
- **C Standard**: C99 or later
- **POSIX Compliance**: Full POSIX compatibility
- **Optimization**: -O3 for performance
- **Debug Support**: -g for debugging

## 🧪 Testing

### Test Suite
```bash
# Run built-in tests
./tester.sh

# Manual testing
./42sh < test_input.txt

# Performance testing
time ./42sh -c "complex_command"
```

### Test Coverage
- **Command Execution**: Basic command testing
- **Pipe Functionality**: Multi-level pipe testing
- **Redirection**: I/O redirection validation
- **Built-ins**: Built-in command verification
- **Error Handling**: Error condition testing

## 📈 Advanced Features

### Job Control
- **Background Jobs**: Non-blocking execution
- **Job Management**: Job status and control
- **Process Groups**: Process group management
- **Signal Handling**: Proper signal processing

### History Management
- **Command History**: Previous command storage
- **History Navigation**: Up/down arrow support
- **History Search**: Command search functionality
- **Persistent History**: History file storage

## 🔧 Technical Specifications

### System Calls Used
- **fork()**: Process creation
- **exec()**: Program execution
- **wait()**: Process synchronization
- **pipe()**: Inter-process communication
- **dup2()**: File descriptor manipulation
- **signal()**: Signal handling

### Compatibility
- **POSIX Compliant**: Full POSIX shell compatibility
- **Cross-Platform**: Linux and macOS support
- **Standards**: IEEE 1003.1 compliance
- **Extensions**: Additional useful features

## 📚 Use Cases

### Educational Applications
- **System Programming**: Process management concepts
- **Shell Development**: Command interpreter design
- **Unix Internals**: Operating system concepts
- **C Programming**: Advanced C techniques

### Professional Applications
- **System Administration**: Custom shell development
- **Embedded Systems**: Minimal shell implementation
- **Development Tools**: Custom command interfaces
- **Automation**: Script execution environments

---

**Built with ❤️ using C and advanced system programming techniques**
