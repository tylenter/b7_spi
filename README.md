CÁC BƯỚC THỰC HIỆN:
1. Tạo bộ định thời SysTick:
   - Khai báo biến đếm mili giây:

     <img width="456" height="28" alt="image" src="https://github.com/user-attachments/assets/7a287959-0e0a-439a-bc3d-1cfc6b874e5a" />

   - Trình phục vụ ngắt Systick
  
     <img width="459" height="23" alt="image" src="https://github.com/user-attachments/assets/ecd56e9a-5a8f-4b6d-a11f-d0a44f589d4b" />
   - Hàm tạo trễ theo mili giây:

     <img width="651" height="46" alt="image" src="https://github.com/user-attachments/assets/5f288c3f-4e99-46d4-9880-798c0db72baa" />

2. Cấu hình UART1
     - Hàm khởi tạo UART:
       + Bật clock cho GPIOA và USART1.
       + Cấu hình chân PA9 (TX) ở chế độ Alternate Function Push-Pull.
       + Cấu hình chân PA10 (RX) ở chế độ Input Floating.
       + Thiết lập thông số UART: baudrate 115200, 8 bit dữ liệu, 1 stop, không parity.
       + Kích hoạt UART1.

       <img width="990" height="379" alt="image" src="https://github.com/user-attachments/assets/9c531f91-a03b-4473-9599-f8570bf67862" />

3. Cấu hình SPI1:
     - Hàm khởi tạo SPI1:
       + Bật clock cho GPIOA và SPI1.
       + PA5 (SCK), PA7 (MOSI): cấu hình Alternate Function Push-Pull.
       + PA4 (CS): cấu hình Output Push-Pull (quản lý thủ công chip select).
       + Thiết lập thông số SPI: chế độ Master, CPOL=0, CPHA=0, 8-bit, tốc độ baudrate prescaler 2.
       + Kích hoạt SPI1.
      
<img width="724" height="606" alt="image" src="https://github.com/user-attachments/assets/44c1d6bf-97b7-4a12-a6d3-ba6f58d26244" />

4. Hàm main:

<img width="631" height="520" alt="image" src="https://github.com/user-attachments/assets/f9c9ba1c-3221-4cb1-8244-6652fdc98dec" />

   
5. Kết quả:
  -  Nạp code sẽ hiện Loading... ở màn hình SPI
  -  Nhập trên terminal sẽ hiện lên màn hình

