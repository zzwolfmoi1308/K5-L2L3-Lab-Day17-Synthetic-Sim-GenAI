# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Đường phố chập tối đúng không khí mặt trời −8°, mặt đường hơi bóng phản chiếu ánh đèn nhưng hầu như không thấy hạt mưa rơi hay vệt nước rõ so với yêu cầu mưa 42 của kịch bản S-01. Xe buýt đặt chắn vuông góc cắt ngang cả vạch vàng đôi giữa đường, hai bánh xe thiếu bóng tiếp đất rõ tạo cảm giác hơi nổi nhẹ; người đi bộ (mặc đồ nâu/be) bước sang trái lộ hoàn toàn phía trước thân xe nên chưa tạo được ca che khuất bất ngờ; đường hoàn toàn trống xe khác dù kịch bản cho tới 40 xe và 20 người.
- Nhận xét nhãn: Trên ảnh nhãn có `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`). Cả box và mask đều ôm sát vật thể (box xe buýt bao gọn cả gương chiếu hậu bên phải), không bỏ sót vật thể nào nhìn thấy và không có nhãn bị che khuất quá nhỏ gây nhiễu; giữ nguyên bộ nhãn này.
- Cần cải thiện kịch bản: Xoay xe buýt đỗ hoặc di chuyển dọc theo làn phải thay vì chắn vuông góc 90° qua vạch vàng đôi, đặt người đi bộ bắt đầu ló ra từ phía mũi hoặc đuôi xe để tạo che khuất thực sự; tăng mức mưa lên khoảng 60–80 cho thấy rõ hạt mưa và bổ sung thêm xe chạy nền trong tầm nhìn camera.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đoạn đường hẹp có tường bê tông bên phải và vỉa hè trồng cây bên trái, ánh sáng đèn đường chập tối, mặt đường hơi bóng nhưng không rõ hạt mưa rơi theo kịch bản S-01. Xuất hiện lỗi xuyên vật thể rất nặng: xe buýt đặt vuông góc cắt ngang lên cả vỉa hè trái, đâm xuyên thẳng qua thân và tán cây xanh, còn mũi xe gần như chạm sát bức tường bê tông bên phải. Người đi bộ (vẫn đúng mẫu nhân vật mặc đồ nâu/be) đi sang phải gần bánh trước xe buýt, lộ hoàn toàn trước xe; không thấy chiếc xe nào khác trên đường.
- Nhận xét nhãn: Ảnh nhãn gồm `bus #1` (`vis=0.94`) và `person #3` (`vis=1.00`). Nhãn `person #3` rất sát; mask của `bus #1` bị tán và thân cây đâm xuyên cắt khuyết một mảng ở góc trên-trái (làm visibility giảm xuống 0.94) trong khi box vẫn bao trọn cả xe. Dù mask khớp phần nhìn thấy, ảnh bị lỗi xe xuyên cây quá rõ nên cần loại bỏ ảnh này khỏi tập huấn luyện.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm khi đặt xe buýt và chỉ cho phép xe nằm gọn trong lòng đường đúng chiều làn (tránh đặt chắn ngang ở đoạn đường hẹp sát tường/cây); thay đổi ngoại hình người đi bộ đa dạng hơn, thêm xe chạy nền và tăng hiệu ứng mưa rơi.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư rộng về đêm có cột đèn đường, đèn giao thông đỏ phía sau và tòa nhà trắng bên phải. Ánh sáng khá rõ, mặt đường có độ bóng nhẹ nhưng không thấy rõ hạt mưa rơi hay vũng nước như kịch bản mưa 42. Xe buýt đặt chắn ngang vuông góc giữa giao lộ đè lên vạch vàng đôi; người đi bộ (lặp lại đúng mẫu đồ nâu/be) bước sang trái ngay giữa thân xe buýt, lộ hoàn toàn phía trước nên không có tình huống che khuất; giao lộ trống trơn, thiếu xe con phía trước và xe chạy tự do như kịch bản S-01 nêu.
- Nhận xét nhãn: Có 2 nhãn là `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`). Box và mask ôm sát chính xác thân xe, gương chiếu hậu và dáng người đi bộ, không bỏ sót đối tượng nào trong ảnh. Nhãn sạch, có thể giữ nhưng khung hình thiếu độ khó về che khuất và mật độ giao thông.
- Cần cải thiện kịch bản: Cho xe buýt dừng hoặc rẽ hợp lý theo hướng làn tại ngã tư thay vì chắn ngang cứng nhắc; thêm vài xe dừng chờ đèn hoặc chạy cắt ngang trong khung hình; bố trí người đi bộ bước ra từ góc khuất mũi xe buýt và tăng hiệu ứng mưa rơi.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đoạn đường cong gần nút giao có dải phân cách trồng cây bên trái, tường bê tông phía sau và 1 xe con màu đỏ sẫm đang chạy ở nhánh đường bên phải — đạt yêu cầu có xe khác xuất hiện, nhưng vẫn thiếu rõ hạt mưa rơi. Điểm bất hợp lý là đuôi xe buýt trèo lên hẳn vỉa hè bên trái sát gốc cây (một phần tán lá che góc trên trái xe), còn người đi bộ (vẫn cùng mẫu đồ nâu/be) bước ngay sát bánh sau xe buýt trên mép vỉa hè với phần đầu tối hòa lẫn vào nền chữ "CARLA" đen trên thân xe.
- Nhận xét nhãn: Có 3 nhãn là `bus #1` (`vis=0.93`, bị tán cây che nhẹ góc trên trái), `person #3` (`vis=1.00`) và `car #16` (`vis=1.00`). Cả 3 box và mask đều rất sát vật thể, không bỏ sót vật nào nhìn thấy; nên giữ bộ nhãn này vì có xe nền rõ và có trường hợp đầu người tương phản thấp trên nền tối.
- Cần cải thiện kịch bản: Kiểm tra chiều rộng mặt đường để đuôi xe buýt không leo lên vỉa hè và sát cây; dịch người đi bộ ra phần lòng đường hoặc mép mũi xe thay vì sát bánh sau trên vỉa hè; đổi trang phục người đi bộ đa dạng hơn và tăng độ rõ của hạt mưa.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Đường phố cạnh quảng trường lát gạch có các chậu hoa lớn bên phải, ánh sáng chập tối và mưa vẫn rất mờ nhạt so với mức mưa 42. Xe buýt nằm khá gần camera (chiếm gần hết chiều ngang khung hình) và bị lỗi vị trí: bánh trước trèo hẳn lên mép vỉa hè gạch sát chậu hoa bên phải, còn bánh sau bên trái hơi thiếu bóng tiếp đất. Người đi bộ (vẫn mẫu đồ nâu/be) bước sang phải ở giữa đường trước thân xe; phía sau gầm xe buýt có ánh đèn đỏ phản xuống đường của một xe bị che khuất gần như hoàn toàn.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có box và mask rất sát, chuẩn xác. Tuy nhiên nhãn **`car #4` (`vis=0.01`)** chỉ là một vệt siêu dẹt nằm dưới gầm xe buýt, nhìn ảnh gốc hầu như không thể nhận ra là ô tô — đây là nhãn nhiễu do che khuất gần tuyệt đối, **cần lọc bỏ** trước khi huấn luyện. (Quầy ki-ốt nhỏ màu đỏ phía xa sau mũi xe không phải ô tô nên không gán nhãn là đúng.)
- Cần cải thiện kịch bản: Lọc bỏ tự động các nhãn có `visibility` quá thấp (dưới 0.1) hoặc box quá mỏng; lùi xe buýt ra khoảng cách hợp lý 10–12 m và đặt dọc làn để bánh trước không lao lên vỉa hè/chậu hoa; đa dạng hóa người đi bộ và tăng hiệu ứng mưa rơi.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đoạn đường chập tối gần bức tường bê tông bên trái và hàng rào nhà dân bên phải; mặt đường hơi ẩm có vũng phản chiếu nhỏ ở mép trái nhưng hầu như không thấy hạt mưa rơi. Xe buýt đặt chắn ngang cắt đường cong, mũi xe sát rạt hàng rào vỉa hè bên phải; người đi bộ (vẫn mẫu đồ nâu/be) bước sang phải gần bánh trước xe buýt, lộ hoàn toàn trước thân xe nên thiếu yếu tố che khuất nguy hiểm. Không có bất kỳ ô tô hay người đi bộ nào khác xuất hiện trên đường.
- Nhận xét nhãn: Có 2 nhãn là `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`). Cả box và mask đều bám sát chính xác (bao gọn cả gương chiếu hậu xe buýt), không bỏ sót đối tượng nào nhìn thấy và không có nhãn nhiễu; bộ nhãn sạch, có thể giữ.
- Cần cải thiện kịch bản: Xoay xe buýt chạy hoặc đỗ theo chiều làn đường để mũi xe không đâm sát hàng rào vỉa hè; bổ sung xe lưu thông ở làn đối diện/bên cạnh cho đúng mật độ S-01; tạo pha người đi bộ bị thân xe che một phần khi bước ra và tăng mật độ hạt mưa.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đường hai chiều có dải phân cách rộng bên trái và tòa nhà gạch đỏ bên phải; ánh sáng chập tối có đèn đường nhưng hạt mưa rơi vẫn không rõ. Điểm tích cực là có xe nền xuất hiện (một xe con màu xanh đen đang chạy ở làn bên trái dải phân cách) và còn một xe khác nằm khuất sau bụng xe buýt (lộ phần gầm sáng và ánh đèn đỏ hắt xuống mặt đường). Lỗi bất hợp lý: đuôi xe buýt gác lên vỉa hè dải phân cách trái còn mũi xe sát lề nhà bên phải; người đi bộ (vẫn mẫu đồ nâu/be) bước sang phải ngay giữa thân xe, không bị che khuất.
- Nhận xét nhãn: Có 4 nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #12` (`vis=0.94`, bị cắt nhẹ đầu ở mép trái ảnh) đều có box và mask rất sát, nên giữ. Riêng **`car #7` (`vis=0.18`)** chỉ lộ một dải gầm mỏng lấp ló dưới bụng xe buýt, rất khó nhận ra hình dáng ô tô bằng mắt thường — nên cân nhắc **lọc bỏ hoặc đánh dấu bỏ qua (ignore)** để tránh gây nhiễu cho mô hình.
- Cần cải thiện kịch bản: Chỉnh vị trí đặt xe buýt để không gác đuôi lên dải phân cách; đặt xe phía sau lệch sang bên để lộ rõ một phần đầu/thân thay vì khuất hoàn toàn sau gầm xe buýt; lọc các nhãn chỉ lộ dải gầm quá hẹp (`visibility` dưới 0.2); tăng mưa rơi và đa dạng hóa người đi bộ.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Bối cảnh rơi vào **bên trong hầm chui** lát gạch trắng bên phải và cột trụ lớn bên trái, đèn trần sáng rõ, mặt đường bóng loáng nước (khá phi thực tế vì bên trong hầm có mái che không khớp kịch bản đêm mưa ngoài trời S-01). Lỗi bố cục rất nặng: xe buýt chắn ngang vuông góc bít kín toàn bộ chiều ngang lòng hầm, đuôi xe sát cột trụ trái và mũi xe áp sát tường gạch phải; người đi bộ (vẫn mẫu đồ nâu/be) đi ngay sát đuôi xe và cột hầm — tình huống gần như không xảy ra thực tế. Phía sau đuôi xe buýt có ánh đèn đỏ hắt vào cột hầm của một xe bị che khuất gần hết.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có box và mask bám sát. Tuy nhiên **`car #2` (`vis=0.03`)** chỉ là một vệt gầm xe siêu mảnh nấp sau đuôi xe buýt và chân người đi bộ, nhìn ảnh gốc hoàn toàn không thể nhận ra ô tô — **bắt buộc phải lọc bỏ nhãn này**. Đồng thời nên cân nhắc loại cả ảnh do cảnh xe buýt chắn ngang kín lòng hầm quá phi thực tế.
- Cần cải thiện kịch bản: Loại trừ khu vực hầm chui khỏi vùng đặt kịch bản đêm mưa ngoài trời S-01 (nếu mô phỏng trong hầm thì xe buýt phải đi dọc làn và giảm vũng nước mưa trên sàn); lọc bỏ tự động các nhãn có `visibility` dưới 0.1.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường phố chập tối trước tòa nhà trắng có dàn nóng điều hòa bên phải, ánh sáng khá đều, mặt đường phản chiếu nhẹ nhưng không thấy rõ hạt mưa rơi so với mức mưa 42. Xe buýt đặt chắn ngang lòng đường theo góc hơi chéo và **bánh trước leo thẳng lên bậc vỉa hè bên phải** (mũi xe sát cửa tòa nhà). Người đi bộ (vẫn mẫu đồ nâu/be) bước sang phải ở phía trước thân xe buýt, cắt qua vạch liền trắng, lộ hoàn toàn; cả đoạn đường không có chiếc xe hay người đi bộ nào khác.
- Nhận xét nhãn: Có 2 nhãn là `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`). Box và mask bám sát chính xác thân xe (gồm cả gương chiếu hậu) và người đi bộ, không bỏ sót đối tượng nào nhìn thấy và không có nhãn nhiễu. Dù nhãn chuẩn, lỗi xe buýt leo lên vỉa hè làm giảm độ chân thực của ảnh.
- Cần cải thiện kịch bản: Ràng buộc cả 4 bánh xe buýt phải nằm gọn trong lòng đường hợp lệ để không trèo lên vỉa hè; đổi góc xe buýt song song làn hơn; bổ sung xe chạy nền xung quanh và tăng cường hiệu ứng mưa rơi.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khúc cua cong vào khu dân cư nhà thấp tầng có bãi cỏ bên phải và vỉa hè cong bên trái. Ánh sáng tối nhưng mặt đường trông khô ráo, không thấy hạt mưa hay vũng nước phản chiếu rõ (không đạt yêu cầu mưa 42), góc dưới trái lộ đường ghép texture mặt đường trông giả. Lỗi vị trí rõ rệt: xe buýt chắn ngang khúc cua khiến **bánh trước và mũi xe lao thẳng lên bãi cỏ bên phải** (phần đáy lốp trước hơi lún xuống nền cỏ). Người đi bộ (vẫn mẫu đồ nâu/be) bước sang trái sát bánh sau xe buýt, đầu tối lẫn vào nền chữ "CARLA" đen; không có xe khác trong ảnh.
- Nhận xét nhãn: Có 2 nhãn là `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`). Cả box và mask đều ôm sát chính xác, không bỏ sót đối tượng nào thấy được. Dù nhãn `person #3` chuẩn trong điều kiện đầu tối trùng nền đen, lỗi xe buýt chạy lên bãi cỏ nên cần cân nhắc loại hoặc giảm ưu tiên ảnh này.
- Cần cải thiện kịch bản: Chỉ cho phép đặt kịch bản ở đoạn đường thẳng đủ rộng (tránh khúc cua hẹp sát bãi cỏ) và kiểm tra tiếp xúc 4 bánh trên mặt nhựa đường; tăng hiệu ứng mưa và độ ướt mặt đường; bổ sung xe nền xung quanh.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường phố chập tối gần tường gạch đỏ thấp và hàng cây bên phải. Mặt đường lộ rất rõ **các mảng ô vuông ghép phản chiếu** trông thiếu tự nhiên và không có hạt mưa rơi rõ so với kịch bản S-01. Xe buýt đặt chắn ngang cắt qua vạch vàng đôi giữa đường, mũi xe sát mép bãi cỏ bên phải; người đi bộ (vẫn mẫu đồ nâu/be) bước sang trái ở giữa đường trước thân xe buýt, lộ hoàn toàn phía trước. Đường hoàn toàn vắng bóng phương tiện và người đi bộ khác.
- Nhận xét nhãn: Có 2 nhãn là `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`). Box và mask ôm sát chuẩn xác (kể cả gương chiếu hậu xe buýt), không thiếu đối tượng nào và không có nhãn nhiễu. Nhãn sạch nhưng bố cục đơn điệu, lặp lại giống nhiều ảnh khác.
- Cần cải thiện kịch bản: Đặt xe buýt chạy hoặc đỗ dọc theo làn phải; chỉnh vật liệu mặt đường ướt hoặc đổi tuyến đường/bản đồ để tránh lộ ô vuông phản chiếu; thêm xe chạy ở làn ngược chiều, đa dạng hóa nhân vật người đi bộ và tăng rõ hiệu ứng mưa rơi.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đoạn đường trước khu chung cư màu be có cửa cuốn gara bên phải, ánh sáng đèn đường chập tối, mặt đường hơi lộ vân ô vuông mờ và không thấy hạt mưa rơi rõ. Xe buýt nằm khá gần camera (chiếm phần lớn chiều ngang ảnh), chắn ngang qua vạch vàng đôi, mũi xe sát mép vỉa hè phải. Người đi bộ (vẫn mẫu đồ nâu/be) bước sang trái ngay trước bánh sau xe buýt, phần đầu tối gần hòa vào nền đen chữ "CARLA" trên thân xe; hoàn toàn không thấy xe nào khác trên đường.
- Nhận xét nhãn: Có 2 nhãn là `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`). Box và mask bám rất sát vật thể (bao chuẩn cả gương chiếu hậu xe buýt), không bỏ sót đối tượng nào nhìn thấy. Nhãn sạch, có thể giữ (hữu ích cho ca đầu người trên nền tương phản thấp), nhưng bố cục bị lặp.
- Cần cải thiện kịch bản: Lùi khoảng cách xe buýt ra đúng tầm 10–12 m và đặt dọc làn thay vì chắn vuông góc lấn làn ngược chiều; sinh thêm xe nền xuất hiện ngay trong tầm nhìn camera; đa dạng hóa trang phục người đi bộ và tăng độ rõ của mưa.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Lặp lại đoạn đường hẹp dọc tường bê tông bên phải và dải phân cách bên trái (trùng khu vực ảnh 02, 04). Có quầng sương mờ nhẹ quanh đèn đường hợp với mức sương 12, mặt đường hơi ẩm nhưng vẫn không rõ hạt mưa rơi. Lỗi bất hợp lý: xe buýt chắn ngang đường đến mức **mũi xe chiếu đèn pha cách tường bê tông bên phải chỉ một khoảng rất hẹp**, đuôi xe thò sang dải phân cách trái. Người đi bộ (vẫn mẫu đồ nâu/be) bước sang trái trước thân xe buýt. Phía sau đuôi xe bên trái có 1 xe con tối màu bật đèn pha đang chạy ngược chiều ló góc mũi xe; phía dưới gầm đuôi xe buýt còn có ánh đèn đỏ của một xe bị che gần như hoàn toàn.
- Nhận xét nhãn: Có 4 nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) bám rất sát. `car #17` (`vis=0.27`) bị đuôi xe buýt che phần lớn thân nhưng vẫn nhận ra góc mũi xe và đèn pha nên có thể **giữ làm ca che khuất nặng**. Ngược lại, **`car #2` (`vis=0.03`)** chỉ là một vệt gầm xe rất mảnh nằm sát dưới đuôi xe buýt, mắt thường không nhận ra ô tô — **cần lọc bỏ**.
- Cần cải thiện kịch bản: Hạn chế lặp lại cùng đoạn đường tường bê tông hẹp; cấm đặt xe buýt chắn vuông góc đâm sát tường; tự động lọc bỏ nhãn có `visibility` quá thấp (dưới 0.1) hoặc quá mảnh; tăng hiệu ứng hạt mưa và đa dạng hóa người đi bộ.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Lặp lại gần như trùng hệt bối cảnh ngã rẽ tường bê tông và chiếc xe con màu đỏ rẽ phải của ảnh 04 (chỉ dịch góc máy lại gần hơn, có cột đèn bên trái thay cho thân cây). Ánh sáng chập tối, mặt đường có độ bóng nhẹ nhưng không thấy rõ hạt mưa rơi. Đuôi xe buýt vẫn trèo lên mép vỉa hè trái gần cột đèn; người đi bộ (vẫn cùng mẫu đồ nâu/be) bước sang trái ở giữa đường, bàn chân thiếu bóng tiếp đất sát nên hơi có cảm giác lơ lửng, lộ hoàn toàn trước thân xe buýt.
- Nhận xét nhãn: Có 3 nhãn là `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #14` (`vis=0.97`, bị cắt nhẹ mũi ở mép phải khung hình). Cả 3 box và mask đều ôm sát và chuẩn xác, không bỏ sót đối tượng nào nhìn thấy; bộ nhãn sạch nhưng cảnh bị lặp rất gần với ảnh 04.
- Cần cải thiện kịch bản: Tránh lấy nhiều ảnh gần như trùng hệt vị trí và xe nền (như cặp ảnh 04 và 14); giữ đuôi xe buýt nằm gọn trong lòng đường thay vì leo lên vỉa hè trái; chỉnh tiếp xúc chân người đi bộ với mặt đường, đổi mẫu nhân vật và tăng hiệu ứng mưa rơi.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tiếp tục lặp lại cùng đoạn đường hẹp dọc tường bê tông bên phải và dải phân cách bên trái (đã gặp ở ảnh 02, 04, 13, 14). Đêm chập tối có đèn đường, mặt đường hơi ẩm nhưng không rõ hạt mưa rơi. Lỗi vật lý thấy rất rõ: **lốp sau xe buýt bị lún cắt phẳng xuống mép dải phân cách bê tông bên trái**, đuôi xe gác lên dải phân cách còn mũi xe gần sát tường phải. Người đi bộ (vẫn cùng mẫu đồ nâu/be) đi sang trái sát phía trước bánh trước xe buýt, lộ hoàn toàn; cả đoạn đường không thấy chiếc xe nào khác.
- Nhận xét nhãn: Có 2 nhãn là `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`). Box và mask ôm sát phần nhìn thấy (mask bánh sau xe buýt cũng bị cắt phẳng đúng chỗ lún vào vỉa hè), không bỏ sót vật thể nào. Do lỗi lốp xe cắm vào vỉa hè và lặp bối cảnh nặng, nên cân nhắc lọc bớt ảnh này.
- Cần cải thiện kịch bản: Kiểm tra va chạm và cao độ bánh xe trên mặt đường để không bị lún lốp vào dải phân cách; đa dạng hóa địa điểm sang nhiều tuyến đường/bản đồ khác thay vì lặp đoạn tường bê tông; tạo pha người đi bộ bị xe buýt che một phần và tăng hiệu ứng mưa.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đoạn đường khu dân cư có ghế băng, thùng rác và hàng cây bên phải. Điểm tích cực hiếm hoi là có **thêm người đi bộ thứ hai** mặc áo xanh lá đứng trên vỉa hè phải, tạo được sự đa dạng bên cạnh mẫu đồ nâu quen thuộc. Tuy nhiên vẫn không thấy rõ hạt mưa rơi và không có ô tô nào khác trên đường; xe buýt đặt chắn ngang lòng đường với mũi và bánh trước áp sát bó vỉa ngay trước mặt người đứng trên vỉa hè, còn người băng đường đi sang phải lộ hoàn toàn ngay trước bánh trước xe buýt; dáng đứng cứng của người mặc áo xanh và vỉa hè trơn phẳng trông hơi giả.
- Nhận xét nhãn: Có 3 nhãn là `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #7` (`vis=1.00`). Cả 3 box và mask đều bám sát chính xác (phần gương chiếu hậu xe buýt chồng nhẹ lên mép box của `person #7` nhưng mask tách biệt hoàn toàn đúng), không bỏ sót đối tượng nào nhìn thấy; bộ nhãn sạch, nên giữ.
- Cần cải thiện kịch bản: Xoay xe buýt theo đúng làn đường để mũi xe không áp sát người trên vỉa hè; dùng đa dạng nhiều mẫu nhân vật như `person #7` cho cả vai người băng đường chính thay vì lặp 1 nhân vật duy nhất; bổ sung xe chạy nền và tăng rõ hiệu ứng hạt mưa.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường phố chập tối gần tường gạch đỏ bên phải và cầu vượt phía xa bên trái (rất giống bối cảnh ảnh 11 nhưng camera ở gần hơn). Mặt đường lại lộ rõ vân ô vuông ghép khá giả và không thấy hạt mưa rơi so với kịch bản mưa 42. Xe buýt đặt gần camera, chắn ngang cắt qua vạch vàng đôi, mũi xe sát lề phải; người đi bộ (vẫn mẫu đồ nâu/be) bước sang trái ngay trước bánh sau xe buýt với phần đầu tối tương phản kém trên nền chữ "CARLA" đen, không bị che khuất; đường hoàn toàn vắng xe khác.
- Nhận xét nhãn: Có 2 nhãn là `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`). Cả box và mask ôm sát chuẩn xác thân xe (kể cả gương chiếu hậu) và người đi bộ, không bỏ sót đối tượng nào nhìn thấy. Nhãn sạch nhưng cảnh bị lặp bố cục so với ảnh 11, 12.
- Cần cải thiện kịch bản: Đưa xe buýt về khoảng cách vừa phải (10–12 m) và hướng song song làn đường; khắc phục lỗi vân ô vuông trên mặt đường ướt; bổ sung xe chạy ở hai chiều đường và tạo pha che khuất một phần cho người đi bộ.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường có dải phân cách rộng bên trái và hàng rào gỗ trắng cùng cây xanh bên phải. Ánh sáng đèn đường phản chiếu bóng trên mặt đường nhưng vẫn không thấy rõ hạt mưa rơi. Xe buýt ở cự ly rất gần camera (chiếm gần trọn chiều ngang khung hình) và bị lỗi vị trí: chắn ngang toàn bộ mặt đường, **đuôi xe gác lên mép dải phân cách trái** (lốp sau tì sát bó vỉa) còn mũi xe dí sát hàng rào gỗ trắng bên phải. Người đi bộ (vẫn mẫu đồ nâu/be) bước sang trái giữa đường ngay trước thân xe, không bị che khuất; không có xe khác trong ảnh.
- Nhận xét nhãn: Có 2 nhãn là `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`). Box và mask ôm sát chính xác toàn bộ thân xe buýt (bao gồm gương chiếu hậu bên phải) và người đi bộ, không thiếu nhãn vật thể nào. Nhãn đúng nhưng cảnh bị lỗi xe buýt quá gần và đè lên dải phân cách.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt ổn định từ 10–12 m trở lên và ràng buộc xe không gác đuôi lên dải phân cách hay dí sát hàng rào; xoay xe song song làn, bổ sung xe chạy nền, đổi ngoại hình người đi bộ và tăng rõ hạt mưa.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư rộng có đèn tín hiệu màu đỏ ở hai phía và dãy nhà gạch phía sau (tương tự không gian giao lộ ở ảnh 03). Mặt đường có một vũng nước phản chiếu ở góc dưới phải nhưng vẫn không thấy rõ hạt mưa rơi như mức mưa 42. Xe buýt đặt chắn ngang ngay trên vạch dừng ngã tư; người đi bộ (vẫn mẫu đồ nâu/be) bước sang trái với tư thế hai chân khép sát ngay giữa thân xe buýt, lộ hoàn toàn phía trước. Dù là giao lộ lớn đang có đèn đỏ nhưng hoàn toàn không có chiếc xe nào khác dừng chờ hay di chuyển.
- Nhận xét nhãn: Có 2 nhãn là `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`). Box của `person #3` hẹp ngang hơn các ảnh khác đúng theo tư thế hai chân khép sát, cả box và mask bám rất sát cho cả người và xe buýt, không sót vật thể nào. Bộ nhãn sạch, dùng được nhưng giao lộ trống xe kém chân thực.
- Cần cải thiện kịch bản: Bổ sung xe dừng chờ đèn đỏ hoặc xe rẽ tại ngã tư cho đúng mật độ S-01; đặt xe buýt dừng theo đúng chiều làn thay vì chắn vuông góc trên vạch dừng; đa dạng hóa nhân vật người đi bộ và tăng hiệu ứng mưa rơi.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đoạn đường chạy ngay dưới gầm cầu đường sắt trên cao với dầm thép phía trên và trụ bê tông lớn ở lề phải. Ánh sáng chập tối, mặt đường hơi ẩm (lộ mảng vuông mờ ở giữa đường) và không có hạt mưa rơi rõ. Lỗi vị trí bất hợp lý: xe buýt chắn vuông góc vạch vàng đôi khiến **mũi xe và gương chiếu hậu bên phải áp sát/gần chạm thẳng vào trụ cầu bê tông lớn**, còn bánh sau thiếu bóng tiếp đất sát mặt đường. Người đi bộ (vẫn mẫu đồ nâu/be) bước sang trái trước bánh trước xe buýt, lộ hoàn toàn; đường hoàn toàn không có xe khác.
- Nhận xét nhãn: Có 2 nhãn là `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`). Box và mask ôm sát chuẩn xác; gương chiếu hậu bên phải của xe buýt tách rõ khỏi trụ bê tông phía sau nên mask không bị lẫn. Không bỏ sót đối tượng nào nhìn thấy, nhưng lỗi mũi xe dí sát trụ cầu làm giảm tính thực tế.
- Cần cải thiện kịch bản: Thêm kiểm tra khoảng cách an toàn với trụ cầu và vật cản tĩnh hai bên lề để mũi xe buýt không đâm sát trụ bê tông; cho xe buýt chạy hoặc đỗ dọc theo hướng làn dưới gầm cầu; bổ sung xe nền và tạo ca người bước khuất từ sau trụ cầu hoặc mũi xe buýt.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư rộng có cầu sắt trên cao phía sau và đèn giao thông đỏ bên phải; mặt đường ẩm phản chiếu đèn pha nhưng hạt mưa rơi vẫn mờ nhạt. Điểm tích cực là có thêm một xe con tối màu bật đèn pha chạy ngược chiều ló đầu ra từ phía sau đuôi xe buýt bên trái. Tuy nhiên xe buýt vẫn đặt chắn ngang vạch vàng đôi ở cự ly gần, người đi bộ (vẫn mẫu đồ nâu/be) bước sang phải ở phía trước bánh sau xe buýt nên không bị che khuất; phía sau thân xe buýt không thấy bằng mắt thường nhưng ảnh nhãn vẫn phát hiện thêm một chấm rất nhỏ của xe bị che khuất hoàn toàn.
- Nhận xét nhãn: Có 4 nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `car #4` (`vis=0.58`, bị đuôi xe buýt che gần nửa thân sau) đều có box và mask cực sát — `car #4` là ca che khuất một nửa rất tốt nên giữ. Riêng **`car #2` (`vis=0.00`)** chỉ là một chấm li ti sát bánh sau xe buýt gần chân `person #3`, hoàn toàn không nhìn thấy xe trên ảnh gốc — **bắt buộc phải lọc bỏ**.
- Cần cải thiện kịch bản: Tự động lọc bỏ toàn bộ nhãn có `visibility` gần bằng 0 (dưới 0.1) hoặc kích thước quá nhỏ; xoay góc xe buýt cho tự nhiên hơn tại ngã tư; đa dạng hóa nhân vật người đi bộ và tăng rõ hạt mưa rơi.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Tiếp tục rơi vào **bên trong hầm chui** (tương tự ảnh 08) với tường gạch trắng bên phải và cột trụ lớn tối màu bên trái. Do ở trong hầm có mái che nên không thể hiện được bối cảnh đêm mưa ngoài trời của S-01. Lỗi bố cục và va chạm rõ rệt: xe buýt chắn ngang gần kín lòng hầm, **đuôi xe bị cột trụ bê tông lớn bên trái che khuất/đâm sát vào**, mũi xe chĩa thẳng vào tường gạch bên phải; người đi bộ (vẫn mẫu đồ nâu/be) đi sang phải ngay sát bánh trước xe giữa lòng hầm rất phi thực tế; không có xe nào khác.
- Nhận xét nhãn: Có 2 nhãn là `bus #1` (`vis=0.86`) và `person #3` (`vis=1.00`). Mask và box bám sát phần nhìn thấy của xe buýt (cắt gọn theo cạnh nghiêng cột hầm bên trái) và người đi bộ, không bỏ sót đối tượng nào. Tuy nhiên do cảnh xe buýt chắn ngang sát cột trong hầm chui quá phi thực tế, nên loại ảnh này khỏi tập huấn luyện sạch.
- Cần cải thiện kịch bản: Loại trừ hoàn toàn đường hầm chui khỏi danh sách vị trí đặt kịch bản S-01; kiểm tra va chạm với cột và tường tĩnh để đảm bảo khoảng hở an toàn; bổ sung xe lưu thông xung quanh và đa dạng hóa người đi bộ.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đoạn đường gần cầu vượt thép phía trên, có hàng cây và ghế gỗ bên trái, tòa nhà gạch đỏ cửa kính xanh bên phải. Ánh sáng khá rõ, mặt đường có độ bóng nhẹ nhưng không thấy hạt mưa rơi so với kịch bản mưa 42. Lỗi vật lý rõ ràng: xe buýt chắn ngang đường đến mức **bánh trước và mũi xe leo hẳn lên vỉa hè bên phải và phần đáy lốp bị lún xuống mặt vỉa hè**, trong khi đuôi xe thò qua vạch vàng đôi sát lề trái. Người đi bộ (vẫn mẫu đồ nâu/be) bước sang phải giữa thân xe, lộ hoàn toàn; không có chiếc xe nào khác trong ảnh.
- Nhận xét nhãn: Có 2 nhãn là `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`). Cả box và mask đều bám sát chính xác phần nhìn thấy (mask bánh trước bị cắt phẳng đúng phần lún vào vỉa hè), không bỏ sót vật thể nào. Tuy nhiên ảnh mắc lỗi xe leo/lún vỉa hè và thiếu xe nền.
- Cần cải thiện kịch bản: Ràng buộc xe buýt nằm hoàn toàn trong lòng đường hợp lệ và xoay dọc theo hướng làn; giữ khoảng cách ego–bus đúng tầm 10–12 m; bổ sung thêm xe lưu thông, đổi ngoại hình người đi bộ và tăng hiệu ứng mưa rơi.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Tiếp tục là bối cảnh **bên trong hầm chui cong** (lặp lại lỗi hầm như ảnh 08, 22) kèm **lỗi va chạm vật lý nặng nhất cả lô**: **xe buýt đâm xuyên thẳng qua giữa cột trụ bê tông khổng lồ của hầm**, bị cột bê tông chẻ đôi thân xe làm hai mảng tách rời. Bên cạnh đó, người đi bộ (vẫn mẫu đồ nâu/be) lại đứng ngay sát chân cột tối đen, ánh sáng quá yếu khiến thân và đầu người gần như chìm nghỉm vào bóng cột, nhìn ảnh gốc cực kỳ khó nhận ra; hoàn toàn không có mưa hay xe khác.
- Nhận xét nhãn: Có 2 nhãn là `bus #1` (`vis=0.66`) và `person #3` (`vis=1.00`). Mask của `bus #1` tách đúng hai phần xe hai bên cột hầm còn box gộp chung bao cả cột bê tông ở giữa; nhãn `person #3` bám rất sát dù ảnh cực tối. Do lỗi xe buýt xuyên cột bê tông quá nặng, **bắt buộc phải loại bỏ ảnh này** khỏi tập dữ liệu.
- Cần cải thiện kịch bản: Cấm đặt kịch bản trong hầm chui và bật kiểm tra va chạm nghiêm ngặt (tự động loại ảnh nếu bất kỳ vật thể nào chạm hoặc xuyên cột, tường tĩnh); đảm bảo có chiếu sáng hợp lý từ đèn pha hoặc đèn đường vào khu vực người băng đường.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ngã tư có **vạch kẻ sang đường (zebra crossing)** rõ nét ngay phía trước — ảnh hiếm hoi trong lô có đúng ngữ cảnh người băng qua đường. Ánh sáng ban đêm tối tự nhiên hơn, mặt đường ẩm phản chiếu ánh đèn đỏ/trắng, dù hạt mưa rơi vẫn chưa rõ. Có 1 xe con màu đỏ bật đèn pha sáng chạy phía sau mũi xe buýt (lộ rõ phần đầu xe bên phải). Điểm chưa đạt: xe buýt vẫn đặt chắn ngang vuông góc sát vạch kẻ, người đi bộ (vẫn mẫu đồ nâu/be) đi trên vạch kẻ phía trước thân xe (không bị xe buýt che khuất, dù ánh sáng lên người khá tối); phía sau đuôi xe buýt có ánh đèn đỏ phản xuống đường của một xe khác bị che khuất hoàn toàn.
- Nhận xét nhãn: Có 4 nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #6` (`vis=0.46`, bị mũi xe buýt che khoảng một nửa thân sau) đều bám sát, chuẩn xác — `car #6` là ca che khuất một nửa rất hữu ích nên giữ. Riêng **`car #2` (`vis=0.00`)** chỉ là một chấm li ti sát bánh sau xe buýt, hoàn toàn không thấy xe trên ảnh gốc — **bắt buộc phải lọc bỏ**.
- Cần cải thiện kịch bản: Ưu tiên thêm nhiều ngã tư có vạch sang đường như ảnh này nhưng đặt xe buýt dừng dọc làn trước vạch kẻ để người đi bộ thực sự bước ra từ góc khuất mũi xe; tự động lọc bỏ nhãn `visibility` quá thấp hoặc chỉ còn chấm nhỏ; tăng hạt mưa và đa dạng hóa nhân vật.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đường phố song song gầm cầu đường sắt thép bên trái và dãy nhà bên phải (lặp lại khu vực gần ảnh 20). Mặt đường lộ rõ các ô vuông ghép khá giả và không thấy rõ hạt mưa rơi theo kịch bản S-01. Xe buýt đặt chắn ngang cắt vạch vàng đôi, mũi xe áp sát bậc vỉa hè bên phải còn bánh sau thiếu bóng tiếp đất sát mặt đường; người đi bộ (vẫn mẫu đồ nâu/be) bước sang trái giữa thân xe buýt, lộ hoàn toàn. Ở tít sâu phía xa bên trái dưới gầm cầu có một điểm siêu nhỏ của xe con ở rất xa, nhìn ảnh gốc gần như không thể nhận ra đó là ô tô.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có box và mask rất sát. Tuy nhiên **`car #4` (`vis=1.00`)** tuy không bị che nhưng ở quá xa nên chỉ nhỏ bằng một vệt mờ li ti trên ảnh, mắt thường không thể phân biệt là ô tô — **cần lọc bỏ `car #4`** theo ngưỡng kích thước tối thiểu để tránh gây nhiễu khi huấn luyện.
- Cần cải thiện kịch bản: Bổ sung bộ lọc hậu xử lý loại bỏ các đối tượng quá nhỏ/quá xa (dưới khoảng 15–20 px) kể cả khi `visibility=1.00`; chỉnh xe buýt nằm dọc làn đường, sửa lỗi ô vuông mặt đường ướt, tăng hiệu ứng mưa và đa dạng nhân vật.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Đoạn đường dốc lối vào/ra hầm có tường bê tông dốc bên phải và **một mảng tường/trụ tối đen khổng lồ chiếm gần 1/3 bên trái khung hình**. Ánh sáng rất tối, mặt đường đen bóng nhưng không thấy hạt mưa rơi. **Lỗi nặng:** đuôi xe buýt đâm xuyên/chìm thẳng vào bức tường tối bên trái (bị che mất khoảng 1/5 thân sau), mũi xe chiếu sát tường phải; người đi bộ (vẫn mẫu đồ nâu/be) đứng áp sát mép tường đen và bánh sau xe buýt, bóng tối nuốt gần trọn phần đầu và thân nên mắt thường rất khó nhận ra. Không có xe nào khác trong ảnh.
- Nhận xét nhãn: Có 2 nhãn là `bus #1` (`vis=0.80`) và `person #3` (`vis=1.00`). Mask và box bám rất sát phần nhìn thấy (cắt thẳng đứng theo mép tường đen bên trái), không sót đối tượng nào. Tuy nhiên do **lỗi xe buýt đâm xuyên tường nặng và khung cảnh quá tối phi thực tế**, cần **loại bỏ ảnh này** khỏi tập dữ liệu sạch.
- Cần cải thiện kịch bản: Loại trừ các đoạn hầm/đường dốc hẹp sát vách tường khỏi danh sách điểm spawn và bật kiểm tra va chạm với kiến trúc tĩnh; tránh đặt người đi bộ lọt hoàn toàn vào vùng bóng đen sát tường; tăng ánh sáng đèn đường/đèn pha và hiệu ứng mưa ngoài trời.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đường phố trước khu chung cư màu be có cửa cuốn gara (lặp lại khu vực ảnh 12 với góc rộng hơn). Điểm cộng hiếm có là xuất hiện **người đi bộ thứ hai** mặc áo sơ mi ca-rô đứng quay lưng trên vỉa hè bên phải, tăng đa dạng nhân vật bên cạnh người mặc đồ nâu/be quen thuộc đang bước sang phải sát mũi xe buýt. Tuy nhiên vẫn tồn tại các lỗi chung: xe buýt chắn ngang qua vạch vàng đôi giữa đường, lốp trước hơi dẹt sát mặt đường còn bánh sau thiếu bóng tiếp đất rõ; không thấy ô tô nào khác trên đường; mặt đường ẩm mờ nhưng thiếu hạt mưa rơi rõ.
- Nhận xét nhãn: Có 3 nhãn là `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #29` (ở sát mép phải ảnh nên phần chữ `vis` bị tràn khỏi khung hình, nhìn ảnh thì người này lộ toàn thân). Cả 3 box và mask đều ôm sát chuẩn xác, tách biệt rõ ràng và không bỏ sót vật thể nào nhìn thấy. Bộ nhãn sạch, nên giữ vì có 2 người đi bộ ở hai khoảng cách và góc nhìn khác nhau.
- Cần cải thiện kịch bản: Xoay xe buýt chạy hoặc đỗ song song làn phải thay vì chắn vuông góc giữa đường; tạo pha người băng đường bị che khuất một phần khi ló ra từ mũi/đuôi xe buýt; đưa thêm xe chạy nền vào vùng nhìn camera và tăng hiệu ứng mưa rơi.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Giao lộ có dải phân cách bê tông bên trái, cột đèn tín hiệu màu trắng bên phải và đèn xanh/đỏ ở hai phía. Ánh sáng chập tối khá rõ, mặt đường có bóng phản chiếu nhẹ nhưng hầu như khô và không thấy hạt mưa rơi so với kịch bản mưa 42. Điểm bất hợp lý: xe buýt chắn ngang làn đường trước vạch dừng khiến **mũi xe và gương chiếu hậu bên phải dí sát gần chạm cột đèn giao thông trắng**; người đi bộ (vẫn mẫu đồ nâu/be) đi sang phải gần bánh sau xe buýt với đầu tối hòa vào nền chữ "CARLA" đen và bóng đổ dưới chân hơi lệch sang phải. Giao lộ hoàn toàn vắng xe cộ khác.
- Nhận xét nhãn: Có 2 nhãn là `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`). Box và mask ôm sát chính xác (gương chiếu hậu tách rõ ngay trước cột đèn trắng), không bỏ sót đối tượng nào nhìn thấy. Bộ nhãn sạch, dùng được nhưng lỗi xe áp sát cột đèn và bối cảnh trống xe làm giảm tính thực tế.
- Cần cải thiện kịch bản: Kiểm tra khoảng cách an toàn của xe buýt với cột đèn/vỉa hè và đặt xe theo đúng luồng di chuyển qua giao lộ; bổ sung thêm nhiều xe dừng chờ đèn hoặc chạy qua ngã tư; đa dạng hóa nhân vật đi bộ và tăng rõ hạt mưa rơi.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lặp lại **lần thứ 6** đoạn đường hẹp cạnh tường bê tông cao bên phải và dải phân cách bên trái (trùng khu vực ảnh 02, 04, 13, 14, 15). Mặt đường ẩm nhẹ có vân vuông mờ nhưng vẫn không thấy rõ hạt mưa rơi như yêu cầu mưa 42. Lỗi đặt xe lặp lại: xe buýt chắn vuông góc giữa đường, **mũi xe chiếu đèn pha trực diện sát rạt vào tường bê tông bên phải**, đuôi xe sát mép dải phân cách trái. Người đi bộ (vẫn mẫu đồ nâu/be) bước sang phải gần bánh trước xe buýt, lộ hoàn toàn; phía sau đuôi xe buýt có ánh đèn đỏ hắt xuống đường và lộ chút gầm/bánh thấp của một xe bị che gần hết.
- Nhận xét nhãn: Có 3 nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) bám rất sát và chính xác. Tuy nhiên **`car #2` (`vis=0.09`)** chỉ lộ một khe gầm/bánh rất hẹp dưới đuôi xe buýt, rất khó nhận ra hình dáng ô tô bằng mắt thường — **nên lọc bỏ nhãn `car #2`** do bị che quá nặng (`vis < 0.1`) và dải box quá mỏng.
- Cần cải thiện kịch bản: Ngừng lặp lại đoạn đường tường bê tông hẹp này (mở rộng sang nhiều tuyến đường/bản đồ khác); đặt xe buýt chạy hoặc đỗ dọc làn đường thay vì đâm vuông góc vào tường; áp dụng bộ lọc bỏ nhãn có `visibility < 0.1` hoặc quá mảnh; đa dạng hóa người đi bộ và tăng hiệu ứng mưa rơi.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Đặt xe buýt chắn vuông góc 90° phi thực tế gây lỗi va chạm và xuyên vật thể hàng loạt:** Toàn bộ 30/30 ảnh đều đặt xe buýt Mitsubishi Fuso Rosa nằm gần như vuông góc cắt ngang lòng đường thay vì đỗ/chạy dọc theo làn, dẫn đến nhiều lỗi vật lý nghiêm trọng như đâm xuyên thân cây (ảnh 02), xuyên thẳng qua cột hầm bê tông (ảnh 24), đâm xuyên tường hầm (ảnh 27), bít kín hầm chui (ảnh 08, 22), mũi xe dí sát tường/trụ cầu/cột đèn (ảnh 13, 20, 29, 30), và bánh xe leo/lún lên vỉa hè, bãi cỏ, dải phân cách (ảnh 04, 05, 07, 09, 10, 14, 15, 18, 23).
  2. **Sai lệch mục tiêu che khuất và thiếu đa dạng nghiêm trọng về người, xe, thời tiết và bối cảnh:** Người đi bộ chính (`person #3`) lặp lại duy nhất **1 mẫu nhân vật mặc đồ nâu/be ở 30/30 ảnh** và **tất cả đều lộ 100% (`vis=1.00`)** đứng phía trước thân xe buýt, hoàn toàn không có ảnh nào người bị xe buýt che một phần hoặc mới ló ra từ sau/mũi xe; 20/30 ảnh trống trơn không thấy xe con nào (chỉ 6/30 ảnh thấy rõ xe con nhận diện được: ảnh 04, 07, 13, 14, 21, 25); chỉ 2/30 ảnh có người phụ trên vỉa hè (ảnh 16, 28); hiệu ứng mưa 42 hầu như không thấy hạt mưa rơi trong khi nhiều ảnh lộ vân ô vuông mặt đường giả (ảnh 11, 12, 17, 20, 26); bối cảnh lặp dày (đoạn đường tường bê tông lặp 6 lần, hầm chui lặp 4 lần).
  3. **Nhiễu nhãn tự động cho vật thể bị che gần hết hoặc quá xa/quá nhỏ:** Dù box và mask của các vật thể lớn (`bus`, `person`) rất sát, nhãn tự động không lọc theo mức che khuất và kích thước tối thiểu nên còn tồn tại **8 nhãn `car` nhiễu** rất khó hoặc không thể nhận ra trên ảnh gốc: xe bị che gần tuyệt đối dưới gầm xe buýt (`car #4` `vis=0.01` ở ảnh 05; `car #7` `vis=0.18` ở ảnh 07; `car #2` `vis=0.03` ở ảnh 08 và 13; `car #2` `vis=0.00` ở ảnh 21 và 25; `car #2` `vis=0.09` ở ảnh 30) và xe ở quá xa chỉ còn một vệt chấm siêu nhỏ (`car #4` `vis=1.00` ở ảnh 26).
