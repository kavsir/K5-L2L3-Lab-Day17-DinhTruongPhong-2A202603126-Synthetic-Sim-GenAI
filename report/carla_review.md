# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- **Hiện trạng** — Trời tối, vệt sáng nhạt trên nhựa đường bên tòa nhà góc cong màu đỏ. Xe buýt chắn qua vạch vàng, người đi ngang ở nửa phải và lộ trọn dáng. Đúng bố cục S-01, nhưng mưa khó đọc và đường trống.
- **Nhận xét nhãn** — Box bus #1 bao cả gương phải, mask tách người #3 khỏi hông xe. Hai nhãn rõ. Không có ô tô hoặc người thứ hai đủ rõ để đề nghị gán thêm.
- **Cần cải thiện kịch bản** — Giữ nút đường này, cho xe con dừng ở làn đối diện cách xe buýt 6 m và thêm mức mưa 65/100 để so với mức 42.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- **Hiện trạng** — Đèn đường chiếu mặt ẩm cạnh tường đá phải, cây bên trái che cửa kính sau xe buýt. Người đã qua quá nửa bề ngang đường và đứng trước đầu buýt theo góc nhìn. Đúng tình huống băng qua của S-01, nhưng bánh sau buýt đặt sát hoặc trên dải phân cách trông gượng.
- **Nhận xét nhãn** — Mask bus #1 chừa tán cây, visibility 0,938, box vẫn ôm các phần còn lộ. Người #3 thấy từ đầu đến giày. Không thấy xe khác đủ rõ.
- **Cần cải thiện kịch bản** — Dịch xe buýt sang làn xe 0,8 m để bánh tránh bó vỉa, giữ tán cây làm ca che khuất và ghi thêm frame lúc người vừa rời lề.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- **Hiện trạng** — Nút giao rộng có cột đèn hai bên, trời đen và nhựa đường sáng nhẹ. Người ở cạnh vạch vàng, xe buýt gần ngang sau lưng. Đúng bố cục S-01 nhưng không thấy luồng xe giao cắt hoặc vệt mưa rõ.
- **Nhận xét nhãn** — Box người #3 40×120 px gọn theo dáng, mask xe buýt #1 chừa hình người ở phần hông. Không thấy thiếu ô tô hoặc người rõ ràng.
- **Cần cải thiện kịch bản** — Cho người bắt đầu ở lề đối diện và ghi cùng lúc ba pha rời lề, giữa đường và tới lề bên kia. Thêm một xe con dừng ở vạch.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- **Hiện trạng** — Cây tiền cảnh bên trái che góc sau xe buýt. Người ở gần bánh sau và mép vỉa, xe con đỏ lộ ở nhánh phải. Bối cảnh đêm ướt khá phù hợp, người đang ở rìa hơn là giữa phần đường băng qua của S-01.
- **Nhận xét nhãn** — Mask bus #1 dừng ở thân cây, visibility 0,926. Box người #3 vẫn đủ đầu chân. Xe đỏ #16 lộ rõ 129×39 px, visibility 1,000, giữ cả ba nhãn.
- **Cần cải thiện kịch bản** — Khởi điểm người dịch ra khỏi hàng cây và lưu thêm frame sau 0,5–1 s khi người vào làn. Giữ xe con ở nhánh phải để có mẫu nhiều lớp.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- **Hiện trạng** — Đầu xe buýt vắt sang lề có chậu hoa, hông buýt rất lớn và người ở gần vạch tim đường. Có phản sáng nhẹ dưới đèn, buýt chắn đúng kiểu S-01 nhưng vị trí đè lề trông thiếu tự nhiên.
- **Nhận xét nhãn** — Bus #1 và người #3 có biên rõ. Ô tô #4 chỉ còn dải ngang 77×5 px dưới gầm, visibility 0,012. Lưu nhãn gốc và bỏ dải này khỏi tập box dùng để huấn luyện.
- **Cần cải thiện kịch bản** — Lùi vị trí buýt khỏi vỉa 1,0 m và cho xe con lệch ngang 1,5 m để lộ một phần thân bên cạnh buýt.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- **Hiện trạng** — Đường cong trái cạnh nhà tường trắng mái đỏ, vùng mặt đường phân mảng sáng tối, ít dấu mưa. Người ở nửa phải trước bánh trước và xe buýt chắn làn. Đúng bố cục chính S-01, thiếu xe con thấy được.
- **Nhận xét nhãn** — Người #3 có box 44×138 px bao đầu chân. Mask buýt #1 tách người khỏi phần dưới hông và box vẫn bao gương. Không nhận ra vật rõ cần thêm nhãn.
- **Cần cải thiện kịch bản** — Giữ vị trí người ở nửa phải, thử góc buýt 55° và 75° so với trục làn để bám hình học đoạn cua.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- **Hiện trạng** — Dải phân cách bên trái và tòa nhà gạch đỏ bên phải. Xe xanh đi qua ở mép trái, mặt đường có ánh đỏ phản nhẹ, người ở giữa gần hông buýt. Khớp kiểu chắn đường S-01 và có xe bổ sung.
- **Nhận xét nhãn** — Giữ xe xanh #12 dù cắt ở biên ảnh, box 207×71 px và visibility 0,935. Xe #7 chỉ lộ dải dưới buýt 82×18 px, visibility 0,183, nên lọc ở ngưỡng 20 px. Mask buýt và người khớp phần nhìn thấy.
- **Cần cải thiện kịch bản** — Chụp thêm 0,4 s trước và sau vị trí này để có một frame xe xanh vào đủ khung và một frame xe sau buýt lộ trên 20 px chiều cao.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- **Hiện trạng** — Hầm có cột lớn bên trái, tường gạch trắng và phản chiếu mạnh dưới đèn trần. Bố cục người trước buýt đúng S-01, nhưng mái hầm làm dấu hiệu mưa ngoài trời khó đánh giá.
- **Nhận xét nhãn** — Bus #1 và người #3 có mask bám biên, chân người tách khỏi vùng tối. Xe #2 cạnh cột chỉ có 38×9 px, visibility 0,031, nên lọc.
- **Cần cải thiện kịch bản** — Giữ ảnh trong nhóm mặt đường ướt ở hầm. Chụp thêm cùng tương quan buýt–người ở cách cửa hầm 5 m về phía ngoài để nhìn được mưa.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- **Hiện trạng** — Tòa ốp gạch trắng nhiều ô cửa bên phải hắt sáng lên xe. Người qua làn phải, buýt chắn ngang, vệt phản sáng mặt đường mỏng và không thấy mưa rõ. Đạt phần hình học S-01, cảnh chỉ có hai đối tượng phân biệt được.
- **Nhận xét nhãn** — Mask ôm dáng người cạnh dải sơn làn. Box bus #1 đủ cả nóc, bánh và gương, visibility 0,988. Không thấy xe con cần bổ sung nhãn.
- **Cần cải thiện kịch bản** — Giảm cường độ đèn phía tường 25% và thử quần áo sáng xen tối để người hiện lên ở nhiều mức tương phản.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- **Hiện trạng** — Đường cong khu nhà thấp, bên phải có bãi cỏ và hàng rào. Hông xe buýt chắn ngang đoạn cua, người cắt trước bánh sau. Phù hợp quan hệ S-01, nhưng mặt đường chỉ hơi bóng và giao thông vắng.
- **Nhận xét nhãn** — Mask người #3 tách được giày khỏi bánh và bóng đường. Box buýt #1 gọn quanh xe và gương. Hai đối tượng đều rõ để giữ.
- **Cần cải thiện kịch bản** — Đặt buýt theo tiếp tuyến đoạn cua rồi xoay 60° so với hướng camera. Thêm một xe con ở sau khúc cua để tạo độ sâu.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- **Hiện trạng** — Mặt đường loang sáng, tường gạch và cây lá vàng bên phải. Người ở gần đầu buýt phía phải, xe chắn ngang làn, trời tối. Đúng bố cục S-01, nhưng giao thông trống và tiền cảnh có mảng bóng khá đều.
- **Nhận xét nhãn** — Bus #1 visibility 0,989, mask không tô phần phản sáng dưới gầm. Người #3 box 38×115 px còn rõ tay và chân. Không thấy vật nổi bật bị thiếu nhãn.
- **Cần cải thiện kịch bản** — Thử làm ướt 80/100 và đọng nước 55/100, ghi thêm cùng vị trí với mức mặc định để phân biệt ảnh hưởng của mưa và độ ướt.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- **Hiện trạng** — Buýt lớn chiếm gần hết bề ngang, trước dãy chung cư và cửa cuốn. Người ở phía trái vạch vàng trước bánh sau. Quan hệ chắn đường đúng S-01, nhưng người gần như lộ trọn và mưa không rõ.
- **Nhận xét nhãn** — Box người #3 52×146 px và mask không lẫn bánh sau. Góc trái của buýt vẫn nằm trong khung, box giữ đúng phần nhìn thấy.
- **Cần cải thiện kịch bản** — Đưa buýt về mốc 12 m và cho người thứ hai bước ra từ sau đuôi buýt, lưu thêm pha vừa lộ khoảng nửa thân.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- **Hiện trạng** — Đèn kép và đốm sáng gắt trên tường đá làm vùng sát mũi buýt nổi bật. Người tối màu qua làn giữa, xe chắn ngang đúng S-01. Mặt đường phản sáng nhưng lưu lượng nhìn thấy thấp.
- **Nhận xét nhãn** — Bus và người có mask rõ. Xe #2 dưới gầm chỉ 80×6 px, v=0,028, nên lọc. Xe #17 bên trái 23×29 px, v=0,265, giữ trong tập che khuất nếu crop vẫn nhận ra xe.
- **Cần cải thiện kịch bản** — Giảm cường độ đèn chiếu tường khoảng 30% và đưa xe #17 tiến 1,5 m để lộ thêm đầu xe trong một frame kế tiếp.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- **Hiện trạng** — Phố tối cạnh tường có đèn hắt, xe đỏ ở mép phải và người trước nửa sau buýt. Đúng bố cục S-01 và có thêm xe con. Mưa chỉ thể hiện gián tiếp qua mặt đường hơi bóng.
- **Nhận xét nhãn** — Mask/box xe đỏ #14 dừng ở biên phải, phần thân còn đủ lớn 181×59 px, v=0,968, nên giữ. Mask người không nhập vào hông xe trắng.
- **Cần cải thiện kịch bản** — Dời camera lệch trái 0,4 m hoặc ghi sớm 0,3 s để có thêm mẫu xe đỏ nguyên khung, đồng thời giữ frame bị cắt hiện tại.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- **Hiện trạng** — Vỉa hè sáng kéo dài phía trái, tường đá áp sát đầu xe bên phải. Người gần góc trước buýt và có đốm sáng dưới xe. Đúng quan hệ chính S-01, nhưng xe con và người khuất chưa quan sát được.
- **Nhận xét nhãn** — Người #3 thấy nguyên dáng cạnh bánh trước. Mask buýt giữ biên gầm và gương, box hợp lý. Không thấy nhãn nào thiếu ở vùng vỉa hè.
- **Cần cải thiện kịch bản** — Đặt mũi buýt cách tường 1 m và cho người phụ xuất hiện thêm ở khe đó ở hai mức visibility mục tiêu 0,3 và 0,6.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- **Hiện trạng** — Người chính gần bánh trước, thêm người áo xanh đứng sát băng ghế và thùng rác trên vỉa phải. Ánh đèn phản dưới xe. S-01 có xe buýt chắn đường, nhưng người phụ đứng lộ hoàn toàn.
- **Nhận xét nhãn** — Người #3 và #7 có hai mask/box riêng. Người áo xanh cao 187 px, v=1,000, giữ cả hai. Phần gương buýt không lấn nhãn người đứng lề.
- **Cần cải thiện kịch bản** — Giữ người áo xanh làm mẫu người chờ trên lề, thêm một người đi vòng mũi buýt để có thêm ca lộ 30–60%.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- **Hiện trạng** — Trên đoạn thẳng có tường gạch thấp bên phải, người đã sang nửa trái gần bánh sau. Buýt vẫn chắn đường như S-01. Mảng sáng mặt nhựa có cạnh khá thẳng, dấu mưa yếu.
- **Nhận xét nhãn** — Người #3 box 53×148 px và mask tách rõ chân khỏi nền. Bus #1 visibility 0,984, box khớp hông và bánh. Không thấy ô tô rõ trong ảnh.
- **Cần cải thiện kịch bản** — Đảo hướng băng qua ở một nửa số lần, thay áo be bằng áo mưa sẫm và thử vũng nước phân bố lệch theo mép đường.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- **Hiện trạng** — Buýt chiếm ngang phần lớn hình, gần hàng rào thấp bên phải. Người lớn ở cạnh mũi tên rẽ vẽ trên đường, phản quang rõ. Đạt người trước xe tại cảnh tối, nhưng làn rẽ và lề bị buýt phủ gần hết.
- **Nhận xét nhãn** — Bus #1 có box rộng 726 px nhưng vẫn bao biên gương và bánh; người #3 cao 163 px có mask rời. Không thấy vật rõ chưa gán nhãn.
- **Cần cải thiện kịch bản** — Tăng khoảng cách tới buýt ở biến thể này lên 12 m và lấy thêm mẫu 15 m để có đủ bối cảnh làn rẽ, đồng thời giữ góc nhìn dashcam.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- **Hiện trạng** — Đèn đỏ hai bên ngã tư, các vùng phản quang rõ ở vạch giao cắt. Người xoay nghiêng, gần giữa đường trước buýt. Khớp bố cục và bối cảnh tối của S-01, thiếu xe đang chờ ở ngã tư.
- **Nhận xét nhãn** — Người #3 hẹp 27×126 px do nhìn nghiêng, vẫn lộ trọn và nên giữ. Mask buýt bao các phần thân nhìn được, không tô đèn giao thông hay vệt phản chiếu.
- **Cần cải thiện kịch bản** — Cho 2–3 xe con dừng ở hướng đèn đỏ, bố trí ít nhất một xe thấy ở cạnh hông buýt và lấy frame trước lúc người xoay sang bên.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- **Hiện trạng** — Dầm cầu kim loại sáng phía trên, trụ bê tông sát đầu buýt phải. Người lộ đủ dáng trước xe, mặt đường hơi bóng. Đúng bố cục S-01, mưa khó đọc dưới dầm và khoảng hở ở đầu buýt quá nhỏ.
- **Nhận xét nhãn** — Mask bus #1 phân ranh được thân xe và trụ, v=0,986. Box người #3 tách rõ với bánh trước. Không có xe con rõ để gán thêm.
- **Cần cải thiện kịch bản** — Dịch đầu buýt khỏi trụ khoảng 1 m. Lấy hai vị trí camera dưới dầm và ngoài dầm cách nhau 5 m để so điều kiện chiếu sáng.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- **Hiện trạng** — Ở giao lộ, một xe xanh thò đầu phía trái buýt và chiếu sáng mặt đường. Người đã sang bên trái vạch vàng, buýt phủ nhiều làn. Đúng cảnh chắn đường S-01 và có xe nền, mưa nhìn yếu.
- **Nhận xét nhãn** — Giữ xe #4, 129×77 px, v=0,580, vì đầu và bánh trước nhận ra được. Xe #2 chỉ có cụm 6×2 px, v=0,001, lọc. Box người khớp dáng trong tiền cảnh.
- **Cần cải thiện kịch bản** — Tách xe #4 và buýt sang hai làn khác nhau, lấy ba mức lộ của xe con khoảng 25%, 60% và 90% trong chuỗi.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- **Hiện trạng** — Trong hầm có cột chắn đuôi xe ở trái, đèn tường phải tạo vùng sáng mạnh. Người đi trước bánh trước. Đạt quan hệ chắn và băng qua của S-01, phần mưa ngoài trời không thể đánh giá ở vị trí này.
- **Nhận xét nhãn** — Mask bus #1 chừa đúng mép cột, v=0,862. Box chữ nhật có thể chứa nền ở mép nghiêng của cột. Người #3 lộ đủ dáng, giữ cả hai.
- **Cần cải thiện kịch bản** — Thêm một cặp frame ở hai phía cửa hầm và chọn độ lệch camera ±0,5 m để so mức che buýt của cột.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- **Hiện trạng** — Dưới dầm cầu, ánh vàng pha trắng chiếu nhà gạch và hai vạch vàng trên nhựa ẩm. Người đứng giữa gần buýt, giao thông vắng. Khớp S-01 về hình học, còn ánh sáng tương đối đều.
- **Nhận xét nhãn** — Box bus #1 rộng 683 px, mask giữ hình gương và bánh. Box người #3 cao 153 px, chân tách khỏi bóng. Không thấy vật tiền cảnh rõ chưa gán.
- **Cần cải thiện kịch bản** — Cho một xe con đi ở làn rìa trái, giảm đèn khu vực 20% và thêm người mặc áo mưa có mũ để đổi silhouette.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- **Hiện trạng** — Cột hầm giữa ảnh cắt xe buýt làm hai mảng và bóng cột khiến người gần như chìm vào nền. Đúng ca chắn đường của S-01, nhưng người khó thấy do tương phản thấp và không quan sát được mưa dưới mái.
- **Nhận xét nhãn** — Bus #1 visibility 0,660. Box bắc qua cột là đúng với một instance, mask để trống phần cột. Người #3 v=1,000 và box khớp bóng dáng khi phóng to. Đưa ảnh vào tập kiểm tra thiếu sáng.
- **Cần cải thiện kịch bản** — Giữ frame tối và thêm hai mức chiếu sáng lên người, đồng thời chụp khi camera dịch ngang 0,5 m để thay mức che buýt của cột.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- **Hiện trạng** — Người tới vạch qua đường trắng ở góc cua có đảo cỏ. Mặt đường tối, ánh đèn xe đỏ ló phía phải tạo vùng hắt sáng. Sát mục tiêu S-01 vì có vị trí qua đường rõ và buýt chắn tầm nhìn.
- **Nhận xét nhãn** — Giữ xe #6 (57×36 px, v=0,457) vì nhận ra phần đầu/đèn. Lọc xe #2 chỉ 3×3 px, v=0,002. Người có box 33×117 px dù tương phản thấp.
- **Cần cải thiện kịch bản** — Giữ vạch qua đường, lập ba mốc người đứng trước vạch, bước vào vạch và tới giữa đường. Thêm biến thể áo mưa sáng.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- **Hiện trạng** — Dầm cầu kéo dài về góc trái, xe buýt rất gần và người bước cạnh vạch giữa. Các đốm phản quang dưới đèn thấy rõ, mưa khó đọc. Hình học đúng S-01 nhưng xe khác quá xa.
- **Nhận xét nhãn** — Bus #1 và người #3 gọn theo mask. Xe #4 bên trái có v=1,000 nhưng chỉ 9×4 px, nên lọc theo kích thước. Đây là ví dụ visibility không phản ánh độ lớn.
- **Cần cải thiện kịch bản** — Đưa xe xa lại gần dọc làn trái đến khi box ít nhất 24×24 px, giữ một frame xe xa để đo ảnh hưởng của ngưỡng kích thước.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- **Hiện trạng** — Mảng tường tối lớn bên trái che đuôi buýt. Người đứng sát biên vùng tối, chỉ hiện rõ hơn khi phóng to. Khớp S-01 về quan hệ trước xe, mặt đường bóng nhưng dáng người và dấu mưa rất khó đọc.
- **Nhận xét nhãn** — Mask bus #1 dừng đúng tại tường và v=0,797. Người #3 có v=1,000 và box 29×131 px; nhãn đúng dù độ tương phản rất thấp. Giữ làm mẫu khó, có thể gắn cờ thiếu sáng.
- **Cần cải thiện kịch bản** — Thêm một nguồn đèn bên yếu phía phải hoặc cho người đi ra khỏi bóng 0,5 m. Ghi cả trước và sau khi vùng chân thoát khỏi bóng tường.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- **Hiện trạng** — Góc phố cạnh tòa nhà bo tròn, người chính gần đầu buýt và người áo sẫm đứng sát biên phải. S-01 có thêm người trong khung, nhưng người thứ hai đứng trên lề và không bị buýt che. Mưa khó thấy.
- **Nhận xét nhãn** — Giữ hai box/instance #3 và #29; người lề 40×92 px vẫn đủ rõ. Cụm vàng rất xa ở trái giống kết cấu bên đường, chưa đủ dấu hiệu để xác nhận thiếu nhãn bus.
- **Cần cải thiện kịch bản** — Giữ người đứng lề làm bối cảnh. Thêm người phụ di chuyển ra từ sau buýt và đổi điểm bắt đầu để chỉ lộ vai hoặc nửa thân ở frame đầu.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- **Hiện trạng** — Nút giao có cột đèn sát mũi buýt và đảo vỉa ở trái. Người ở gần bánh sau, đường phản sáng nhạt. Khớp chắn đường trong S-01, nhưng cảnh không có xe con hoặc người phụ rõ.
- **Nhận xét nhãn** — Mask #3 tách chân khỏi bóng và bánh sau. Box buýt #1 có gương gần cột nhưng mask không kéo sang cột. Không phát hiện vật rõ cần thêm nhãn.
- **Cần cải thiện kịch bản** — Thử đặt buýt cách cột 1,5 m và ghi thêm pha có một xe con ở làn đối diện, tạo nền nhiều đối tượng ở khoảng trung bình.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- **Hiện trạng** — Tường đá phải có đốm đèn trắng rất gắt, người sắp tới làn phải trước đầu buýt. Đúng quan hệ của S-01 và mặt đường ẩm, nhưng xe con chỉ ló thấp dưới hông.
- **Nhận xét nhãn** — Bus #1 và người #3 có box rõ. Xe #2 là dải 81×11 px dưới đuôi, v=0,094, nên lọc. Không có thân xe rõ khác để thêm nhãn.
- **Cần cải thiện kịch bản** — Dời xe con sang trái 1,2 m để lộ cạnh đuôi buýt, rồi giữ một biến thể giảm đèn hắt lên tường 30% để người dễ đọc hơn.

