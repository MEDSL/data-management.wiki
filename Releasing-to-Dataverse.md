Release precinct-level datasets to [Dataverse](https://dataverse.harvard.edu/dataverse/medsl) with the following steps. 

0. Your local [precinct-returns](https://github.com/MEDSL/precinct-returns) repo should contain release-ready datasets, represented by a commit pushed to GitHub and tagged as a release. If not, first run `release.py`, commit the result, tag it as a release, and push to GitHub.

1. Log in to the [MEDSL Dataverse](https://dataverse.harvard.edu/dataverse/medsl) using Touchstone credentials.

2. From one of the five child dataverses (e.g., [`medsl_senate`](https://dataverse.harvard.edu/dataverse/medsl_senate)), open the latest published precinct-level dataset.

3. Delete the existing files. This will create a draft version of the dataset without any files.

4. Upload the ZIP file from the `precinct-returns` repo that corresponds with the dataset, e.g., `2016-precinct-senate/2016-precinct-senate.zip`. Save the result.

5. Dataverse will unzip the archive and "ingest" the tabular files. This can take some time. When complete, the "Ingest in progress..." message will disappear and the files will be editable.

6. Add appropriate tags: `Data` for the main data file (e.g., `2016-precinct-senate.csv`) and `Documentation` for all the others.

7. Confirm the file inventory.

8. Publish.

Repeat steps 2-8 for each of the precinct-level datasets and corresponding child dataverses.