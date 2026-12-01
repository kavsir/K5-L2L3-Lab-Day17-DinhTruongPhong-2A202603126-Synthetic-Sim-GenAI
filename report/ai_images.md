# Ảnh sinh bằng AI

Ảnh được sinh bằng công cụ ImageGen tích hợp của OpenAI trong Codex. Công cụ này không hiển thị mã phiên bản model hoặc seed. Mỗi lần sinh dùng một prompt cho một ảnh. Các ảnh giữ nguyên PNG đầu ra 1672×941 px.

**Số lượng** — Gửi 24 yêu cầu, nhận 21 ảnh và giữ cả 21. Ba yêu cầu G1 ban đầu bị bộ lọc đầu ra của công cụ chặn, nên không có ảnh trả về để chấm. Bốn biến thể G1 bổ sung dùng xe đang đỗ, vạch đi bộ hoặc lối đi tách khỏi làn xe. Số ảnh đã nhận bị loại sau khi xem là 0.

## Kiểm kê và nhận xét theo nhóm

| Nhóm | Cảnh | Ảnh | person | car | bus | Nhận xét |
|---|---|---:|---:|---:|---:|---|
| G1 | Trẻ xuất hiện cạnh xe buýt đang đỗ | 5 | 11 | 10 | 5 | Trong g1_03, thân xe che một phần trẻ ở góc trái. g1_02 và g1_04 mô tả pha đã ra tới vạch cùng người hướng dẫn. g1_05 giữ trẻ trên lối đi bộ sát xe. [Ảnh mẫu](../ai_images/g1_03.png) |
| G2 | Đêm mưa, người băng qua đường | 4 | 14 | 16 | 4 | Vệt mưa và phản chiếu xuất hiện rõ hơn CARLA. g2_03 có hai người áo mưa ở hai vị trí trên vạch. g2_04 có xe con hiện chủ yếu qua ánh đèn. [Ảnh mẫu](../ai_images/g2_03.png) |
| G3 | Ngõ hẹp ban ngày, người và xe đỗ | 4 | 17 | 9 | 0 | Xe đỗ lệch hai bên hoặc nối đuôi, người ở nhiều độ sâu. g3_04 có van bị hatchback che. Các van được gán car. [Ảnh mẫu](../ai_images/g3_04.png) |
| G4 | Sương mù hoặc ngược sáng | 4 | 7 | 8 | 4 | Ba ảnh có sương và một ảnh ngược sáng trực diện. Ở g4_03, đường nét xe và người xa mất tương phản dần. g4_02 giữ vùng lóe quanh nguồn sáng. [Ảnh mẫu](../ai_images/g4_02.png) |
| G5 | Giờ tan tầm đông đúc | 4 | 81 | 20 | 6 | Có xe buýt, ô tô xếp hàng, người đi bộ và người điều khiển xe hai bánh. Ở g5_04, xe và người giao nhau ở nhiều lớp chiều sâu. [Ảnh mẫu](../ai_images/g5_04.png) |
| **Tổng** | | **21** | **130** | **63** | **19** | **212 box** |

## Gán nhãn và kiểm tra

Dùng YOLO11m để gợi ý vị trí, đối chiếu với từng ảnh và sửa hoặc bổ sung box. Tệp [boxes.xml](../ai_images/boxes.xml) theo định dạng CVAT for images 1.1, gồm 112 box đánh dấu `occluded` và 10 box đánh dấu `truncated`. Box bao phần nhìn thấy của người và xe. `person` gồm cả người lái xe hai bánh, `car` gồm ô tô con và van, `bus` gồm xe buýt và xe khách. Bỏ xe hai bánh, nắp ca-pô của xe gắn camera, hình phản chiếu, vật không đủ nhận dạng và box có một cạnh dưới 20 px. Phân biệt mất tương phản bởi sương hay ánh sáng với che khuất bởi một vật thể.

Đã kiểm tra tên và kích thước 21 ảnh, lớp nhãn, tọa độ và cờ thuộc tính. Công cụ của repo mở lại được toàn bộ XML bằng `python -X utf8 scripts/label_ai.py --resume ai_images/boxes.xml`.

## Lỗi quan sát được

