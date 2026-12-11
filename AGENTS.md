# Briefing publication

Use the same editorial and HTML format for the 02:00, 08:00, 14:00 and 20:00 Europe/Budapest editions. Use the existing morning format at all four times: up to six significant news stories from the preceding six hours, plus three substantial reads of around 250–350 original-language words each (a fourth when warranted). Keep the existing source, interest, deduplication and evergreen rules.

Produce one self-contained HTML edition. Use Hungarian for Hungarian stories and English for international stories. Pair each original headline and each individual original sentence immediately with its Esperanto translation on the next visible line. Apply this to both the short stories and the full substantial reads. Keep matching sentences together on mobile. Preserve source links, dates, credits, and useful audience signals. Use the Polish-voice Esperanto playback at 0.85×, reading only the Esperanto lines.

Publish the finished HTML to `editions/YYYY-MM-DD-HHMM-briefing.html` on `main`, using the scheduled local time. Reuse the same path on retry. Let Pages rebuild the existing archive. Check the commit and the edition URL and include both links in the delivery. If publishing fails, deliver the HTML and report the specific error.
