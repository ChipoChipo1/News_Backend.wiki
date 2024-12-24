## 뉴스 데이터 api<br>
[news api](https://newsapi.org/)
- 할당량: 하루100건
- 제공: 150000개의 뉴스소스및 블로그에서 검색기능제공
- 제한
- 1개월 전 뉴스까지만 검색가능
- 뉴스 공표후 24시간 후 부터 검색가능 
### 사용법
엔드포인트
- /v2/everything
https://newsapi.org/v2/everything?q={검색어}&apiKey={키값}
- /v2/top-headlines
https://newsapi.org/v2/top-headlines?country={국가코드}&apiKey={키값}
- /v2/top-headlines/sources
https://newsapi.org/v2/top-headlines/sources?apiKey={키값}

GET https://newsapi.org/v2/top-headlines/sources?apiKey=API_KEY
https://newsapi.org/v2/everything?q={검색어}&apiKey={키값}

```
{
"status": "ok",
"totalResults": 7298,
-"articles": [
-{
-"source": {
"id": "wired",
"name": "Wired"
},
"author": "Makena Kelly, Joel Khalili",
"title": "The Crypto Industry Is Helping Trump Pick SEC Chair",
"description": "The president-elect's transition team is consulting with industry leaders as it vets potential replacements for outgoing chair Gary Gensler, sources tell WIRED.",
"url": "https://www.wired.com/story/crypto-candidates-front-runners-sec-race/",
"urlToImage": "https://media.wired.com/photos/6745db10e149b18ca8e2b8d8/191:100/w_1280,c_limit/GettyImages-93181618.jpg",
"publishedAt": "2024-11-26T16:23:34Z",
"content": "In July, at a bitcoin conference in Nashville, Tennessee, Trump pledged to fire Gensler if reelected, drawing perhaps the most raucous applause of the night. I will appoint an SEC chair who will buil… [+2635 chars]"
},
-{
-"source": {
"id": null,
"name": "Gizmodo.com"
},
"author": "Matthew Gault",
"title": "Bitcoin ATM Security Breach Compromised Social Security Numbers and Government IDs",
"description": "Byte Federal operates 1,200 Bitcoin ATMs in the U.S. A data breach comprised 58,000 customer's information.",
"url": "https://gizmodo.com/bitcoin-atm-security-breach-comprised-customers-price-of-bitcoin-2000537845",
"urlToImage": "https://gizmodo.com/app/uploads/2024/12/BitcoinATM.jpg",
"publishedAt": "2024-12-12T15:30:41Z",
"content": "A massive data breach hit Bitcoin ATM company Byte Federal, compromising user information including their social security number, transaction history, and even photographs. If youve done business wit… [+3733 chars]"
},
```

[딥서치 뉴스 api](https://news.deepsearch.com/)
- 서비스: 딥서치 뉴스 api 키
- 할당량 : 월 300건 무료
- 제공: 국내150곳 /해외 50곳 뉴스 검색기능

## Spring Batch
