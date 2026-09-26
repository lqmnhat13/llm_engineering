# LLM Engineering — Làm chủ AI và LLM

## Hành trình 8 tuần để làm chủ kiến thức bắt đầu từ hôm nay

![Hành trình](assets/core.jpg)

_Nếu bạn đang xem file này trong Cursor, hãy nhấp chuột phải vào tên file trong Explorer ở bên trái rồi chọn “Open preview” để xem phiên bản đã được định dạng._

Tôi rất vui vì bạn sẽ đồng hành cùng tôi trên hành trình này. Trong những tuần tới, chúng ta sẽ xây dựng nhiều dự án vô cùng thú vị và đáng tự hào. Một số dự án khá dễ, một số sẽ đầy thử thách, và nhiều dự án sẽ khiến bạn KINH NGẠC! Các dự án được xây dựng nối tiếp nhau để kiến thức và chuyên môn của bạn ngày càng sâu hơn qua từng tuần. Có một điều chắc chắn: bạn sẽ có rất nhiều niềm vui trong suốt hành trình.

Nếu có câu hỏi, hãy liên hệ với tôi trên Udemy hoặc qua email ed@edwarddonner.com. Bạn có thể xem thêm thông tin ở đầu trang tài nguyên khóa học [tại đây](https://edwarddonner.com/2024/11/13/llm-engineering-resources/).

### Giải đáp các câu hỏi thường gặp

[Giao diện Cursor của tôi khác với giao diện trong khóa học (màn hình chào mới)](https://edwarddonner.com/avatar?q=54)  
[Tôi có thể dùng Gemini hoặc các model miễn phí thay cho OpenAI không? Có!](https://edwarddonner.com/avatar?q=8)  
[Tài nguyên của khóa học nằm ở đâu?](https://edwarddonner.com/2024/11/13/llm-engineering-resources/)   
[Khóa học này liên quan thế nào đến các khóa học khác của giảng viên?](https://edwarddonner.com/curriculum)  
[Tôi có thể học khóa này khi chưa có nền tảng lập trình không?](https://edwarddonner.com/avatar?q=2)  
[Tôi có thể làm công việc gì sau khi hoàn thành khóa học?](https://edwarddonner.com/avatar?q=3)  

### Trước khi bắt đầu

Tôi luôn sẵn sàng hỗ trợ để bạn đạt kết quả học tập tốt nhất. Nếu gặp bất kỳ trở ngại nào hoặc có ý tưởng giúp cải thiện khóa học, hãy liên hệ với tôi qua nền tảng hoặc gửi email trực tiếp đến ed@edwarddonner.com. Kết nối với mọi người trên LinkedIn luôn là một cách tuyệt vời để phát triển cộng đồng — bạn có thể tìm thấy tôi tại đây:  
https://www.linkedin.com/in/eddonner/   

Tôi cũng đang xây dựng một kênh YouTube với nhiều nội dung bổ sung — hãy [xem tại đây](https://youtube.com/@edward.donner).  
Ngoài ra, tôi mới bắt đầu dùng X/Twitter tại [@edwarddonner](https://x.com/edwarddonner) — nếu bạn cũng dùng X, hãy chỉ cho tôi cách sử dụng nhé 😂  

Tài nguyên đi kèm khóa học, bao gồm slide và các liên kết hữu ích, có tại đây:  
https://edwarddonner.com/2024/11/13/llm-engineering-resources/

Digital twin của tôi, có thể trả lời các câu hỏi thường gặp — và chuyển câu hỏi cho tôi khi cần — có tại đây:  
https://edwarddonner.com/avatar/

## Hướng dẫn “Instant Gratification” cho Tuần 1, Ngày 1 — sử dụng Llama 3.2, **không phải** Llama 3.3

### Lưu ý quan trọng: hãy đọc cảnh báo về Llama 3.3 bên dưới — model này quá lớn đối với máy tính cá nhân! Hãy sử dụng llama3.2; một số học viên đã bỏ sót cảnh báo này...

Chúng ta sẽ bắt đầu khóa học bằng cách cài đặt Ollama để bạn có thể thấy kết quả ngay lập tức!

1. Tải và cài đặt Ollama từ https://ollama.com — lưu ý rằng trên PC, bạn có thể cần quyền Administrator để quá trình cài đặt hoạt động đúng.
2. Trên PC, mở Command Prompt hoặc PowerShell: nhấn Win + R, nhập `cmd`, rồi nhấn Enter. Trên Mac, mở Terminal tại Applications > Utilities > Terminal.
3. Chạy `ollama run llama3.2`; với máy có cấu hình thấp hơn, hãy thử `ollama run llama3.2:1b`. **Xin lưu ý:** tránh sử dụng model llama3.3 mới nhất của Meta vì model này có 70B parameter, quá lớn đối với hầu hết máy tính cá nhân!  
4. Nếu lệnh trên không hoạt động, bạn có thể cần chạy `ollama serve` trong một cửa sổ PowerShell khác trên Windows hoặc Terminal khác trên Mac, rồi thử lại bước 3. Trên PC, bạn có thể cần chạy PowerShell với quyền Administrator.  
5. Nếu vẫn không hoạt động trên máy của bạn, tôi đã thiết lập một phiên bản chạy trên cloud. Phiên bản này sử dụng Google Colab; bạn cần có tài khoản Google để đăng nhập, nhưng có thể sử dụng miễn phí: https://colab.research.google.com/drive/1-_f5XZPsChvfU1sJ0QqCePtIuc55LSdu?usp=sharing

Nếu gặp bất kỳ vấn đề nào, hãy liên hệ với tôi!

## Lưu ý đặc biệt trước phần hướng dẫn Setup

Ở phần đầu khóa học, cụ thể là Ngày 2, tôi sẽ demo một sản phẩm rất thú vị và phổ biến có tên Claude Code. Đây là một AI coding tool tương tự Cursor, công cụ chúng ta sử dụng trong khóa học. Tôi chỉ giới thiệu Claude Code như một ví dụ về Agentic AI trong thực tế; đây không phải công cụ được giảng dạy trực tiếp trong khóa học, đặc biệt vì chúng ta đang làm việc với Cursor. Tuy nhiên, nếu muốn tự sử dụng Claude Code, bạn có thể xem [Quick Start guide của Anthropic tại đây](https://docs.claude.com/en/docs/claude-code/quickstart).

## Bây giờ, hãy chuyển sang phần hướng dẫn Setup

Sau khi hoàn thành dự án nhanh với Ollama và phần giới thiệu về giảng viên cùng khóa học, chúng ta sẽ bắt đầu thiết lập đầy đủ môi trường làm việc.  

Hy vọng tôi đã chuẩn bị các hướng dẫn đủ rõ ràng và chắc chắn để bạn có thể thực hiện thuận lợi. Tuy nhiên, hãy liên hệ ngay với tôi nếu gặp trở ngại:

Hướng dẫn setup: [Setup Instructions All Platforms](setup/SETUP-new.md)

### Lưu ý quan trọng về chi phí API — hoàn toàn không bắt buộc! Bạn không cần chi tiền nếu không muốn

Trong khóa học, tôi sẽ đề xuất bạn thử nghiệm các model hàng đầu, nằm ở tuyến đầu của sự phát triển AI, thường được gọi là Frontier model. Tôi cũng sẽ hướng dẫn bạn chạy open-source model bằng Google Colab. Các dịch vụ này có thể phát sinh chi phí, nhưng tôi sẽ giữ chi phí ở mức tối thiểu — thường chỉ vài cent mỗi lần. Tôi cũng sẽ cung cấp các lựa chọn thay thế nếu bạn không muốn sử dụng dịch vụ trả phí.

Hãy theo dõi mức sử dụng API để bảo đảm chi phí luôn nằm trong phạm vi bạn cảm thấy phù hợp; tôi đã cung cấp các liên kết ở phần dưới. Bạn không cần chi nhiều hơn vài USD cho toàn bộ khóa học. Một số AI provider như OpenAI yêu cầu mức nạp credit tối thiểu, chẳng hạn 5 USD hoặc giá trị tương đương theo đồng tiền địa phương. Chúng ta chỉ sử dụng một phần nhỏ trong số đó và bạn sẽ có nhiều cơ hội dùng phần credit còn lại cho dự án riêng. Trong Tuần 7, bạn có thể lựa chọn chi thêm một chút nếu đang hứng thú với quá trình học — cá nhân tôi chi khoảng 10 USD và rất hài lòng với kết quả! Tuy nhiên, việc này hoàn toàn không bắt buộc; điều quan trọng nhất là bạn tập trung vào việc học.

### Lựa chọn miễn phí thay cho API trả phí

Hãy xem [Guide 9](guides/09_ai_apis_and_ollama.ipynb) trong thư mục guides để tìm hiểu cách thực hiện chi tiết, kèm mã nguồn chính xác cho Ollama, Gemini, OpenRouter và nhiều dịch vụ khác!

### Cấu trúc của repository này

Repository có các thư mục tương ứng với từng “tuần”, đại diện cho các module của khóa học. Lộ trình sẽ kết thúc ở Tuần 8 với một giải pháp Agentic AI tự vận hành mạnh mẽ, kết hợp kiến thức từ nhiều tuần trước đó.    
Hãy làm theo hướng dẫn setup ở trên, sau đó mở thư mục Week 1 và sẵn sàng cho một hành trình đầy hứng thú.

### Phần quan trọng nhất

Phương châm của khóa học là: cách học tốt nhất là **THỰC HÀNH**. Tôi không gõ lại toàn bộ mã trong khóa học; thay vào đó, tôi chạy mã để bạn quan sát kết quả. Bạn nên thực hành cùng tôi hoặc tự làm sau mỗi bài giảng: chạy từng cell và kiểm tra các object để hiểu chi tiết điều gì đang diễn ra. Sau đó, hãy điều chỉnh mã và biến nó thành phiên bản của riêng bạn. Trong suốt khóa học có nhiều thử thách hấp dẫn dành cho bạn. Tôi rất hoan nghênh bạn gửi Pull Request chứa mã của mình — hãy xem hướng dẫn GitHub trong thư mục guides. Tôi có thể chia sẻ lời giải của bạn với những học viên khác để mọi người cùng theo dõi sự tiến bộ; ngoài ra, GitHub cũng sẽ ghi nhận đóng góp của bạn cho repository. Dù các dự án rất thú vị, mục tiêu trước tiên và quan trọng nhất của chúng vẫn là _giáo dục_: giúp bạn học những kỹ năng kinh doanh có thể áp dụng trực tiếp vào công việc.

## Từ Tuần 3, chúng ta cũng sẽ sử dụng Google Colab để chạy chương trình với GPU

Bạn có thể hoàn thành mọi dự án trong khóa học bằng free tier hoặc với chi phí tối thiểu. Cá nhân tôi đăng ký Colab Pro+ và rất thích dịch vụ này, nhưng bạn không bắt buộc phải sử dụng gói đó.

Hãy tìm hiểu về Google Colab và thiết lập tài khoản Google nếu bạn chưa có [tại đây](https://colab.research.google.com/).

Các liên kết Colab nằm trong thư mục Week 3 và Week 7. Khi mở lab của từng ngày, bạn sẽ thấy liên kết trực tiếp đến Colab.

### Theo dõi chi phí API

Bạn có thể giữ chi phí API ở mức rất thấp trong suốt khóa học. Hãy theo dõi chi phí trên các dashboard: [tại đây](https://platform.openai.com/usage) đối với OpenAI và [tại đây](https://console.anthropic.com/settings/cost) đối với Anthropic.

Chi phí cho các bài tập trong khóa học luôn ở mức khá thấp. Tuy nhiên, nếu muốn giảm chi phí xuống mức tối thiểu, hãy luôn chọn phiên bản rẻ nhất của các model:

1. Với OpenAI: luôn sử dụng model `gpt-4.1-nano` trong mã nguồn.
2. Với Anthropic: luôn sử dụng model `claude-3-haiku-20240307` trong mã nguồn thay cho các Claude model khác.
3. Trong Tuần 7, hãy chú ý hướng dẫn của tôi về cách sử dụng dataset có chi phí thấp hơn.

Hãy nhắn cho tôi hoặc gửi email đến ed@edwarddonner.com nếu hướng dẫn không hoạt động hoặc nếu tôi có thể hỗ trợ bất kỳ điều gì. Tôi rất mong được nghe về quá trình học của bạn.

<table style="margin: 0; text-align: left;">
    <tr>
        <td style="width: 150px; height: 150px; vertical-align: middle;">
            <img src="assets/resources.jpg" width="150" height="150" style="display: block;" />
        </td>
        <td>
            <h2 style="color:#f71;">Các tài nguyên khác</h2>
            <span style="color:#f71;">Tôi đã tổng hợp một trang web chứa các tài nguyên hữu ích cho khóa học, bao gồm liên kết đến toàn bộ slide.<br/>
            <a href="https://edwarddonner.com/2024/11/13/llm-engineering-resources/">https://edwarddonner.com/2024/11/13/llm-engineering-resources/</a><br/>
            Hãy lưu trang này vào bookmark; tôi sẽ tiếp tục bổ sung các liên kết hữu ích theo thời gian.
            </span>
        </td>
    </tr>
</table>
