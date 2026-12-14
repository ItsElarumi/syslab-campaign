# URLScan Detailed Result Retrieval Limitations

Date: 2026-12-14
Researcher: Elarumi Research

## Attempted retrievals

The following existing public URLScan result records were requested
through the URLScan result API:

- syslab_hybridanalysis:
  01a261f3-5a9b-7388-b817-7a6053e5d6a7
- syscore_hybridanalysis:
  01a2611a-fc32-73bd-9f81-4c77fe7a20a9
- ip_public_scan:
  01a26361-ab39-748d-a759-b79bb6dfa539

## Results

All three requests returned HTTP 403 Forbidden.

No detailed result JSON files were saved.

## Interpretation

The detailed scan records could not be independently inspected
through this retrieval method.

This does not establish that the records contain no useful evidence,
nor does it establish whether the reported download endpoint served
a malicious file.

The previously collected URLScan search metadata remains separate
evidence and should not be confused with detailed request/response
records.

## Next steps

Use publicly accessible metadata and independent reputation sources.
Do not access suspicious infrastructure directly or download
suspected payloads.
