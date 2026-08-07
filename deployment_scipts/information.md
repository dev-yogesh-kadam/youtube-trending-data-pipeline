Bronze Bucket Name - youtube-bronze-layer-data-pipeline-ap-south01
Silver Bucket Name - youtube-silver-layer-data-pipeline-ap-south01
Gold Bucket Name - youtube-gold-layer-data-pipeline-ap-south01

Scripts Bucket - youtube-data-pipeline-scripts-ap-south01

SNS topic- arn:aws:sns:ap-south-1:728393074108:yt-data-pipeline-sns


Glue DB gold- yt-data-pipeline-gold

Glue DB silver- yt-data-pipeline-silver

Glue DB bronze- yt-data-pipeline-bronze

--bronze_database  yt-data-pipeline-bronze
--bronze_table  raw_statistics
--silver_bucket  youtube-silver-layer-data-pipeline-ap-south01
--silver_database  yt-data-pipeline-silver
--silver_table  clean_statistics




--silver_database  yt-data-pipeline-silver
--gold_bucket   youtube-gold-layer-data-pipeline-ap-south01
--gold_database    yt-data-pipeline-gold