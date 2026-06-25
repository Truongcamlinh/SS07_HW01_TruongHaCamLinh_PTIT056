## BÀI 1: Phân tích & Lựa chọn Prompt

### 1. Đáp án lựa chọn: **Phương án B**

Phương án **B** là prompt tối ưu nhất vì mô tả rõ vai trò, yêu cầu kỹ thuật, dữ liệu đầu vào, đầu ra, logic xử lý, ràng buộc công nghệ và yêu cầu kiểm thử bằng Dry-run trước khi sinh code.

---

### 2. Vì sao phương án B tối ưu?

#### a. Input

Phương án B mô tả rõ đầu vào là:

* Một chuỗi XML.
* Mỗi giao dịch gồm các thẻ: `<id>`, `<amount>`, `<status>`.

Điều này giúp AI hiểu chính xác cấu trúc dữ liệu cần phân tích.

#### b. Processing

Prompt yêu cầu rõ các bước xử lý:

* Parse XML bằng thư viện có sẵn trong Java.
* Kiểm tra `id` không được null hoặc rỗng.
* Kiểm tra `amount > 0`.
* Nếu dữ liệu sai thì ném `InvalidTransactionException`.
* Nếu XML lỗi cú pháp thì phải xử lý an toàn.

Đây là phần quan trọng nhất vì bài toán không chỉ yêu cầu đọc XML mà còn phải kiểm tra dữ liệu biên.

#### c. Output

Prompt chỉ rõ đầu ra là:

```java
List<TransactionDTO>
```

và `TransactionDTO` là Java record:

```java
record TransactionDTO(String id, double amount, String status)
```

Điều này giúp AI sinh code đúng kiểu dữ liệu mong muốn.

#### d. Language

Phương án B ràng buộc rõ:

* Java 17.
* Dùng thư viện XML tích hợp sẵn của Java.
* Không phụ thuộc framework ngoài.

Nhờ đó code phù hợp với yêu cầu bài toán và dễ chạy trong môi trường chuẩn.

---

### 3. Kỹ thuật Dry-run CoT

Phương án B yêu cầu AI không viết code ngay mà phải:

1. Viết mã giả.
2. Chạy thử bằng tay với XML lỗi.
3. Sau đó mới sinh code hoàn chỉnh.

Cách này giúp giảm lỗi logic vì AI phải phân tích trước khi lập trình. Ví dụ, nếu XML thiếu thẻ đóng `</id>`, parser sẽ phát hiện lỗi cú pháp và chương trình có thể ném ra `InvalidTransactionException`.

---

### 4. Lý do loại trừ các phương án còn lại

#### Phương án A

Phương án A quá chung chung:

```text
"Viết hộ tôi một hàm Java đọc chuỗi XML giao dịch và trả về danh sách TransactionDTO. Hãy bắt các lỗi dữ liệu."
```

Nhược điểm:

* Không nói rõ Java phiên bản nào.
* Không mô tả cấu trúc XML.
* Không định nghĩa `TransactionDTO`.
* Không nêu rõ điều kiện dữ liệu hợp lệ.
* Không yêu cầu xử lý lỗi XML parsing cụ thể.
* Không có bước Dry-run để kiểm tra logic.

Vì vậy AI có thể sinh code thiếu kiểm tra biên hoặc xử lý lỗi không đầy đủ.

#### Phương án C

Phương án C không phù hợp với đề bài:

```text
"Hãy viết một class Java sử dụng Java Stream API song song và Spring XML Reader để đọc chuỗi XML giao dịch với hiệu năng cực cao, bỏ qua các dòng lỗi và lưu thẳng vào database."
```

Nhược điểm:

* Yêu cầu dùng Spring XML Reader, trong khi đề bài chỉ cần Java 17.
* Dùng Stream song song là không cần thiết.
* “Bỏ qua các dòng lỗi” trái với yêu cầu phải ném `InvalidTransactionException`.
* “Lưu thẳng vào database” nằm ngoài phạm vi đề bài.
* Có nguy cơ làm sai logic nghiệp vụ vì giao dịch lỗi không được báo lỗi.

Vì vậy phương án C bị lệch yêu cầu nghiêm trọng.

---

## 5. Mã nguồn Java hoàn chỉnh

```java
import org.w3c.dom.Document;
import org.w3c.dom.Element;
import org.w3c.dom.NodeList;
import org.xml.sax.InputSource;
import org.xml.sax.SAXException;

import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import javax.xml.parsers.ParserConfigurationException;
import java.io.StringReader;
import java.util.ArrayList;
import java.util.List;

public class TransactionXmlParser {

    public static List<TransactionDTO> parseTransactions(String xml) {
        if (xml == null || xml.isBlank()) {
            throw new InvalidTransactionException("XML input must not be null or blank");
        }

        try {
            DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();

            // Chống XXE attack khi parse XML
            factory.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true);
            factory.setFeature("http://xml.org/sax/features/external-general-entities", false);
            factory.setFeature("http://xml.org/sax/features/external-parameter-entities", false);
            factory.setExpandEntityReferences(false);

            DocumentBuilder builder = factory.newDocumentBuilder();
            Document document = builder.parse(new InputSource(new StringReader(xml)));
            document.getDocumentElement().normalize();

            NodeList transactionNodes = document.getElementsByTagName("transaction");
            List<TransactionDTO> transactions = new ArrayList<>();

            for (int i = 0; i < transactionNodes.getLength(); i++) {
                Element transactionElement = (Element) transactionNodes.item(i);

                String id = getTextContent(transactionElement, "id");
                String amountText = getTextContent(transactionElement, "amount");
                String status = getTextContent(transactionElement, "status");

                if (id == null || id.isBlank()) {
                    throw new InvalidTransactionException("Transaction id must not be null or blank");
                }

                double amount;
                try {
                    amount = Double.parseDouble(amountText);
                } catch (NumberFormatException e) {
                    throw new InvalidTransactionException("Transaction amount must be a valid number", e);
                }

                if (amount <= 0) {
                    throw new InvalidTransactionException("Transaction amount must be greater than 0");
                }

                transactions.add(new TransactionDTO(id, amount, status));
            }

            return transactions;

        } catch (ParserConfigurationException | SAXException e) {
            throw new InvalidTransactionException("Invalid XML format", e);
        } catch (Exception e) {
            if (e instanceof InvalidTransactionException) {
                throw (InvalidTransactionException) e;
            }
            throw new InvalidTransactionException("Failed to parse transaction XML", e);
        }
    }

    private static String getTextContent(Element parent, String tagName) {
        NodeList nodes = parent.getElementsByTagName(tagName);

        if (nodes.getLength() == 0 || nodes.item(0) == null) {
            return null;
        }

        return nodes.item(0).getTextContent();
    }
}

record TransactionDTO(String id, double amount, String status) {
}

class InvalidTransactionException extends RuntimeException {
    public InvalidTransactionException(String message) {
        super(message);
    }

    public InvalidTransactionException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

---

### 6. Kết luận

Phương án **B** là lựa chọn tốt nhất vì có đầy đủ bốn thành phần kỹ thuật quan trọng: **Input, Processing, Output, Language**. Ngoài ra, prompt còn yêu cầu Dry-run trước khi viết code, giúp AI kiểm tra được lỗi XML Parsing và dữ liệu biên trước khi sinh mã nguồn.
