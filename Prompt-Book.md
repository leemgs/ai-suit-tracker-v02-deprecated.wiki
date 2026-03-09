## Prompt 20060203.2158
* Claude 4.6 : ******
* ChatGPT 5.2: ****x
* Gemini 3 fast: **xxx
```
"$ wget https://github.com/leemgs/ai-law-suit-tracker-v02/issues/94" 명령을 수행하여
해당 웹사이트의 모든 내용을 fetch/crawl 하세요. 
그리고나서, fetch/crawl한 내용 전체를 기준으로

1) skip 이 포함된 행은 완전히 제외하고  
2) 모든 실행 시점의 데이터를 통합하며  
3) Dedup 이후 삭제된 항목이라도 skip 이 아니라면 포함하고  
4) 동일 제목/동일 도켓번호는 1건으로 병합하고  
5) 가장 최신 실행 기준으로 보완 정보(위험도, 소송사유 등)를 반영하고  
6) 원본 테이블 컬럼 구조를 절대 변경하지 말고  

아래 2개 테이블로 완전하게 출력하세요. 
1. 📰 News  
2. ⚖️ Cases (Courtlistener+RECAP)

누락이 없도록 전체 내용들을 스캔하여 재구성하세요. 
그리고, "가장 많이 반복된 키워드들"을 내림차순으로 최대 20개를 출력하세요. 

```