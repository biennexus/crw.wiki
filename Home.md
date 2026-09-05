Welcome to the crw wiki!
Một dự án crawler siêu nhẹ và chính xác bóc tách thông tin hơn Firecrawl cho AI Agent
Nếu bạn đang xây dựng AI Agent cần tìm kiếm, đọc và thu thập dữ liệu web, fastCRW là một dự án rất đáng chú ý.
fastCRW được viết bằng Rust, cung cấp API thống nhất để search, scrape, map, crawl, extract và monitor website, đồng thời có MCP Server để kết nối trực tiếp với Claude Code, Codex, Cursor, Cline… 
Điểm nổi bật
* Một API cho toàn bộ web data: URL → Markdown, HTML hoặc JSON có cấu trúc.
* Tương thích Firecrawl API, giúp chuyển đổi ứng dụng hiện có dễ dàng.
* MCP tích hợp sẵn để AI Agent có thể tự tìm kiếm và đọc website.
* Agent Skills cho từng tác vụ như search, scrape, crawl, extract, research…
* Cực nhẹ: binary đơn, khoảng 6 MB RAM theo thông tin dự án.
* Self-host hoặc dùng cloud, cùng một engine và API.
* Hỗ trợ xử lý các website động thông qua HTTP/CDP rendering.
* Có cơ chế crawl bất đồng bộ, sitemap và tôn trọng robots.txt mặc định. 
Đặc biệt, kiến trúc được tách thành các module renderer, extract, crawl, server, mcp và cli, giúp dự án vừa nhẹ vừa dễ mở rộng. 
Vì sao đáng chú ý?
fastCRW hướng tới một vấn đề rất quan trọng của AI Agent: AI không chỉ cần model mạnh mà còn cần khả năng tiếp cận dữ liệu web đáng tin cậy.
Thay vì mỗi Agent phải tự viết crawler, xử lý HTML, JavaScript, sitemap hay MCP integration, fastCRW cung cấp toàn bộ lớp web-data infrastructure phía dưới.
Dự án hiện đã có phiên bản v0.32.0, với nhiều cải tiến cho MCP và renderer. 
Một lựa chọn rất đáng thử nếu bạn muốn xây dựng AI Agent có khả năng “đi ra Internet”, tự tìm kiếm, đọc và thu thập dữ liệu — nhưng vẫn muốn kiểm soát hạ tầng bằng mã nguồn mở.