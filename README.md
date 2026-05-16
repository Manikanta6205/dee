# Project Notes and Resources

This README consolidates the contents of the original text notes into a single, easy-to-read document.

## Quick Hadoop Run Steps (from original notes)

Run the provided script and inspect the MapReduce output:

```sh
wget --no-check-certificate http://raw.githubusercontent.com/arbazahmed07/wc/main/run.sh
chmod +x run.sh
bash run.sh

ls
cd mapreduce
ls
cat WordCount.java

hdfs dfs -ls /output
hdfs dfs -cat /output/part-r-00000
```

## Links & Resources (from original notes)

- https://chatgpt.com/share/6a075254-852c-83e8-84f1-50a25e098387  — note: labelled `ques` in original file
- https://chatgpt.com/share/6a0753d7-a8c0-83e9-a96e-a00caa9c4f31  — note: labelled `viva` in original file

### Download links referenced

- https://www.techspot.com/downloads/downloadnow/189/?evp=f14a48a23bc560f5fbe81b8d83387b41&file=241
- https://downloads.cloudera.com/demo_vm/virtualbox/cloudera-quickstart-vm-5.13.0-0-virtualbox.zip

---

Original note files were consolidated here for clarity and removed from the repository.

If you want these kept instead of deleted, I can restore them or commit copies to a `notes/` folder.
