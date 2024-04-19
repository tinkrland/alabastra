# decisions

## solutions to excel at specialty filaments

- direct drive & 300°c hotend: handling brittle wood pla and high-gloss silk pla (which benefits from higher nozzle temperatures around 220°c) is reliable without long bowden friction or temperature limits.
- always-on 4010 hotend cooling: crucial for preventing heat creep, which stops wood pla from scorching inside the heatbreak and causing mid-print clogs.
- dedicated 5015 part cooling: high airflow helps lock in crisp overhangs on silk and matte plas before the melted plastic can droop or lose its surface sheen.
- linear rails + klipper input shaping: minimizes ghosting and vfa (vertical fine artifacts), which is especially noticeable on glossy silk pla where every tiny vibration shows up in light reflections.

## optimize

- nozzle choice: keep a 0.6 mm hardened steel nozzle handy alongside your standard 0.4 mm. glow-in-the-dark pla and fiber-filled blends will chew through brass quickly, while wood pla relies on the wider 0.6 mm bore to pass wood fibers smoothly.
- klipper slicer profiles: set up separate outer-wall speed profiles in your slicer, slowing outer walls down to 40-60 mm/s for silk pla dramatically boosts its metallic luster, even when your corexy frame can travel much faster on infill and inner walls.
- reverse bowden tube: route your spool into the direct-drive toolhead using a wide-bore ptfe tube (3 mm inner diameter) so brittle wood-filled filaments don't snap during fast corexy travel moves.
...
