
# Test

## Run

For tests go to the `test/` directory and run

Linux/Mac Os:

```
    git clean -xfd .
	cmake .
    git clean -xfd .
	cmake -P ./CMakeLists.txt
```

Windows PowerShell:

```
    git clean -xfd .
	cmake .
    git clean -xfd .
	cmake -P ./CMakeLists.txt
```

then just clean up all intermediate files in `test/` directory by

```
    git clean -xfd .
```