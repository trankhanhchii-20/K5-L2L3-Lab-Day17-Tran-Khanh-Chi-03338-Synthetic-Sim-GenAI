# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Đêm, đèn đường sáng đều, mặt đường chỉ hơi ẩm, không thấy hạt hay vệt mưa nào. Xe buýt nằm ngang chắn cả hai làn, cách khoảng 10–12 m, đúng S-01. Người đi bộ (nam, đồ kaki) đi ngang giữa thân xe, không bị che. Không có xe con dẫn trước như kịch bản yêu cầu, phía sau là nhà, đường trống.
- Nhận xét nhãn: Box bus [224,73,579,242] sát thân, đã gồm gương chiếu hậu; mask khớp viền. Box person 42×128 sát từ đầu đến gót. 14 đối tượng còn lại (11 car, 3 person) có bbox null, phải lọc khi xuất. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Mưa 42 không hiện: bật hạt mưa, vệt nước trên ống kính, mặt đường ướt phản chiếu. Thêm xe con chạy trước ego khoảng 15–20 m.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đêm, có vũng nước phản chiếu đèn nên trông ướt hơn ảnh 01, nhưng vẫn không có hạt mưa. Xe buýt bị spawn chồng lên một cái cây (thân cây xuyên qua khung cửa sổ đuôi xe) và mũi xe dí vào tường đá bên phải: lỗi va chạm, không thật. Người đứng sát bánh trước, đè lên thân xe.
- Nhận xét nhãn: Bus vis 0.94: mask đã trừ một phần tán lá phía trước, box 659×271 vẫn hợp lệ. Person 48×145 sát, vis 1.0 đúng (người ở trước xe). 39 đối tượng ẩn, lọc.
- Cần cải thiện kịch bản: Kiểm tra va chạm khi đặt xe buýt: loại vị trí có cây hoặc tường trong bán kính khoảng 1 m quanh thân xe, dời xe vào giữa lòng đường.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư rộng, có đèn tín hiệu và đèn đường; mặt đường khô, chỉ có sương nhẹ ở xa, không mưa. Xe buýt ngang đường, người đi ở nửa sau thân xe. Ngoài bus và người không có actor nào thấy được, cảnh trống, không giống mật độ 40 xe/20 người.
- Nhận xét nhãn: Box bus và person sát, mask người rõ, tách khỏi bus. 5 car có bbox null, lọc. Không thiếu nhãn.
- Cần cải thiện kịch bản: Spawn xe và người trong bán kính khoảng 50 m quanh ego thay vì rải khắp bản đồ, để mật độ thật sự thấy được trong khung hình.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đêm, cây ở lề trái che đuôi xe buýt. Người đứng trên mép vỉa hè cạnh gốc cây, trước đuôi xe, chưa thực sự băng qua đường. Có xe con đỏ đậu phía sau bên phải, đèn pha sáng. Mặt đường ướt nhẹ, không thấy mưa rơi.
- Nhận xét nhãn: Bus vis 0.93 hợp lý vì thân cây che phần đuôi. Person 44×123 sát (chữ nhãn đè lên logo, không ảnh hưởng). Car #16 129×39 sát, vis 1.0 đúng. 34 đối tượng ẩn, lọc.
- Cần cải thiện kịch bản: Ràng buộc người chính phải ở trên lòng đường khi chụp. Ảnh này giữ được, làm ca "người đứng chờ ở lề", nhưng không tính là ca băng qua.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt rất gần (box gần hết chiều ngang ảnh, dưới 10 m). Đầu xe leo lên quảng trường lát gạch có bồn hoa, bánh trước lơ lửng không chạm đất. Người đứng giữa thân xe. Vật màu đỏ bên phải là ki-ốt, không phải xe. Không thấy mưa.
- Nhận xét nhãn: Bus và person (46×156) sát. Car #4 box 77×5, vis 0.012, chỉ 55 px, là khe sáng dưới gầm xe: lọc. Ki-ốt đỏ không cần nhãn.
- Cần cải thiện kịch bản: Đặt xe buýt bám làn đường (snap vào waypoint), hạ z để bánh chạm đất, giữ khoảng cách 10–12 m như yêu cầu.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Khu dân cư nhà mái ngói, đèn đường; mặt đường khô, chỉ phản sáng nhẹ bên phải, không mưa. Bus ngang khoảng 12 m, người đi trước nửa đầu xe. Không có xe nào khác thấy được.
- Nhận xét nhãn: Bus 628×255 sát, gồm gương; person 44×138 sát. 10 đối tượng ẩn, lọc. Không thiếu nhãn.
- Cần cải thiện kịch bản: Bố cục gần như trùng ảnh 01 và 03. Đổi mẫu người (nữ, trẻ em, người mặc áo mưa hoặc cầm ô) và vị trí người dọc thân xe.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Xe buýt ngang đường, đuôi xe đè lên vỉa hè trái. Tesla xanh đậu bên trái. Đèn hậu đỏ hắt ra dưới gầm xe buýt cho thấy có xe khuất phía sau. Người ở trước đầu xe. Đường ướt, có phản chiếu.
- Nhận xét nhãn: Car #12 207×71 bị cắt ở mép trái ảnh, vis 0.94 đúng. Car #7 82×18, vis 0.18, chỉ là phần nhìn qua gầm, cao dưới 20 px: lọc. Bus và person sát.
- Cần cải thiện kịch bản: Ca "xe khuất sau buýt" có tiềm năng: lùi xe khuất để lộ đầu xe (vis 0.3–0.5) thay vì chỉ thấy qua gầm. Đặt đuôi bus trên lòng đường.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Trong hầm/gầm cầu, đèn huỳnh quang trắng rất sáng, cột bê tông bên trái, mặt đường loang nước. Trong hầm không có mưa nên lệch kịch bản đêm mưa ngoài trời. Mũi xe buýt gần chạm tường hầm. Người đi trước đuôi xe, sát bánh sau.
- Nhận xét nhãn: Bus và person 49×138 sát. Car #2 38×9, vis 0.03, nằm dưới gầm: lọc. 18 đối tượng ẩn, lọc.
- Cần cải thiện kịch bản: Loại điểm spawn trong hầm khỏi S-01, hoặc tách thành kịch bản riêng "hầm, ánh sáng nhân tạo" và ghi rõ trong metadata.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đêm, toà nhà trắng bên phải, mũi xe buýt sát cạnh toà nhà. Đuôi xe hơi nhô lên, bánh sau không chạm mặt đường. Đường ướt, có hơi sương. Người bước qua ngay trước bánh trước.
- Nhận xét nhãn: Bus 614×275 và person 43×133 sát, mask người tách khỏi bus rõ. 6 đối tượng ẩn, lọc. Không thiếu nhãn.
- Cần cải thiện kịch bản: Đặt bus giữa đường, tính z theo raycast xuống mặt đường để cả bốn bánh chạm đất.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khu dân cư có cỏ, cây và khúc cua. Ánh sáng xanh xám, giống chập tối nhất trong lô (hợp với mặt trời −8°). Đầu xe buýt lấn lên bãi cỏ. Người đi ngang trước bánh sau, nằm trong vùng tối nên tương phản thấp. Không có xe khác.
- Nhận xét nhãn: Person 45×129 sát dù người tối; bus 604×255 ổn. Giữ ảnh, đây là ca tương phản thấp tốt. 3 đối tượng ẩn, lọc.
- Cần cải thiện kịch bản: Cả khung hình chỉ có 5 actor: tăng xe và người gần ego. Đặt bus trên lòng đường, không lấn cỏ.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường có cột đèn, cây lá vàng, tường gạch; mặt đường khô có sương, không mưa. Bus ngang, người ở trước gần đầu xe. Toàn bộ frame chỉ có 3 actor.
- Nhận xét nhãn: Box bus và person (38×115) sát; 1 car ẩn, lọc. Không thiếu nhãn.
- Cần cải thiện kịch bản: Bố cục trùng ảnh 01/06. Đổi góc xe buýt (yaw 60–120° thay vì luôn 90°) và khoảng cách để có góc nhìn chéo, nhìn đầu xe.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Bus rất gần, chiếm khoảng 70% chiều ngang ảnh; toà nhà nhiều tầng bên phải. Người đứng trước bánh sau, chồng lên bánh. Đường khô, có sương, không mưa.
- Nhận xét nhãn: Person 52×146 sát, vis 1.0 đúng vì người ở trước bus. Mask bus khớp viền. 34 đối tượng ẩn, lọc.
- Cần cải thiện kịch bản: Khoảng cách dưới 10 m, lệch yêu cầu 10–12 m: khoá khoảng cách hoặc ghi khoảng cách thật vào metadata từng frame.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đường có tường đá bên phải, đèn chiếu loá trên tường, đèn đường. Mũi xe buýt gần chạm tường. Một xe tối màu khuất sau đuôi xe buýt, chỉ thấy đầu xe. Người đi trước đầu xe. Mặt đường ướt, phản sáng.
- Nhận xét nhãn: Car #17 23×29, vis 0.27: xe thật, vừa trên ngưỡng 20 px, giữ và bật occluded. Car #2 80×6, vis 0.03 dưới gầm: lọc. Bus và person 36×113 sát.
- Cần cải thiện kịch bản: Ca che khuất tốt. Thêm vài frame xe đó tiến ra khỏi đuôi buýt (vis khoảng 0.5); lùi bus khỏi tường.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Bus ngang, cột đèn bên trái. Xe thể thao đỏ đậu phía sau bên phải, bị cắt ở mép ảnh. Người đi trước giữa thân xe. Đường khô, không mưa.
- Nhận xét nhãn: Car #14 181×59 tới mép phải, vis 0.97 đúng. Bus và person 48×140 sát. 30 đối tượng ẩn, lọc.
- Cần cải thiện kịch bản: Các xe thấy được đều đang đậu: cần xe đang chạy, đặc biệt xe dẫn trước ego. Bật mưa thấy được.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Mũi xe buýt dí sát tường đá bên phải. Người đứng ngay đầu xe, chồng lên bánh trước. Vũng nước phản chiếu, đường ướt rõ, nhưng không có mưa rơi. Không có xe nào khác thấy được dù frame có 41 actor ẩn.
- Nhận xét nhãn: Person 38×122 sát, bus ổn. 41 đối tượng ẩn, lọc. Không thiếu nhãn.
- Cần cải thiện kịch bản: Kiểm tra va chạm bus–tường; dời người chính ra khoảng 1–2 m trước đầu xe để thấy rõ tình huống bước ra.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Khu dân cư có vườn, ghế đá. Có thêm một phụ nữ áo xanh đứng trên vỉa hè phải, đa dạng hơn các ảnh khác. Đầu xe buýt leo lên vỉa hè. Người chính chồng lên bánh trước.
- Nhận xét nhãn: Person #7 53×187 sát, vis 1.0; person #3 48×145 sát. Bus ổn. 4 đối tượng ẩn, lọc.
- Cần cải thiện kịch bản: Cho người thứ hai đi bộ hoặc băng qua đường thay vì đứng yên; tăng tỉ lệ frame có từ 2 người trở lên.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Bus gần, tường gạch phía sau. Người đi ở phía đuôi xe, trước bánh sau. Đường khô có hơi sương, không mưa. Chỉ có 3 actor.
- Nhận xét nhãn: Bus 656×298 và person 53×148 sát; 1 car ẩn, lọc.
- Cần cải thiện kịch bản: Người lúc nào cũng ở phía trước bus. Thêm frame người khuất sau đuôi xe đang ló ra (vis 0.2–0.6), đúng ý "người khuất sau xe buýt" của S-01.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường có mũi tên rẽ, hàng rào gỗ, cây; mặt đường loang ướt. Bus gần (box rộng 726 px), người đi giữa thân, xa đầu xe. Không thấy xe khác.
- Nhận xét nhãn: Bus và person 52×163 sát. 26 đối tượng ẩn, lọc. Không thiếu nhãn.
- Cần cải thiện kịch bản: Bật mưa thấy được; thêm đèn pha xe đối diện để tạo loá, hay gặp khi trời mưa đêm.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư, đèn giao thông đỏ, dãy nhà gạch; có vũng nước. Bus ở xa hơn các ảnh khác, người đứng giữa thân, quay ngang.
- Nhận xét nhãn: Person 27×126 hẹp vì người quay ngang, box vẫn sát. Bus ổn. 4 car ẩn, lọc.
- Cần cải thiện kịch bản: Ở ngã tư đèn đỏ mà không có xe dừng chờ, không thật: thêm xe dừng ở vạch.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới cầu cạn, nhà cũ hai bên. Mũi xe buýt cắm vào trụ bê tông bên phải. Người ở trước đầu xe, gần bánh trước. Đường ướt; dưới cầu nên không có mưa.
- Nhận xét nhãn: Bus 594×258 và person 41×128 sát. 14 đối tượng ẩn, lọc.
- Cần cải thiện kịch bản: Tránh spawn chồng trụ cầu; với S-01 nên dùng đoạn đường ngoài trời.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư, cầu cạn ở xa. Xe con tối màu bên trái, một phần khuất sau đuôi bus. Người ở ngoài đuôi xe bên trái, đang đi ra phía trước. Đường khô, có sương.
- Nhận xét nhãn: Car #4 129×77, vis 0.58, sát, giữ và bật occluded. Car #2 6×2, vis 0.001: lọc. Bus và person 54×154 sát.
- Cần cải thiện kịch bản: Gần đúng ca "vật ló ra từ sau buýt". Giữ ảnh, thêm biến thể người ló ra từ chính đuôi buýt.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm, tối hơn ảnh 08, đèn huỳnh quang. Cột bê tông bên trái che đuôi xe buýt. Người trước bánh trước. Không có mưa vì ở trong hầm.
- Nhận xét nhãn: Bus vis 0.86, mask đã trừ vùng cột, box chỉ bao phần nhìn thấy (bắt đầu từ x=230). Person 44×137 sát. 19 đối tượng ẩn, lọc.
- Cần cải thiện kịch bản: Giống ảnh 08: loại khỏi S-01 hoặc tách kịch bản hầm riêng.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới cầu cạn, ánh vàng ấm, khá sáng, không giống đêm mưa. Mũi xe buýt cắm vào mặt tiền nhà gạch có cửa xanh. Có ghế đá, bụi cây. Người đi giữa thân xe.
- Nhận xét nhãn: Bus 683×282 và person 49×153 sát. Vật đen ở mép phải là cột/thùng, không cần nhãn. 1 car ẩn, lọc.
- Cần cải thiện kịch bản: Kiểm tra va chạm bus–toà nhà; giảm độ sáng cho khớp mặt trời −8°.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Bãi/hầm ngầm. Trụ lớn che giữa thân bus. Người đứng trong bóng tối sát trụ, gần như không thấy bằng mắt. Bánh trước xe buýt nhấc khỏi mặt đường.
- Nhận xét nhãn: Bus vis 0.66, box bao cả hai phần thấy được hai bên trụ (đúng quy ước một box một vật). Person vis 1.0 về hình học, nhưng độ sáng gần bằng 0: nhãn đúng vị trí, nên đánh dấu "khó/tối".
- Cần cải thiện kịch bản: Giữ làm ca rất khó. Nhưng đây là hầm, không có mưa; bánh xe phải chạm đất.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ảnh ngoài trời tối nhất lô, có vạch qua đường, khớp "đêm" nhất. Xe đỏ bật đèn pha ló ra sau mũi buýt. Người trước đầu xe nhưng không đứng trên vạch qua đường (vạch ở gần camera). Mặt đường tối, ướt.
- Nhận xét nhãn: Car #6 57×36, vis 0.46: đúng, giữ và bật occluded. Car #2 3×3, vis 0.002: lọc. Person 33×117 nằm trong vùng tối nhưng vẫn thấy, box sát.
- Cần cải thiện kịch bản: Đặt người chính trên vạch qua đường; dùng mức sáng này làm chuẩn cho cả lô.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới cầu cạn, đèn vàng sáng. Mũi xe buýt chạm tường gạch bên phải. Người đi giữa thân xe. Đường ướt loang.
- Nhận xét nhãn: Bus và person 48×146 sát. Car #4 9×4 px rất xa bên trái, dưới ngưỡng 20×20: lọc. 4 đối tượng ẩn, lọc.
- Cần cải thiện kịch bản: Bỏ điểm spawn dưới cầu; kiểm tra va chạm với tường.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Rất tối. Khối tường đen bên trái che đuôi bus. Mũi xe cắm tường đá bên phải. Người đứng ở mép tường trái trong bóng tối, khó nhận ra. Mặt đường ướt có phản sáng.
- Nhận xét nhãn: Bus vis 0.80 đúng, mask trừ phần tường. Person 29×131 đúng vị trí, vis 1.0 nhưng tương phản rất thấp; giữ làm ca khó. 12 đối tượng ẩn, lọc.
- Cần cải thiện kịch bản: Ca che khuất và tối tốt, nhưng bus vẫn va tường. Đặt lại bus giữa đường, giữ khối che bên trái.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Có thêm người áo caro đứng trên vỉa hè phải. Ki-ốt vàng xa bên trái (không phải xe). Bánh sau xe buýt nhấc khỏi mặt đường. Người chính đứng ngay trước mũi xe, ngoài thân xe. Đường khô.
- Nhận xét nhãn: Person #29 40×92 sát, vis 1.0; person #3 53×152 sát. Bus ổn. 35 đối tượng ẩn, lọc. Ki-ốt không cần nhãn.
- Cần cải thiện kịch bản: Sửa z của bus. Cho người thứ hai di chuyển; thêm xe chạy ngang phía sau.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có cột đèn tín hiệu. Bus ngang, đầu xe leo lên lề phải. Người trước bánh sau. Đường khô, không mưa, cảnh trống.
- Nhận xét nhãn: Bus 598×245 và person 40×131 sát. 10 đối tượng ẩn, lọc.
- Cần cải thiện kịch bản: Tăng xe thấy được ở ngã tư; đặt bus trên lòng đường.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Mũi xe cắm vào tường đá có đèn chiếu loá. Cột đèn bên trái. Người đứng trước bánh trước. Đường hơi ướt.
- Nhận xét nhãn: Car #2 81×11, vis 0.09, dưới gầm: lọc. Bus 539×226 và person 38×117 sát. 34 đối tượng ẩn, lọc.
- Cần cải thiện kịch bản: Kiểm tra va chạm bus–tường (lỗi này lặp ở 02, 13, 15, 20, 23, 26, 27, 30).

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: (1) **Mưa và ánh sáng không đúng S-01**: không ảnh nào có hạt mưa hay vệt mưa, chỉ khoảng một phần ba có mặt đường loang nước; ánh sáng giống đêm có đèn đường hơn là chập tối −8°; 6/30 ảnh nằm trong hầm hoặc dưới cầu (08, 20, 22, 23, 24, 26), nơi không thể có mưa. (2) **Đặt xe buýt sai vật lý**: mũi xe cắm vào tường, trụ, nhà hoặc cây (02, 08, 13, 15, 20, 23, 26, 27, 30), leo lề hoặc cỏ (05, 07, 10, 16, 29), bánh lơ lửng (05, 09, 24, 28). Xe luôn vuông góc 90°, cùng góc nhìn ngang và cùng mẫu sơn. (3) **Thiếu đa dạng và mật độ**: cả 30 ảnh dùng cùng một người đi bộ (nam, đồ kaki), luôn ở phía trước bus; chỉ 6 ảnh có xe con thấy được, toàn xe đậu; không có xe dẫn trước ego. Về nhãn: nhiều box mảnh dưới gầm xe (05, 07, 08, 13, 21, 25, 30) và box tí hon (26) cần lọc; mỗi ảnh còn hàng chục đối tượng bbox null.
- Tình huống còn thiếu: Người khuất sau xe buýt đang ló ra (vis 0.2–0.6), đúng trọng tâm S-01 mà lô chưa có; trẻ em; người cầm ô hoặc mặc áo mưa; nhiều người cùng băng qua; xe buýt đặt chéo hoặc đang chạy; xe con dẫn trước; loá đèn pha xe đối diện trên mặt đường ướt; xe máy (bối cảnh Việt Nam).
- Đề xuất kịch bản cho lần chạy sau: Giữ Town03, chỉ lấy điểm spawn ngoài trời (bỏ hầm và gầm cầu). Đặt bus bằng waypoint làn đường, có raycast z và kiểm tra va chạm trong bán kính 1 m; yaw ngẫu nhiên 60–120°, khoảng cách 10–12 m ghi vào metadata. Bật mưa thấy được (precipitation 42, wetness 60, có vệt mưa trên ống kính); mặt trời −8° với độ sáng như ảnh 25. Ngẫu nhiên hoá mẫu người đi bộ (ít nhất 5 mẫu, có trẻ em); 30% frame có người ló ra từ sau đuôi buýt. Spawn xe và người trong bán kính 50 m quanh ego, có một xe con dẫn trước. Khi xuất nhãn: bỏ bbox null, lọc box có visibility < 0.1 hoặc cạnh < 20 px, bật cờ occluded khi visibility < 0.7.