## Tổng kết cả lô

- **Độ phủ S-01** — 30/30 ảnh có xe buýt chắn gần ngang và người chính nhìn thấy ở trước hông xe từ vị trí camera. Các dấu hiệu đêm và mặt đường ẩm khá nhất quán. Tham số thời tiết, khoảng cách 10–12 m và số lượng actor đã spawn cần log mô phỏng để xác nhận.
- **Vấn đề 1: Mưa khó đọc và chiếu sáng thiếu đa dạng** — Thường thấy mặt nhựa bóng hoặc đốm đèn, ít thấy vệt mưa. Các cảnh hầm/dưới cầu có mái che hoặc nguồn đèn nhân tạo áp đảo. Ảnh 24 và 27 còn có người visibility 1,000 nhưng rất khó nhìn do bóng tối.
- **Vấn đề 2: Giao thông nhìn thấy thưa** — Có 10/30 ảnh có ít nhất một nhãn `car` với mask khác rỗng, giảm còn 6/30 khi yêu cầu mỗi cạnh box từ 20 px. Trong 14 box `car` nhìn thấy được, 8 box có một cạnh dưới 20 px. Chỉ ảnh 16 và 28 có người thứ hai thấy được, cả hai ở trên lề và gần như lộ toàn bộ.
- **Vấn đề 3: Bố cục và người chính lặp lại** — Cùng mẫu buýt trắng xanh, người chính mặc đồ be và gần như luôn lộ hết, hông xe thường phủ quá nhiều chiều ngang ảnh. Một số vị trí xe sát tường, chậu hoa hoặc gác lên dải phân cách. Phông nền có đổi giữa khu nhà, ngã tư và hầm, nhưng các cảnh tường đá và bố cục người–buýt lặp nhiều.
- **Kiểm tra nhãn** — Đối chiếu 30 bộ mask instance/class với `objects.json`. Có 30 box buýt, 32 box người và 14 box ô tô với mask khác rỗng. Toàn bộ 76 box trùng hình chữ nhật bao nhỏ nhất của mask instance, số pixel khớp JSON và mask class khớp các instance theo bảng lớp. Độ khớp với RGB đánh giá riêng theo overlay. Các box rỗng được giữ trong metadata, không tính là đối tượng nhìn thấy.
- **Tình huống còn thiếu** — Người hoặc trẻ em vừa ló ra khỏi đầu/đuôi buýt, nhiều người ở độ sâu khác nhau, xe con còn nhận dạng được khi bị buýt che, giao thông giờ cao điểm, ngõ hẹp, sương dày, ngược sáng và mưa ngoài trời có vệt rõ.
- **Lần chạy sau** — Dùng cấu hình S-01 làm mốc, thử ba seed 1729/1730/1731 ở ba kiểu vị trí: vạch qua đường, đoạn cua và cửa hầm. Đặt buýt cách 10–12 m, biến thiên góc giữa trục xe buýt và làn chạy 55°/75°/90°, xác nhận bánh ở trong phần đường. Chạy các mức mưa 42/65/80 và mặt đường ướt 55/80, xen chiều cao/trang phục người. Đặt ít nhất một xe con nhìn thấy và thêm một người lộ 25–60% ở các pha bước ra. Lưu mỗi chuỗi ba pha (trước khi lộ, vừa lộ và vào làn), log tham số thực và phân tầng ảnh theo kích thước, che khuất, thiếu sáng trước khi chọn mẫu.

Ảnh gốc ghi công CARLA Simulator theo [bảng nguồn dữ liệu](../data/class_pack/ATTRIBUTION.csv).