- **Chi tiết nhỏ bị nhòe hoặc méo.** Chữ trên biển tuyến, biển số và phù hiệu xe ở xa kém ổn định. Trong G2, điểm sáng và phản chiếu ở cuối đường dễ lẫn với xe hoặc người thật sự hiện diện.
- **Prompt có thể bị lệch một chi tiết.** g2_04 vẫn có mưa, người cầm ô và xe buýt, nhưng xe con hiện trong vùng đèn xanh trắng và màu thân xe không đọc rõ như mô tả. Trong G1, một số ảnh chụp pha trẻ đã rời mép buýt ra lối đi nên mức che khuất thay đổi.
- **Biên đối tượng chen nhau khó đọc.** g5_03 và g5_04 có tay, chân và thân người chồng sát nhau, đặc biệt ở hậu cảnh. Vật quá xa hoặc không tách được thành instance riêng được bỏ qua khi rà box.

## So với CARLA

Ảnh AI có thêm đường phố kiểu Việt Nam, trẻ mang cặp, xe máy, người mặc áo mưa, ngõ ban ngày và giao thông giờ tan tầm. G2 thể hiện vệt mưa và phản xạ trên mặt nhựa rõ hơn, G4 bổ sung sương dày và ngược sáng. Các biến thể G1 có xe đỗ dọc lề, người vừa ló và người đã ra đến vạch, bổ sung cho hình học buýt chắn ngang lặp lại trong lô CARLA.

CARLA có instance mask, class mask, box và visibility từ mô phỏng cho bộ 30 ảnh đã review. Ảnh AI cần rà box theo phần thực sự nhìn thấy, dễ sai ở ánh phản, vùng chồng lấn và vật xa. Các ảnh sinh độc lập nên không có chuỗi thời gian đồng bộ, độ sâu hoặc tham số camera và thời tiết đo được để tái lập.

## Prompt đã dùng

Các dòng trong bảng đầu tiên nối vào sau prompt chung, cách bằng một dấu cách.

```text
Use case: photorealistic-natural. Generate one wide 16:9 landscape, realistic forward-facing vehicle dashcam still at 1.6 meters height, Vietnam. Use documentary traffic-camera composition with an ordinary street and plausible perspective, scale and occlusions. Show clear separate physical silhouettes where visible, approximate camera-native colors and lighting. No collisions, text overlays, watermarks or borders. Scene:
```

| File | Phần mô tả cảnh nối vào prompt chung |
|---|---|
| `g1_01.png` | Daylight in a Hanoi residential school zone, a parked yellow school minibus on the right, a school-age child with a blue backpack stepping out from beyond the front of the bus toward the road, one silver sedan parked farther left. |
| `g2_01.png` | Hanoi street at night in heavy rain, a pedestrian wearing a yellow rain poncho crosses a zebra crossing from right to left, a city bus waits before the crossing in the opposing lane and a small sedan waits near the right curb, wet asphalt lit by neutral white street lamps. |
| `g2_02.png` | Rainy night in Da Nang, an adult pedestrian with a clear umbrella crossing the roadway, a distant blue-and-white city bus and a dark sedan in different lanes, headlight reflections and diagonal rain under warm streetlights. |
| `g2_03.png` | Ho Chi Minh City at night in a downpour, two physically separate pedestrians with raincoats at different crossing stages, a compact car stopped near the left side of the frame and a yellow bus mid-distance at right, cool shop lights and red traffic signal reflected in puddles. |
| `g2_04.png` | Hanoi neighborhood at night, heavy rain, one adult with a dark umbrella crossing directly in the headlight beam of a stopped white car, city bus visible behind on the other side, dark sections of road with localized glare. |
| `g3_01.png` | Daytime in a narrow Hanoi residential alley with tube houses, a silver sedan parked on the left and a small white hatchback parked farther right, three visible adults walking at different distances on each side, natural midday shadows. |
| `g3_02.png` | Daylight in a narrow Ho Chi Minh City alley with balconies, faded plaster and power lines, a compact red car parked against the right wall and blue van farther left, two pedestrians carry shopping bags on opposite sides, one distant pedestrian. |
| `g3_03.png` | Overcast daylight in a single-lane Da Nang residential alley, parked white hatchback on the right and gray sedan near the alley bend, three pedestrians walking through at staggered depths, green plants and painted metal gates. |
| `g3_04.png` | Morning in a narrow Hanoi alley with concrete walls and small shopfronts, dark hatchback and light utility van parked along the left beside different entrances, three pedestrians of different ages walking near the curb, sunlit end of alley. |
| `g4_01.png` | An early-morning road on the outskirts of Dalat, Vietnam, dense gray valley fog, a cream passenger bus approaching through the haze in the opposite lane, a gray car going away ahead and a pedestrian on the right verge in a red jacket, fog obscures distant details. |
| `g4_02.png` | Vietnamese town street at sunrise, strong low-angle sun shining into the dashcam, a city bus and two cars ahead with silhouetted outlines, an adult walking along the left verge, physically plausible localized windshield flare and deep shadows. |
| `g4_03.png` | Foggy morning on a northern Vietnamese town road, a dark blue city bus stopped on the right, a light sedan coming toward camera and two separated pedestrians at the roadside, muted buildings progressively vanish with distance. |
| `g4_04.png` | Vietnamese periurban road in thick morning mist and bright diffuse backlight, an approaching white bus, one darker car moving away in front, one clearly recognizable pedestrian near the left shoulder, graded visibility from near to far. |
| `g5_01.png` | Hanoi rush hour at late afternoon from eye-level dashcam, slow urban traffic with a red city bus, several distinct cars, a few helmeted motorcyclists and pedestrians along both sidewalks and at the crossing, layered but individually distinguishable silhouettes. |
| `g5_02.png` | Ho Chi Minh City rush hour at a wide intersection, a green city bus and three cars queue with several separate helmeted motorcyclists, pedestrians on the near right curb, natural late-afternoon light, layered depth and realistic vehicle scale. |
| `g5_03.png` | Da Nang rush hour at dusk, a blue city bus and pale coach in adjacent traffic lanes, multiple sedans with modest mutual occlusion, helmeted motorcyclists and pedestrians at a zebra crossing, steady city light. |
| `g5_04.png` | Hanoi afternoon school and office rush at a signalized urban crossing, two buses separated by a lane of tightly queued cars and scooters, multiple distinct people waiting at left and crossing ahead, realistic Vietnam streetscape. |

