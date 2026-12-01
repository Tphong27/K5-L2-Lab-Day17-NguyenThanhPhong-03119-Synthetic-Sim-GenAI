# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Xe buýt chiếm gần hết bề ngang đường, một người đi bộ ở trước thân xe; trời tối nhưng mặt đường và không khí chưa cho thấy mưa rõ.
- Nhận xét nhãn: Mask và box xe buýt, người đi bộ khớp phần hiện ra; không thấy ô tô cần gán nhãn trong khung hình.
- Cần cải thiện kịch bản: Tăng dấu mưa/độ ướt mặt đường, chụp thêm thời điểm người vừa xuất hiện từ mép xe buýt.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Xe buýt sát tường bên phải, người đi bộ ở gần đầu xe; vệt sáng trên đường gợi ẩm ướt nhưng mưa rơi không rõ.
- Nhận xét nhãn: Box người và xe buýt tương đối sát; phần xe bị cây che đã được phản ánh bằng visibility xe buýt 0,94.
- Cần cải thiện kịch bản: Đặt xe buýt xa tường hơn để có lối sang đường hợp lý; tăng hạt mưa và phản xạ mặt đường.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Đường phố rộng, xe buýt chắn ngang và một người đi bộ ở giữa; khung hình sáng kiểu chập tối hơn là đêm mưa nặng.
- Nhận xét nhãn: Hai vật chính được gán đúng lớp, box bám sát; không có xe con nhìn thấy ở phía trước như mô tả S-01.
- Cần cải thiện kịch bản: Bổ sung xe con phía trước và thay mức mưa để ảnh thể hiện rõ đường ướt.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Thân cây phía trái che một phần xe buýt và vùng người đi bộ; có ô tô xa bên phải, mặt đường không cho thấy mưa rõ.
- Nhận xét nhãn: Mask xe buýt có occlusion phù hợp (visibility 0,93); box người và ô tô xa có thể nhận diện, nhưng người sát vùng cây khó quan sát.
- Cần cải thiện kịch bản: Giữ ca cây che khuất như biến thể, đồng thời tạo frame người lộ rõ hơn và bố trí ô tô gần hơn.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt bị cắt ở mép trái, người đi bộ đứng phía trước thân xe; có vật thể rất nhỏ phía phải, không thấy mưa nổi bật.
- Nhận xét nhãn: Nhãn xe buýt và người chính rõ; ô tô được gán có visibility 0,01, chỉ còn rất ít pixel nên nên lọc khi huấn luyện.
- Cần cải thiện kịch bản: Lùi camera hoặc dịch xe buýt vào giữa khung; tạo thêm ô tô nhìn thấy đủ diện tích và hiệu ứng mưa rõ.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Xe buýt chặn đường tại khu nhà thấp, người đi bộ gần đầu xe; cảnh đêm nhưng mặt đường khá khô và trống.
- Nhận xét nhãn: Box bus/person ôm đúng hai vật chính, không có xe con nhìn thấy dù kịch bản yêu cầu có một chiếc phía trước.
- Cần cải thiện kịch bản: Bổ sung xe con trong tầm nhìn, đặt người ở giai đoạn vừa ra khỏi vùng khuất sau xe buýt.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Một ô tô ở mép trái, xe buýt ngang đường và người đi bộ ở phía trước; cảnh có giao thông phụ nhưng mưa khó nhận ra.
- Nhận xét nhãn: Hai ô tô có mức hiện khác nhau (0,18 và 0,94); xe 0,18 nhỏ/bị che nên cần xét ngưỡng lọc, bus và người có box hợp lý.
- Cần cải thiện kịch bản: Tạo thêm các frame ô tô đi qua rõ hơn, đồng thời tăng độ ướt và hạt mưa.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Khung hình nằm trong lối đi có trần và cột, xe buýt chắn ngang, người đi bộ gần cột; không thể quan sát mưa ngoài trời.
- Nhận xét nhãn: Bus và người được gán; ô tô visibility 0,03 chỉ lộ rất ít, phù hợp lọc khỏi tập box dùng huấn luyện.
- Cần cải thiện kịch bản: Tránh vị trí dưới mái/cột cho ca đêm mưa chính; nếu giữ ca che khuất, bổ sung ảnh ngoài trời để so sánh.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Xe buýt trước dãy nhà sáng, người băng qua ở giữa; bối cảnh tối vừa phải nhưng thiếu dấu hiệu mưa và xe con.
- Nhận xét nhãn: Box/mask bus và người rõ, không thấy vật thể thuộc ba lớp bị bỏ sót nổi bật.
- Cần cải thiện kịch bản: Tăng mưa và đưa xe con vào tầm nhìn; thay đổi quỹ đạo người để không lặp vị trí giữa ảnh.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong, xe buýt nằm ngang; người đi bộ gần phần sau xe, nền nhà cây khá vắng và tối.
- Nhận xét nhãn: Nhãn bus/person bám vật; người gần bánh sau nhưng không bị xe che đáng kể theo nhãn visibility 1,00.
- Cần cải thiện kịch bản: Tạo chuỗi thời gian người đi từ sau xe buýt ra trước đầu xe, thêm xe lưu thông nền.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Xe buýt chặn đường trong khu có cây và hàng rào, người ở giữa; có vài vùng phản sáng nhưng mưa rơi không thấy rõ.
- Nhận xét nhãn: Box xe buýt và người tương đối sát, hai vật chính đều hiện rõ; không thấy ô tô.
- Cần cải thiện kịch bản: Thay góc camera và tăng độ mưa/phản xạ nước, bổ sung xe con ở khoảng cách an toàn.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt rất lớn trước khối chung cư, người đi bộ sát vùng bánh sau; bối cảnh lặp mô-típ xe buýt ngang đường.
- Nhận xét nhãn: Box người và bus đúng lớp; chân người gần vạch vàng nhưng vẫn tách được khỏi bus.
- Cần cải thiện kịch bản: Lùi xe buýt để giữ khoảng cách 10–12 m dễ kiểm tra và tạo frame người bị che một phần thực sự.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Xe buýt áp gần tường bên phải, người gần đầu xe; có ô tô nhỏ ló sau xe ở mép trái và ánh đèn phản vào tường.
- Nhận xét nhãn: Bus/person gán rõ; hai ô tô chỉ hiện một phần (visibility 0,03 và 0,27), cần lọc xe quá ít pixel.
- Cần cải thiện kịch bản: Dịch vị trí xe buýt khỏi tường và đưa ô tô phụ ra vùng nhìn thấy, tăng tín hiệu mưa.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Xe buýt chắn ngang đường, người ở giữa; ô tô đỏ bên phải tạo thêm ngữ cảnh giao thông nhưng mưa vẫn chưa rõ.
- Nhận xét nhãn: Ba lớp bus/person/car đều có box; ô tô bên phải hiện rõ (visibility 0,97), không thấy lỗi lớp nổi bật.
- Cần cải thiện kịch bản: Giữ bố cục có ô tô nhưng đổi khoảng cách/góc xe buýt và thêm mặt đường ướt rõ ràng.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Xe buýt gần tường đá, người đi bộ sát đầu xe; khoảng trống bên trái lớn, ít phương tiện khác hiện ra.
- Nhận xét nhãn: Nhãn bus/person sát vật; vật thể khác trong metadata bị khuất hoàn toàn nên không nên vẽ box vào ảnh.
- Cần cải thiện kịch bản: Đổi vị trí xe con để xuất hiện trong khung và tăng dấu hiệu trời mưa ngoài trời.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Xe buýt ngang đường ở khu phố, có một người sát đầu xe và một người đứng bên lề phải; đây là ca hiếm có hai người.
- Nhận xét nhãn: Cả hai người được gán person riêng, box sát hai dáng; bus có mask rõ.
- Cần cải thiện kịch bản: Giữ biến thể nhiều người, tạo thêm frame người thứ hai bước vào đường thay vì đứng yên bên lề.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Xe buýt gần hàng rào, người ở phía sau thân xe; cảnh khá trống, không thấy xe con hoặc mưa rõ.
- Nhận xét nhãn: Nhãn bus/person đúng và không có vật thứ ba nhìn thấy để đối chiếu.
- Cần cải thiện kịch bản: Thêm xe con nền và thay vị trí người để có cả pha khuất/lộ sau xe buýt.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt chặn ngang trước tường và cây, một người đi qua vùng giữa; đường được chiếu sáng khá đều.
- Nhận xét nhãn: Box xe buýt và người rõ; vùng người không bị che theo nhãn, nên chưa kiểm tra được chất lượng nhãn ở pha occlusion.
- Cần cải thiện kịch bản: Tạo thêm frame người chỉ lộ nửa thân sau bus và tăng mưa dễ thấy.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn tín hiệu và dãy nhà, xe buýt chắn đường; người băng qua trước thân xe, ít giao thông nền.
- Nhận xét nhãn: Bus/person gán đúng lớp; không thấy xe con được yêu cầu ở phía trước.
- Cần cải thiện kịch bản: Bổ sung lưu lượng xe ở ngã tư, thay góc buýt và tăng phản xạ mặt đường sau mưa.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Cảnh dưới cầu với cột lớn, xe buýt ngang đường; người ở sát phần sau xe, ánh sáng đèn rất mạnh.
- Nhận xét nhãn: Box/mask hai vật chính ổn, nhưng cột và nền sáng dễ làm khó quan sát phần thân xe.
- Cần cải thiện kịch bản: Tạo biến thể ngoài trời thay cho vị trí dưới cầu ở ca đêm mưa; giữ một ít ca cột che để đánh giá độ khó.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Xe buýt ngang đường, ô tô ló ở mép trái và người đi bộ gần bánh sau; nền đường khá trống.
- Nhận xét nhãn: Bus/person rõ; ô tô ở mép trái có một box chỉ lộ cực ít (visibility làm tròn 0,00), cần loại theo ngưỡng; ô tô còn lại 0,58 nên rà kích thước.
- Cần cải thiện kịch bản: Đưa ô tô phụ vào khung rõ hơn và tăng đa dạng vị trí người quanh xe buýt.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cột lớn che một phần xe buýt trong lối đi có trần; người đứng gần đầu xe, ánh đèn làm cảnh sáng không giống đêm mưa.
- Nhận xét nhãn: Bus visibility 0,86 phù hợp bị cột che; box người tách khỏi xe, không thấy ô tô rõ.
- Cần cải thiện kịch bản: Đổi sang vị trí ngoài trời để đánh giá mưa; nếu giữ cảnh cột, thêm frame ở nhiều mức che khuất.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Xe buýt gần trụ/công trình phía trên, người ở giữa đường; bố cục lại là bus ngang mặt camera.
- Nhận xét nhãn: Box bus và người rõ, ít che khuất thực sự; không thấy xe con phía trước.
- Cần cải thiện kịch bản: Thay góc buýt và thời điểm băng qua, bổ sung xe con trong làn đường.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trong lối đi tối dưới mái, cột che gần nửa thân xe buýt và người hòa vào bóng cột; mưa ngoài trời không thể đánh giá.
- Nhận xét nhãn: Bus visibility 0,66 phản ánh che khuất; person được gán nhưng ảnh tối khiến ranh giới người khó xác nhận bằng mắt, cần QC kỹ.
- Cần cải thiện kịch bản: Chụp thêm frame sáng hơn hoặc người bước khỏi bóng cột; chuyển ca mưa chính ra đường ngoài trời.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Xe buýt chắn ngang vạch qua đường, người ở gần đầu xe và một ô tô chỉ ló nhỏ phía sau; cảnh tối nhưng không thấy mưa rõ.
- Nhận xét nhãn: Bus/person có box; ô tô visibility gần 0 và ô tô khác 0,46 cần kiểm tra diện tích trước khi dùng huấn luyện.
- Cần cải thiện kịch bản: Giữ vạch qua đường nhưng đặt ô tô rõ hơn, tạo mặt đường ướt và mưa nhìn thấy được.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Khung dưới kết cấu cầu, xe buýt chắn đường; người ở giữa, một ô tô xa phía trái làm cảnh bớt trống.
- Nhận xét nhãn: Bus/person và ô tô đều có nhãn, ô tô visibility 1,00 nhưng khá nhỏ nên xét ngưỡng diện tích.
- Cần cải thiện kịch bản: Giữ xe nền, tăng biến thiên độ xa và chuyển thêm cảnh sang đường ngoài trời mưa.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Cột tiền cảnh che mạnh xe buýt; người ở sát mép tối của cột, chi tiết người rất khó nhìn.
- Nhận xét nhãn: Bus visibility 0,80 phù hợp che khuất; nhãn person báo 1,00 nhưng tương phản rất thấp, nên kiểm tra thủ công khi dùng ảnh.
- Cần cải thiện kịch bản: Thêm frame người rời bóng cột để thành chuỗi che khuất liên tục, đồng thời có cảnh ngoài trời.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Xe buýt gần dãy nhà, người chính sát đầu xe; một người khác nhỏ hơn đứng xa bên phải.
- Nhận xét nhãn: Hai person được gán riêng; bus lớn và rõ, người xa nhỏ cần xét kích thước box trước khi giữ.
- Cần cải thiện kịch bản: Tăng số frame có nhiều người ở các khoảng cách khác nhau, thay vị trí người chính và góc bus.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Xe buýt chặn đường tại khu phố tối, người đi bộ ở gần bánh sau; nền xe khác gần như vắng.
- Nhận xét nhãn: Bus/person đều có box, không thấy đối tượng rõ bị bỏ sót; người chính không bị che nhiều.
- Cần cải thiện kịch bản: Thêm xe con và các pha người mới ló từ sau xe, tăng độ ướt mặt đường.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Xe buýt gần tường bên phải, người đi bộ phía trước xe; có phần ô tô rất nhỏ ở mép trái.
- Nhận xét nhãn: Bus/person gán hợp lý; ô tô visibility 0,09 chỉ hiện rất ít nên nên lọc hoặc đánh dấu ca cực khó.
- Cần cải thiện kịch bản: Bố trí ô tô rõ hơn, lùi bus khỏi tường và tăng dấu hiệu mưa để phù hợp S-01.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: (1) Xe buýt gần như luôn nằm ngang đường và chiếm phần lớn khung, thiếu biến thiên góc/khoảng cách; (2) Mưa không biểu hiện rõ qua hạt mưa hoặc mặt đường ướt ở phần lớn ảnh; (3) Người chính thường hiện trọn vẹn và xe con phía trước thường không nhìn thấy, nên ít ca che khuất/đa phương tiện đúng mục tiêu.
- Tình huống còn thiếu: Người vừa ló một phần từ sau đuôi/đầu xe buýt, trẻ em, nhiều người đi cùng, xe con thực sự hiện trong làn, mưa nặng với phản xạ rõ, và bối cảnh Việt Nam. Một số ảnh dưới mái/cầu không thể hiện tốt thời tiết ngoài trời.
- Đề xuất kịch bản cho lần chạy sau: Giữ S-01 nhưng quét vị trí bus theo nhiều góc và khoảng cách khoảng 10–20 m; lấy chuỗi frame trước/trong/sau khi người ra khỏi vùng khuất; đặt thêm xe con nhìn thấy rõ; chọn điểm spawn ngoài trời, kiểm tra trực quan mưa và mặt đường ướt; giữ một tỷ lệ nhỏ cảnh cột/cây che làm tập khó. Lọc box có visibility/diện tích quá thấp trước khi huấn luyện, nhưng vẫn lưu ảnh gốc cho phân tích.
