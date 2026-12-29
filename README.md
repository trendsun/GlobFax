# GlobFax 传真 API｜在线传真、云传真、国际传真接口与传真集成

**通过 REST API 完成传真接口集成，支持文件上传、传真任务提交、状态查询和 Webhook 回调。**

GlobFax 传真 API 是面向开发者的可编程云传真接口，可用于传真 API 调用、传真接口对接、在线传真发送、国际传真投递、批量传真、定时传真、传真自动化和发送状态查询。开发者可以通过标准 HTTP 请求上传文件、提交传真任务、查询任务及收件人状态，并通过 Webhook 接收状态变更事件，快速完成传真能力集成。

GlobFax Fax API is a programmable cloud fax API for developers who need fax integration, online fax, international fax, batch fax, scheduled fax, and fax automation. You can send fax via API by uploading documents, creating fax jobs, checking fax status and delivery status, and receiving webhook callbacks for status changes.

[GlobFax 官网](https://www.globfax.com)   ·   [API 文档](https://www.globfax.com/docs/guides/api-overview)

---

## 产品简介

GlobFax 传真 API 提供标准化的 REST 接口，帮助开发者将传真发送流程接入现有应用，实现文件上传、任务提交、批量发送、定时发送、状态查询和事件回调。

## 核心能力

- **传真 API / 传真接口：** 通过 REST API 以编程方式发送传真，适合传真集成和二次开发。
- **可编程传真：** 使用 HTTP 请求创建传真任务，将传真能力接入自有应用。
- **国际传真：** 支持使用国家区号提交国际传真号码。
- **云传真 / 在线传真：** 无需维护传真硬件，直接通过云端发送传真。
- **文件上传：** 支持 PDF、DOC、DOCX、TXT、JPG、PNG 等文件格式。
- **批量传真：** 一个传真任务可提交多个收件人，支持批量发送。
- **定时传真：** 可按业务需要安排未来发送时间。
- **传真自动化：** 将文档自动转换为传真任务，减少人工操作。
- **状态查询：** 支持任务级和收件人级发送状态查询。
- **Webhook 回调：** 自动接收传真状态变更、投递结果和失败事件。
- **接口认证：** 使用 API Key 和 API Secret 进行请求认证。

## 集成流程

1. 上传需要发送的文件，获取文件引用。
2. 提交传真任务，指定收件号码和文件引用。
3. 查询任务状态，或通过 Webhook 接收状态变更。
4. 根据发送结果进行后续业务处理。

## 快速示例

```bash
curl -X POST "https://api.globfax.com/api/v2/files/upload" \
  -H "X-API-Key: $API_KEY" \
  -H "X-API-Secret: $API_SECRET" \
  -F "file=@contract.pdf"
```

上传成功后，使用返回的文件引用创建传真任务：

```bash
curl -X POST "https://api.globfax.com/api/v2/faxes" \
  -H "X-API-Key: $API_KEY" \
  -H "X-API-Secret: $API_SECRET" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "客户合同",
    "file_refs": ["file_xxx"],
    "phone_numbers": ["8613812345678"]
  }'
```

## 相关链接

- [GlobFax 官网](https://www.globfax.com)
- [接口总览](https://www.globfax.com/docs/guides/api-overview)
- [资费说明](https://www.globfax.com/pricing)
- [联系我们](https://www.globfax.com/contact)

---

<div align="center">

**开始接入传真 API**

[查看 API 文档](https://www.globfax.com/docs/guides/api-overview)

</div>
