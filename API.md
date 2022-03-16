### 1️⃣ Scrawling data
***

Scrawling each kind of ingredients information from Subway official home page.

|Function|Methond|URL|Response|
|--------|-------|---|--------|
|Show main sandwich ingredients|GET|/api/list/sandwich|{'all_sandwich': sandwiches}|
|Show bread|GET|/api/list/bread|{'all_bread': breads}|
|Show sauce|GET|/api/list/sauce|{'all_sauce': sauces}|
|Show cheese|GET|/api/list/cheese|{'all_cheese': cheese}|. 

<br><br>
  
### 2️⃣ Save Userchoice
***
Save User's sandwich combination in mongodb.

|Function|Methond|URL|Response|
|--------|-------|---|--------|
|Save Choice|POST|/menu|{'result': 'success'}|. 

<br><br>


### 3️⃣ Show my sandwich combination

***
You can see your own combination in check page.

|Function|Methond|URL|Response|
|--------|-------|---|--------|
|Show My Choice|GET|/check/check|{'all_mychoices': mychoices}|. 

<br><br>
### 4️⃣ Show Latest Combination

***

Show all latest sandwich combinations.
|Function|Methond|URL|Response|
|--------|-------|---|--------|
|Show New Choice|GET|/listing/list|{'all_mychoices': popular}|. 

<br><br>


### 5️⃣ Show the Best Sandwich Combination (TOP 10)

***

Show Top 10 sandwich combinations. (in the order of popularity)
|Function|Methond|URL|Response|
|--------|-------|---|--------|
|Show the best combination|GET|/listing/popular|{'all_popularchoices': popular}|. 

<br><br>



### 6️⃣ Click Like Button in the Lastest page

***
Response preference clicking by Like Button in the Lastest page.

|Function|Methond|URL|Response|
|--------|-------|---|--------|
|Click Like|POST|/listing/list/like|{'msg':'좋아요 완료!'}|. 

<br><br>

### 7️⃣ Click Like Button in the Best Sandwich Combination page

***
Response preference clicking by Like Button in the Best Sandwich Combination page.

|Function|Methond|URL|Response|
|--------|-------|---|--------|
|Click Like|POST|/listing/like|{'msg':'좋아요 완료!'}|. 

<br><br>