Bốn ảnh bổ sung G1 dùng prompt đầy đủ riêng.

| File | Prompt |
|---|---|
| `g1_02.png` | Use case: photorealistic-natural. Standalone wide 16:9 forward-facing dashcam still in a Hanoi school-zone side street, bright morning. The camera vehicle and all vehicles are stopped with parking brakes set. A parked yellow school bus on the right partly overlaps a school-age pedestrian with a blue backpack in the camera perspective. The pedestrian is calmly emerging on a raised zebra crossing from beside the far end of the parked bus, seen from behind at mid-distance, with a crossing guard supervising from the sidewalk. Parked silver car farther left. This is an ordinary safe school crossing with ample separation, natural anatomy and realistic road geometry. No overlays or watermark. |
| `g1_03.png` | Use case: photorealistic-natural. One 16:9 documentary dashcam still from a stopped car on a quiet Da Nang residential street. A parked blue-and-white school shuttle at the left curb partially hides a backpacked school-age pedestrian seen from behind and emerging at its far corner onto a raised pedestrian-only refuge. Show the outside edge of their shoulder and trousers immediately alongside the bus edge, with clear daylight and no moving traffic. A compact parked hatchback on the opposite side. Ordinary safe residential school pickup, no text overlay. |
| `g1_04.png` | Use case: photorealistic-natural. Single landscape dashcam photo in a Vietnamese residential school zone, camera vehicle stopped well before a marked crossing and all background cars parked. An orange and white school shuttle is fully stopped on the right. At the bus’s far-front corner, a school-age student seen from behind with a violet backpack becomes visible and walks along the marked pedestrian crossing next to an adult school crossing marshal. Calm supervised safe crossing, no approaching vehicles. Overcast afternoon, low concrete homes, authentic textures, no graphics. |
| `g1_05.png` | Use case: photorealistic-natural. A single realistic wide dashcam frame from a stationary car at a Vietnamese school bus pickup zone. A green minibus parked by the curb conceals most of a schoolchild with a small red backpack. In this moment the child is walking out from its far end along the sidewalk toward a pedestrian access strip, safely separated from the lane by curb and bollards, seen from behind. A parked white compact car on the opposite curb, tall narrow Vietnamese houses, hazy early morning. Natural perspective and light, no overlays. |

Ba mô tả G1 nối vào prompt chung nhưng không nhận được ảnh.

- Overcast Da Nang neighborhood street, a stopped blue city bus along the left curb, a child with a red backpack emerges into the roadway from behind the rear corner with half of their silhouette still occluded, a cream compact car farther ahead.
- Early morning on a Ho Chi Minh City residential side street, green mid-sized bus parked on the right facing away, a child with a yellow schoolbag has just stepped out from the far front corner and is visibly crossing in front of it, dark hatchback parked opposite.
- Afternoon in a Vietnamese low-rise residential street with concrete facades, white and blue school bus stationary on the left, a small child with a purple backpack emerges into the lane by the far end of the bus, a white van at the opposite curb.
