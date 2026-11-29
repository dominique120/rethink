# LG F4WR7009SYW capture notes

The F4WR7009SYW reports ThinQ2 model ID `Y_V8_Y___W.B_2QEUK`, which it shares with
the F2WR709S2W. The local captures cover a 14-program dial sweep and an Allergy
Care cycle at 60 °C and 800 rpm. All 14 program codes already appear in the
existing washer table. The cycle completed in 2 h 40 min 53 s and the washer
reported 1,601 Wh.

Live status arrived in class `0x20` envelopes containing 39-byte `0xEB` records.
The full-cycle test covers load detection, the revised time estimate on entering
Washing, Rinsing, Spinning, End while locked, and the final unlock. The remaining
time fell from 160 to 148 minutes when Washing began. The door stayed locked
until about 0.6 s after the first End record.

## Download program slot

LG's model JSON identifies this as the Vivace Refresh R700 WO model. It
declares one downloaded-program slot with `RINSESPIN` as the default and
lists 25 catalog presets. Each SmartCourse points to a base course and
provides default wash settings. Small Load, for example, uses Speed 14
with 20 °C, 400 rpm, and normal rinse.

In the dial sweep, the byte at status-record offset 25 was `0x64` throughout.
Offset 22 was `0x00` except when the Download program was selected, when it
became `0x64`. The base course was then `0x0E` and the temperature setting was
unset. That agrees with the factory default, Rinse + Spin.

The app schema defines `WMDownload` separately from `WMStart`. Its
`washerDryer` template uses `courseDownloadType: COURSEDATA` and
`courseDownloadDataLength: 21`, with fields for the base course, SmartCourse
and wash settings.

A subsequent bridged LG ThinQ capture confirmed four writes. Each AABB frame
carried a 20-byte inner message beginning with `F0 25 03 15`. The washer
answered with inner message `20 00 25 00` in about 0.29 s. The new preset
appeared in both offsets 22 and 25 in the next status report, 0.86–1.29 s
after the write. All four remained in Standby.

| Preset                 | Base course | SmartCourse | Soil | Spin | Temp | Rinse | Option flags |
| ---------------------- | ----------- | ----------- | ---- | ---- | ---- | ----- | ------------ |
| Small Load             | `0x0C`      | `0x49`      | 3    | 2    | 2    | 1     | `0x01`       |
| Drain                  | `0x17`      | `0x79`      | 0    | 1    | 0    | 0     | `0x00`       |
| Sleeve Hems and Collars | `0x01`     | `0x6B`      | 3    | 7    | 6    | 1     | `0x40`       |
| Baby Care              | `0x01`      | `0x47`      | 3    | 7    | 6    | 2     | `0x50`       |

Inner message offsets 4–8 hold base course, soil, spin, temperature and rinse,
in that order. Offset 13 holds option flags, and offset 16 holds the
SmartCourse code. Offsets 9–12, 14–15, and 17–19 were zero throughout this
capture. The observed flag values match TurboWash (`0x01`), Prewash
(`0x40`) and Prewash plus Medic Rinse (`0x50`) in the LG preset definitions.

Small Load example, complete AABB frame:

```text
AA18F02503150C03020201000000000100004900000018BB
```

Sending the same Small Load frame directly from the Pi in Standby also
succeeded. The washer acknowledged the write and its next status reported
that the stored code changed from Baby Care (`0x47`) to Small Load (`0x49`).
The custom-preset test changed only inner byte 7 from `0x02` (20 °C) to `0x03` (30 °C),
keeping the Small Load code, 400 rpm, and normal rinse. The washer
acknowledged the write. After physical power-off and power-on, selecting
Download on the panel reported Small Load (`0x49`), 30 °C, 400 rpm and
rinse code 1. The cycle was never started. This confirms that the slot
retains a changed setting for a known SmartCourse, including when the
SmartCourse code stays the same.

## End-of-cycle envelope

One class `0x20`, subtype `0xE2` envelope arrived about 0.6 s before the first
End frame. Its 39-byte payload preserved the original cycle settings, the
160-minute initial estimate, and the final 1,601 Wh counter. The live End
frame carried 148 minutes as its initial estimate and had cleared the
temperature and spin selections. Treat the `0xE2` record as a possible cycle
summary until it is reproduced on another run. It should stay separate from
live status.
