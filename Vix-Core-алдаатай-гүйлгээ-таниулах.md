<h3 align="center">Zeely уншигдаагүй Qpay таниулах</h3>

---

## 📝 Агуулга

- [Хуулганаас гүйлгээг нь шалгана ](#checkBaStmt)
- [Депозитоос нь гүйлгээн нь шалгана](#checkDpTxn)
- [Дахин гүйлгээг хийх зорилгоор request дуудах](#callRqst)
- [BaStmt төлөв update хийх](#updateBaStmt)
- [Гүйлгээ хийгдсэн эсэхийг шалгах](#checkTxn)


## 🧐 Хуулганаас гүйлгээг нь шалгана<a name = "checkBaStmt"></a>
6/14 нд гүйлгээ нь орж ирээд амжилттай төлөвт шилжсэн байна.
![image](https://github.com/tanasoft1/knowbase/assets/55239217/04ed4e15-15a4-42a8-9f85-d89799064407)

## 🧐 Депозитоос нь гүйлгээг нь шалгана <a name = "checkDpTxn"></a>
Гэвч тухайн хүний deposit - руу ороогүй байна.
![image](https://github.com/tanasoft1/knowbase/assets/55239217/fb528be6-07e2-4bdf-a4e5-06fb01f4bd97)


## 🧐 Дахин гүйлгээг хийх зорилгоор request дуудах <a name = "callRqst"></a>

Postman request
```
https://tanasoft.postman.co/workspace/VIX~edfd3e8e-ce7a-443d-8225-8356ad2c4caa/request/22942943-7456c817-d019-42b1-8716-ffb5dedc98f1?action=share&creator=23571620&ctx=documentation
```

Header company set хийх

<img width="807" alt="image" src="https://github.com/tanasoft1/knowbase/assets/55239217/bb41366f-525f-47ee-824f-9d6e253ef645">

Token set хийх

<img width="849" alt="image" src="https://github.com/tanasoft1/knowbase/assets/55239217/10e72227-4b5c-4429-aad4-87c891eddea0">


Body 

```
{
    "DpAcntNo": "821000697", -- Харилцагчийн депозит данс
    "IsQpay": false, -- QPay гүйлгээ эсэх
    "LnAcntNo": "721004187", -- Зээлийн дансны дугаар
    "NostroBaAcntNo": "4410001", -- Дотоодын ностро дансны дугаар /Lite, Oneclick, Easyloan дээр солих шаардлагагүй. Duulekh 2 ностротой тул аль дансруу нь тухайн гүйлгээ орж ирснээс шалтгаалан солино. /
    "TxnAmt": "309000.00000", -- Гүйлгээний дүн 
    "TxnDesc": "PYE721004187", -- PYE{{Зээлийн дансны дугаар}} - сунгах, PYL{{Зээлийн дансны дугаар}} - төлөх 
    "UserId": 0
} 
```

## 🧐 BaStmt төлөв update хийх <a name = "updateBaStmt"></a>

```
update main."BaStmt" set "Status" = 'SUCCESS' where "StmtId" = 123123

```

## 🧐 Гүйлгээ хийгдсэн эсэхийг шалгах <a name = "checkTxn"></a>
![image](https://github.com/tanasoft1/knowbase/assets/55239217/018dec1e-6a86-4aa2-b214-60a50f765160)




