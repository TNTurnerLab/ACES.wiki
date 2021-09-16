
**<span style="text-decoration:underline;"><a name="RETRIEVING-VGP-AND-ENSEMBL-FILES"><h3>RETRIEVING VGP AND ENSEMBL FILES</h3></a></span>**

To download the genome database files, you can either use the Google Cloud SDK utilities or through our Globus endpoint link.  If you are going to use the Google SDK, you must have a GCP billing account linked to your Google account.  To download the Google Cloud SDK, follow [the instructions here](https://cloud.google.com/sdk/docs/install).  

The link to our Google bucket is gs://aces_databases.

To download the full dataset, use the following command (assuming gsutil is in your $PATH):
```
gsutil cp -r gs://aces_databases/genomes_db ./
```

To download the example Kvon et al. dataset, use the following command:
```
gsutil cp -r gs://aces_databases/Kvon_et_al_Genomes_db ./
```
The Globus endpoint is here:
https://app.globus.org/file-manager?origin_id=97668938-bcc8-11eb-9d92-5f1f6f07872f&origin_path=%2F