- Tình huống còn thiếu:
  - **Ca che khuất thực sự của người đi bộ:** Thiếu hoàn toàn chuỗi ảnh người đi bộ mới ló đầu hoặc nửa người (`vis` khoảng 0.2–0.7) từ phía trước mũi hoặc sau đuôi xe buýt đang dừng dọc làn, hoặc bị ô tô/cột/cây che khuất một phần.
  - **Đa dạng nhóm người và hành vi:** Thiếu trẻ em, người cao tuổi, người mặc áo mưa/cầm ô, người mặc đồ tối màu lẫn vào nền đêm, và nhóm nhiều người cùng băng qua đường trên vạch sang đường (cả lô chỉ có đúng 1 ảnh có vạch kẻ sang đường là ảnh 25).
  - **Bối cảnh giao thông hỗn hợp kiểu Việt Nam:** Thiếu hoàn toàn xe máy, người đi xe hai bánh, ngõ hẹp có nhiều xe đỗ hai bên, và đường phố giờ cao điểm đông đúc nhiều lớp phương tiện đan xen.
  - **Thời tiết và ánh sáng khắc nghiệt thực sự:** Thiếu mưa lớn thấy rõ hạt mưa rơi và mặt đường ngập phản chiếu mạnh, sương mù dày làm giảm tầm nhìn xa, và điều kiện ngược sáng hoặc chói đèn pha xe đối diện ban đêm.
  - **Đa dạng góc nhìn, mẫu xe và khoảng cách:** Thiếu xe buýt dừng/chạy dọc làn (góc nhìn từ phía sau hoặc góc chéo 30°–60°), nhiều dòng xe buýt/xe khách khác nhau và cự ly xa hơn (15–30 m).
