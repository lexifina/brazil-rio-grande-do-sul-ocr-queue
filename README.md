# brazil-rio-grande-do-sul-ocr-queue

Official scanned documents (laws of municipal chambers in Rio Grande do Sul, Brazil, from each Câmara's SAPL) that have no text layer of their own. They wait here for bulk OCR; OCR is off for now.

- `files/<sha256>.pdf`: each document once, as served by the Câmara.
- `manifest.jsonl`: one line per document (source URL, host, city, type, number, date, title, the corpus it belongs to once read).

This is a queue, not a law corpus: nothing here is checked text.
