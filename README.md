# Global Public Data Explorer

SOAS University of London, Department of Economics.

An interactive catalogue of statistical offices, open-data portals, individually researched datasets and data APIs worldwide. You can browse it by country, by type of data and by topic, or search it.

## Repository layout

```
index.html
data/
  Global_Public_Data_Explorer.csv.gz
```

## Publish

In the repository, go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, then select `main` and `/ (root)`. The site opens with the data already loaded.

## Update the data

The data file is set by one line near the end of `index.html`:

```js
const DATA_URL = "data/Global_Public_Data_Explorer.csv.gz";
```

You can update the data in either of two ways:

- **Keep the same name:** replace the file in `data/` with a new file of the same name. No code change is needed.
- **Use a new name or location:** upload the new file and change `DATA_URL` to point at it. Either form works:
  - a relative path, e.g. `data/catalogue_2027.csv.gz`;
  - a full URL, e.g. `https://raw.githubusercontent.com/<user>/<repo>/main/data/catalogue_2027.csv.gz`.

Plain `.csv` and compressed `.csv.gz` files both work. To compress a file, run `gzip -9 -k Global_Public_Data_Explorer.csv`. The file must keep the column names produced by `build_public_data_catalogue.py`.

The page loads only when it is served over the web, by GitHub Pages or a local server such as `python -m http.server`. Browsers do not let a page opened straight from a computer folder read files next to it.

## Change the header text or add a logo

Edit the `SITE` block next to `DATA_URL`. If you add a logo, use the official file supplied by SOAS.

## Attribution

Most portal records come from the Common Data Index dataportals-registry (CC BY 4.0). Dataset licences belong to each publisher.
