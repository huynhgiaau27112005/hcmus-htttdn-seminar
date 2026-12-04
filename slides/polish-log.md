# Polish log

## Vòng 1: bản nháp 3 hướng (02/12/2026)
- **Hướng 1, slide GP1:** "52.000+" dính sát vào thanh. Đã nới cột số từ 400 lên 480px.
- **Hướng 2, bìa:** tiêu đề bị rớt một mình chữ "cầu" xuống dòng cuối. Đã ngắt dòng có chủ đích và giảm cỡ chữ xuống 112px.
- **Hướng 3, bìa:** các hình người chồng sát nhau thành cột. Đã thu icon về 36px và nới khoảng cách dòng lên 12px.
- **Chưa kiểm:** chưa chạy `design_lint` vì máy chưa có playwright cho Python. Bước này đã thay bằng việc soi screenshot từ Chrome headless.

## v2 (light, 16 slides) round 1
1. IBM-logo bands rendered tiny: the base CSS `img{max-height:100%}` clamped each band image. Fixed with `.band img{max-*:none}`.
2. Pincer and staircase: logos were too small or overlapped the vertex and the IBM logo. Moved nodes outward and resized logos.
3. Slide 14 "vs" block collided with the title; iceberg overlapped the "Thước đo" text; Microsoft showed in the "cho đi" ring (wrong). Re-laid out, shifted the iceberg, removed Microsoft.

## v2 round 2
1. The "IBM" label on the pie was unreadable over the stripes. Changed it to dark text with a white outline.
2. Bands, pincer, iceberg and store slides re-checked: no more overlaps.
3. Nothing else serious enough to change; finished.

## v2 round 3 (user feedback, 03/12/2026)
- "bắt tôi bấm animation quá nhiều": every slide now auto-plays its steps on entry (data-auto timings). The only click left is on "Cơn ác mộng của ai?", for the IBM reveal.
- Slides 2 and 3 merged, following the script order: globe stops at Bangalore, Ấn Độ, then Wipro, then "Viết code thuê" struck, then "Tư vấn chiến lược", then a red line to the US retail chain, then the 3 questions. Now 15 slides.

## v2 round 4 (user feedback, 03/12/2026)
- Flash bug: a revisited slide kept its old step classes, so the end state was painted, faded out, then replayed. Every slide is now reset before the next one is activated.
- All entrances finish within about 1s (CSS delays of at most 0.5s plus 0.45s transitions). The only click left is the IBM reveal on "Cơn ác mộng của ai?".
- Less sparse: colored stairs, three-color pincer nodes, stat cards, colored gears, two-panel solution slide, tinted lesson cards, a measurable-results panel on the closing slide.
- Content re-checked against the "Rút gọn" script: added the supermarket example slide and the "two solutions complement each other" slide; removed Sony, Toshiba and Apache (not in the script); kept the 2 opening questions the script names. Now 16 slides.
- Polish: stairs crew no longer spills onto step 3; Wipro pan no longer overlaps the Phố Wall card; stamp moved below the gear labels.

## v2 round 6
- S3: nightmare title flickers in (red glitch + stripe jitter, 0.9s).
- S5: header back to left; triangle stays centered with red banner.
- S12: rebuilt as one causal flow: 150M given -> pie grows -> IBM slice = integration services; single takeaway line. Firefox chip dropped (not in script).
