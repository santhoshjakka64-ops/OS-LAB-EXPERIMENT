# Experiment 1: Linux File and Directory Commands

## Objective
Practice creating, copying, removing, moving, and viewing files and directories in Linux.

## Commands practiced

```sh
mkdir session_1
cd session_1
touch file1.txt file2.txt
ls
echo "Welcome to Linux Lab" > file1.txt
cat file1.txt
cp file1.txt file2.txt
cat file2.txt
rm file2.txt
mkdir santhosh
mv file1.txt santhosh.txt
mv santhosh.txt santhosh/file1.txt
```

The file was then updated and inspected with:

```sh
cat > santhosh/file1.txt <<'EOF'
Welcome to Linux
Operating Systems Lab
Learning Linux Commands
File System Navigation
EOF
cat santhosh/file1.txt
head -n 3 santhosh/file1.txt
tail -n 3 santhosh/file1.txt
more santhosh/file1.txt
more -3 santhosh/file1.txt
```

## Result

`santhosh/file1.txt` contains the four lines shown above. The temporary `file2.txt` was removed during the exercise.
