<h3 align="center">Zeely уншигдаагүй Qpay таниулах</h3>

---

## 📝 Агуулга

- [Хуулганаас гүйлгээг нь шалгана ](#checkBaStmt)
- [Депозитоос нь гүйлгээн нь шалгана](#checkDpTxn)
- [QpayInvoice paid төлвийг болиулах](#updateQpayInvoice)
- [BaStmt төлөв болон TxnDesc update хийх](#updateBaStmt)
- [Дахин гүйлгээг хийх зорилгоор Message produce хийх](#produceSms)
- [Гүйлгээ хийгдсэн эсэхийг шалгах](#checkTxn)


## 🧐 Хуулганаас гүйлгээг нь шалгана<a name = "checkBaStmt"></a>
6/14 нд гүйлгээ нь орж ирээд амжилттай төлөвт шилжсэн байна.
![image](https://github.com/tanasoft1/knowbase/assets/55239217/04ed4e15-15a4-42a8-9f85-d89799064407)

## 🧐 Депозитоос нь гүйлгээн нь шалгана <a name = "checkDpTxn"></a>
Гэвч тухайн хүний deposit - руу ороогүй байна.
![image](https://github.com/tanasoft1/knowbase/assets/55239217/fb528be6-07e2-4bdf-a4e5-06fb01f4bd97)

## 🧐 QpayInvoice paid төлвийг болиулах <a name = "updateQpayInvoice"></a>

PaymentNo олох

![image](https://github.com/tanasoft1/knowbase/assets/55239217/19237a2c-df63-40a6-a0ab-3902db4d3c24)

```
update qpay."QpayInvoice" set "Paid" = false where "PaymentNo" = '40240614008550'
```


## 🧐 BaStmt төлөв болон TxnDesc update хийх <a name = "updateBaStmt"></a>
BankTxnDesc олох

![image](https://github.com/tanasoft1/knowbase/assets/55239217/baf56559-5fb0-4530-9162-352ba773a20f)

BaStmt талбаруудыг update хийх

```
update main."BaStmt" bs set "TxnDesc" = "BankTxnDesc", "Status" = 'NEW' where "BankTxnDesc" like '%qpay 440306045070088, QY40240614008550%'
```

## 🧐 Дахин гүйлгээг хийх зорилгоор Message produce хийх <a name = "produceSms"></a>

Message que

```
http://192.168.2.50:30238/#/queues/%2F/ba_stmt_txn_que
```

Produce хийх body 

```
{"StmtId": 3859650}
```
![image](https://github.com/tanasoft1/knowbase/assets/55239217/bc78aeec-f2cf-4557-8fb9-99a39abbc6aa)

## 🧐 Гүйлгээ хийгдсэн эсэхийг шалгах <a name = "checkTxn"></a>
![image](https://github.com/tanasoft1/knowbase/assets/55239217/018dec1e-6a86-4aa2-b214-60a50f765160)




