### 1️⃣ Scrawling data
***

Scrawling each kind of ingredients information from Subway official home page.

|Function|Methond|URL|Response|
|--------|-------|---|--------|
|Show main sandwich ingredients|GET|/api/list/sandwich|{'all_sandwich': sandwiches}|
|Show bread|GET|/api/list/bread|{'all_bread': breads}|
|Show sauce|GET|/api/list/sauce|{'all_sauce': sauces}|
|Show cheese|GET|/api/list/cheese|{'all_cheese': cheese}|  
  

</br></br>


### 2️⃣ Save Userchoice
***

You can see your own combination in check page.
|Function|Methond|URL|Response|
|--------|-------|---|--------|
|Save Choice|POST|/menu|{'result': 'success'}|




### 3️⃣ Show my sandwich combination

***

|Function|Methond|URL|Response|
|--------|-------|---|--------|
|Show My Choice|GET|/check/check|{'all_mychoices': mychoices}|



### 4️⃣ Show Latest Combination

***

|Function|Methond|URL|Response|
|--------|-------|---|--------|
|Show New Choice|GET|/listing/list|{'all_mychoices': popular}|



### 5️⃣ Show the Best Sandwich Combination (TOP 10)

***

|Function|Methond|URL|Response|
|--------|-------|---|--------|
|Show the best combination|GET|/listing/popular|{'all_popularchoices': popular}|



### 6️⃣ Click Like Button in /listing/popular page

***

|Function|Methond|URL|Response|
|--------|-------|---|--------|
|Click Like|POST|/listing/like|{'msg':'좋아요 완료!'}|



### 7️⃣ Click Like Button in /listing/list/like page

***

|Function|Methond|URL|Response|
|--------|-------|---|--------|
|Click Like|POST|/listing/list/like|{'msg':'좋아요 완료!'}|