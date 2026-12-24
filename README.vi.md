<div align="center">

# Awesome MCP Testing [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**Danh sách tuyển chọn các công cụ để kiểm thử, đánh giá, xác thực và gỡ lỗi [MCP (Model Context Protocol)](https://modelcontextprotocol.io) server** — inspector, bộ conformance, khung đánh giá (eval), thư viện test theo từng ngôn ngữ, trình quét bảo mật và công thức CI.

[![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey.svg)](./LICENSE)

🌐 **[English](./README.md)** · **[🇻🇳 Tiếng Việt](./README.vi.md)**

</div>

---

> **Vì sao có danh sách này?** Đã có những list lớn về *server* MCP, về *client* MCP, và một list riêng cho *bảo mật* MCP — nhưng chưa có list nào trả lời đúng câu hỏi mà người xây server nào rồi cũng gặp: **"server MCP của tôi có thật sự đúng không, và làm sao giữ cho nó luôn đúng?"** List này gom công cụ để trả lời câu đó — từ smoke test bắt tay nhanh cho tới conformance đầy đủ theo spec, đánh giá ở mức agent, và CI. Mọi liên kết đều là dự án có thật, còn sống.

## Mục lục

- [Inspector & Trình gỡ lỗi](#inspector--trình-gỡ-lỗi)
- [Conformance & Kiểm thử giao thức](#conformance--kiểm-thử-giao-thức)
- [Đánh giá & Benchmark](#đánh-giá--benchmark)
- [Thư viện test tích hợp & đơn vị](#thư-viện-test-tích-hợp--đơn-vị)
- [Bảo mật & Quét lỗ hổng](#bảo-mật--quét-lỗ-hổng)
- [Kiểm tải & Hiệu năng](#kiểm-tải--hiệu-năng)
- [Tích hợp liên tục (CI)](#tích-hợp-liên-tục-ci)
- [Spec, Hướng dẫn & Bài viết](#spec-hướng-dẫn--bài-viết)
- [Các Awesome List liên quan](#các-awesome-list-liên-quan)
- [Đóng góp](#đóng-góp)

## Inspector & Trình gỡ lỗi

Công cụ tương tác để "sờ tận tay" một server — gọi tool, đọc resource, theo dõi luồng giao thức thô.

- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) — Công cụ kiểm thử trực quan **chính thức**: Web UI, CLI và TUI để gọi tool, đọc resource, chạy prompt và xem luồng thô qua stdio / SSE / streamable-HTTP. (TypeScript)
- [MCPJam Inspector](https://github.com/MCPJam/inspector) — Nền tảng mã nguồn mở để trò chuyện, kiểm tra và gỡ lỗi server/app MCP; còn chạy được test E2E, eval và kiểm tra OAuth. (TypeScript)

## Conformance & Kiểm thử giao thức

Server có tuân đúng phong bì JSON-RPC 2.0 và spec MCP không (bắt tay, schema `tools/list`, mã lỗi)?

- [MCP Conformance](https://github.com/modelcontextprotocol/conformance) — Bộ conformance **chính thức**; xác thực từng thông điệp JSON-RPC trên đường truyền theo JSON schema của spec ứng với phiên bản đã thương lượng. (TypeScript)
- [mcp-conformance](https://github.com/tuanone123/mcp-conformance) — CLI smoke test không phụ thuộc gói nào cho server Streamable-HTTP từ xa: kiểm bắt tay `initialize`, tính hợp lệ schema `tools/list`, `ping`, và xử lý lỗi JSON-RPC `-32601`, kèm mã thoát hợp với CI. (Node.js)
- [mcp-server-tester](https://github.com/steviec/mcp-server-tester) — CLI xác minh server MCP hoạt động đúng cả khi gọi trực tiếp lẫn qua agent, có kiểm giao thức và schema. (TypeScript)
- [mcp-validation](https://github.com/RHEcosystemAppEng/mcp-validation) — Trình xác thực kiểm định dạng JSON-RPC 2.0 và các trường bắt buộc, soi capability được khai báo, xuất báo cáo JSON (có thể phân tích bảo mật). (Python)

## Đánh giá & Benchmark

Ngoài chuyện đúng giao thức: LLM + server của bạn có thật sự hoàn thành được tác vụ không?

- [MCP-Bench](https://github.com/Accenture/mcp-bench) — Benchmark cho các agent LLM biết dùng tool trên những tác vụ thực tế phức tạp thông qua server MCP. (Python)
- [MCPBench](https://github.com/modelscope/MCPBench) — Benchmark đánh giá server MCP qua Web Search, Database Query và GAIA; hỗ trợ server local lẫn từ xa. (Python)
- [mcp-eval](https://github.com/lastmile-ai/mcp-eval) — Khung eval gọn nhẹ cho server MCP (dựng trên mcp-agent): kiểm cấu trúc kết hợp "LLM làm giám khảo", có metric qua OpenTelemetry. (Python)
- [get-mcp-found](https://github.com/ChrisWu132/get-mcp-found) — CLI, agent skill và GitHub Action chạy tác vụ thật bằng Claude Code và Codex để xem agent có tìm thấy và chọn server của bạn không, đồng thời kiểm tra tool theo quy định của thư mục Claude và ChatGPT. (JavaScript)

## Thư viện test tích hợp & đơn vị

Viết test tự động cho server bằng chính test runner của bạn. Các SDK chính thức có sẵn transport in-memory nên test chạy ngay trong tiến trình, không cần mạng.

- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) — SDK Python **chính thức**; client/transport in-memory của nó là nền tảng được khuyến nghị để test server tự động. (Python)
- [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) — SDK TypeScript **chính thức**; `InMemoryTransport` cho phép test tích hợp trong tiến trình, dưới một giây. (TypeScript)
- [FastMCP](https://github.com/jlowin/fastmcp) — Framework Python phổ biến để dựng server MCP; có sẵn `Client` in-memory cho unit test nhanh, tất định (xem [hướng dẫn test](https://gofastmcp.com/patterns/testing)). (Python)
- [mcp-test-client](https://github.com/crazyrabbitLTC/mcp-test-client) — Tiện ích test cung cấp giao diện để gọi tool trên server MCP và kiểm (assert) phản hồi. (TypeScript)

## Bảo mật & Quét lỗ hổng

Kiểm thử bảo mật là một mảng riêng — đây chỉ là con trỏ ngắn; xem list chuyên sâu [awesome-mcp-security](https://github.com/Puliczek/awesome-mcp-security).

- [mcp-scan](https://github.com/invariantlabs-ai/mcp-scan) — Trình quét/giám sát tĩnh và động cho kết nối MCP; phát hiện tool poisoning, "rug pull" (ghim tool) và quét mô tả tool. (Python)
- [MCP-Shield](https://github.com/riseandignite/mcp-shield) — Quét các server MCP đã cài để tìm tấn công tool-poisoning, kênh rò rỉ dữ liệu và leo thang cross-origin. (TypeScript)

## Kiểm tải & Hiệu năng

Chưa có trình kiểm tải "thuần MCP"; cách thực tế là bắn tải vào endpoint HTTP bằng công cụ tải tổng quát.

- [k6-mcp-server](https://github.com/QAInsights/k6-mcp-server) — Một server MCP bọc quanh Grafana **k6**; tham khảo tốt cho việc kiểm tải endpoint MCP HTTP. (Python)
- [grafana/run-k6-action](https://github.com/grafana/run-k6-action) — GitHub Action chính thức của Grafana để chạy kiểm tải k6 trong CI, áp dụng được cho endpoint MCP streamable-HTTP. (TypeScript)

## Tích hợp liên tục (CI)

Chưa có GitHub Action chuyên "test server MCP của tôi" được bảo trì — công thức thành thật là chạy một trong các CLI ở trên trong một job CI bình thường:

- Chạy smoke test nhanh mỗi lần push — ví dụ `npx mcp-conformance $MCP_URL` (fail build khi có hồi quy). Xem [ví dụ GitHub Actions](https://github.com/tuanone123/mcp-conformance#use-in-ci-github-actions).
- Viết script cho [MCP Inspector CLI](https://github.com/modelcontextprotocol/inspector) — `npx @modelcontextprotocol/inspector --cli …` được thiết kế cho CI và vòng phản hồi của agent.
- Chạy [mcp-server-tester](https://github.com/steviec/mcp-server-tester) hoặc bộ [MCP Conformance](https://github.com/modelcontextprotocol/conformance) chính thức để kiểm sâu hơn.

## Spec, Hướng dẫn & Bài viết

- [MCP Specification (mới nhất)](https://modelcontextprotocol.io/specification/latest) — Đặc tả giao thức chính tắc (JSON schema, SEP).
- [modelcontextprotocol/modelcontextprotocol](https://github.com/modelcontextprotocol/modelcontextprotocol) — Repo nguồn của spec và tài liệu.
- [Hướng dẫn MCP Inspector](https://modelcontextprotocol.io/docs/tools/inspector) — Hướng dẫn chính thức dùng Inspector.
- [Gỡ lỗi MCP](https://modelcontextprotocol.io/legacy/tools/debugging) — Hướng dẫn gỡ lỗi chính thức: logging, transport và các kiểu lỗi thường gặp.
- [Dựng một MCP server](https://modelcontextprotocol.io/docs/develop/build-server) — Hướng dẫn dựng server chính thức, có điểm chạm về test.
- [Hướng dẫn test FastMCP](https://gofastmcp.com/patterns/testing) — Cách viết unit/integration test in-memory cho server FastMCP.

## Các Awesome List liên quan

- [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) — List lớn, chính tắc về các server MCP.
- [awesome-mcp-clients](https://github.com/punkpeye/awesome-mcp-clients) — Tuyển chọn các client MCP.
- [awesome-mcp-devtools](https://github.com/punkpeye/awesome-mcp-devtools) — Dev tool, SDK và thư viện để dựng server MCP (list gần nhất).
- [awesome-mcp-security](https://github.com/Puliczek/awesome-mcp-security) — Tuyển chọn tài nguyên bảo mật MCP.

## Đóng góp

Hoan nghênh đóng góp — xem [CONTRIBUTING.md](./CONTRIBUTING.md). Tóm tắt: **dự án phải có thật và link phải sống**, đúng chủ đề *test/đánh giá/xác thực* server MCP, mỗi PR một mục, đặt đúng nhóm, kèm mô tả một dòng đúng sự thật.

## Giấy phép

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](./LICENSE) — phát hành theo [CC0 1.0 Universal](./LICENSE). Trong phạm vi luật cho phép, các đóng góp viên từ bỏ mọi quyền tác giả với danh sách này. Mỗi công cụ được liệt kê giữ **giấy phép riêng** — luôn kiểm tra nguồn trước khi dùng.
