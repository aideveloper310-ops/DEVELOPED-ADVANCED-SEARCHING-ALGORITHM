INPUT:

print(
    calculate_similarity(
        [
            ["plan", "https://www.youtube.com/"],
            ["planbook", "https://www.google.com/"],
            ["planbook2", "https://www.google.com/"],
            [
                "Wednesday.S01E03.720p.10bit.WEBRip.2CH.x265.HEVC-PSA",
                "https://www.facebook.com/",
            ],
        ],
        "plan book",
    )
)


result = calculate_similarity([
  ["kgf chapter 1", ""],
  ["K_G_f chapter 2", ""],
  ["Wednesday.S02E01.720p.10bit.WEBRip.2CH.x265.HEVC-PSA", ""],
  ["Wednesday.S02E02.720p.10bit.WEBRip.2CH.x265.HEVC-PSA", ""],
  ["Wednesday.S02E03.720p.10bit.WEBRip.2CH.x265.HEVC-PSA", ""],
  ["Wednesday.S02E04.720p.10bit.WEBRip.2CH.x265.HEVC-PSA", ""],
  ["Wednesday.S02E05.720p.10bit.WEBRip.2CH.x265.HEVC-PSA", ""],
], 'wednesday episode 3')

print(result)




OUTPUT:
Running time: 0.0010118484497070312
[('planbook', 'https://www.google.com/', 1.0, 1.0, 8)]
Running time: 0.0029442310333251953
[('Wednesday.S02E03.720p.10bit.WEBRip.2CH.x265.HEVC-PSA', '', 3.2, 1.2, 10)]
