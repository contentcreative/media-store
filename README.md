# media-store

Public media host for GantryTech content pipelines (Bedlam, Read Receipts, YouTube).
Each workflow commits its finished video under media/<workflow>/<id>.mp4 and uses the
raw/jsDelivr URL as the media link for Metricool. A weekly job prunes files older than
14 days. Do not store anything sensitive here: this repo is public.