- Đề xuất kịch bản cho lần chạy sau:
  - **Sửa cách đặt xe buýt và kiểm tra va chạm:** Đặt xe buýt dừng hoặc di chuyển dọc theo làn bên phải (góc lệch làn `0°–20°`, bỏ kiểu chắn vuông góc 90°), đa dạng khoảng cách ego–bus từ `10–25 m`; bắt buộc kiểm tra va chạm 3D và tiếp xúc 4 bánh với mặt đường để loại trừ lỗi xuyên cây/cột/tường, leo vỉa hè; loại hẳn các vị trí trong hầm chui khỏi kịch bản đêm mưa ngoài trời.
  - **Thiết kế đúng chuỗi pha người đi bộ ló ra từ góc khuất:** Cho người đi bộ băng từ lề đường vòng qua trước mũi hoặc sau đuôi xe buýt đang đỗ, chụp nhiều frame liên tiếp từ lúc mới lộ 20%–50% cơ thể đến khi bước hẳn ra lòng đường; chọn ngẫu nhiên nhiều mẫu nhân vật khác nhau (trẻ em, người lớn, trang phục sáng/tối) thay vì lặp một mẫu duy nhất.
  - **Tăng mật độ giao thông quanh camera và đa dạng bản đồ:** Tập trung spawn xe và người đi bộ nền ngay trong phạm vi tầm nhìn gần camera (đảm bảo mỗi ảnh thấy nhiều phương tiện và người hơn); mở rộng ra nhiều bản đồ khác nhau (`Town01`, `Town02`, `Town05`, `Town10HD`) và tránh lặp điểm spawn, ưu tiên các nút giao có vạch sang đường.
  - **Mở rộng dải thông số thời tiết và ánh sáng:** Thay đổi theo dải thay vì cố định một bộ thông số: độ cao mặt trời từ `-15°` đến `+10°` (đêm hẳn, chập tối, ngược sáng), tăng lượng mưa (`50–85`), vũng nước (`60–90`) và sương mù (`20–50`), bổ sung hiệu ứng vệt mưa rơi hoặc lóa đèn pha để đạt cảm giác đêm mưa thật.
  - **Thêm bước lọc nhãn tự động sau sinh dữ liệu:** Lọc bỏ các nhãn có `visibility < 0.15` hoặc kích thước box quá nhỏ (dưới khoảng 15–20 px) bất kể `visibility=1.00`, đồng thời tự động loại ảnh lỗi nếu xe buýt bị cột, tường hay cây đâm xuyên.
