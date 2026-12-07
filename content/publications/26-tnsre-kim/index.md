---
build:
  render: never
  publishResources: true

outputs: []

title: 'Contralateral IMU Fusion for Wearable Joint-Moment Estimation and Prediction'

authors:
- Hanvit Kim
- Sungjun Wang
- Mooseop Kim
- Chi Yoon Jeong

author_notes:
- 'Equal contribution'
- 'Equal contribution'
- ''
- ''

date: '2026-12-03'

publishDate: '2026-12-07T00:00:00Z'

publication_types:
- article-journal

publication: '*IEEE Transactions on Neural Systems and Rehabilitation Engineering*'
publication_short: 'IEEE TNSRE 2026'

doi: 10.1109/TNSRE.2026.3760004

abstract: >-
  Wearable lower-limb exoskeletons assist by matching the body's own joint
  moments, which a controller must estimate accurately and early. On a
  bilateral exoskeleton the contralateral inertial measurement unit (IMU) is
  already worn, yet deployed estimators leave it out and regress each leg's
  moment from that leg's own sensors. The legs are tightly coupled during
  locomotion, so the contralateral IMU should carry information about when the
  target joint will load. We test a minimal, input-only change: concatenating
  the contralateral IMU into an unchanged temporal convolutional network. In
  the IMU-only configuration, this lowers the summed hip+knee
  root-mean-square error from 0.356 to 0.345 N·m/kg, an improvement reproduced
  in five-fold participant-wise cross-validation over 22 participants. A
  marginal-preserving circular shift that disturbs the contralateral signal's
  timing but not its channel content raises the bilateral error from 0.345 to
  0.576 N·m/kg, above the unilateral baseline, showing that the fitted model
  depends on cross-leg temporal alignment. Bilateral models trained for each
  prediction lead (50-200 ms) keep lower error than unilateral models at the
  same lead, and at 50 ms their error is close to unilateral present-time
  error (0.356 N·m/kg for both). On an independent overground cohort,
  unilateral and bilateral errors are similar. The input adds no hardware to a
  bilateral suit; error rises without the second IMU, and dropout training
  reduces that rise.

summary: ''

tags:
- exoskeleton
- IMU
- joint moment
- wearable

featured: false

url_pdf: ''
url_code: ''
url_dataset: ''
url_poster: ''
url_project: ''
url_slides: ''
url_source: 'https://ieeexplore.ieee.org/document/11827442'
url_video: ''

image:
  caption: ''
  focal_point: ''
  preview_only: false

projects: []
---
