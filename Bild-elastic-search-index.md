To build the elastic search index you need time and storage on your computer. To index all the data you need to around 7 hours and 16Gb of HD-storage. 

### Index
```bash 
# delete existing index
curl -XDELETE 'http://localhost:9200/crossref'
# init new index
curl -XPUT 'http://localhost:9200/crossref' --data-binary @crossref/mapping.json
# start the indexing process
python crossref/load-data-crossref.py <path to dataset folder>
```

### Check success
To check the success of the indexing process you can watch the number of index document http://localhost:9200/crossref/_count. In total there are around 28956806 documents to index