## 🔗 Flask
***
### Scrawling data<br>
Saving each ingredients data in the different mongodb collection.
+ Collection name
  + a_sandwich
  + a_bread
  + a_sauce
  + a_sauce
<details><summary>Click Me(python)</summary>

```python
@app.route('/api/list/sandwich', methods=['GET'])
def all_sandwich():
    sandwiches = list(db.a_sandwich.find({}, {'_id': False}))
    return jsonify({'all_sandwich': sandwiches})
```
</details> 
<details><summary>Click Me(ajax)</summary>

```js
$(document).ready(function () {
  showSandwiches();
  showBreads();
  showSauces();
  showCheese();
});
// 샌드위치 조합 요청
function showSandwiches() {
  $.ajax({
    type: "GET",
    url: "api/list/sandwich",
    data: {},
    success: function (response) {
      let sandwiches = response["all_sandwich"];
      for (let i = 0; i < sandwiches.length; i++) {
        let img = sandwiches[i]["img"];
        let name = sandwiches[i]["name"];
        let calories = sandwiches[i]["calorie"];
        let summary = sandwiches[i]["summary"];

        let temp_html = `<div class="SandwichMenu">
                                  <div class="background">
                                      <div class="firstimg">
                                          <div class="top">
                                              <span class="topName">${summary}</span>
                                              <span>${calories}</span>
                                          </div>
                                          <img class="sandwichimg" src="${img}"/>
                                      </div>
                                  </div>
                                  <div>
                                      <button class="select" value="menu01">${name}</button>
                                  </div>
                              </div>
                              <script>
                              var sandwichLinks = document.querySelectorAll(".select");

                              function MenuSelect(main) {
                                var SandwichMenu = document.querySelector(".sandwich");
                                if (SandwichMenu) {
                                  SandwichMenu.classList.remove("sandwich");
                                }
                                this.classList.add("sandwich");
                                
                              }
                              
                              for (var i = 0; i < sandwichLinks.length; i++) {
                                sandwichLinks[i].addEventListener("click", MenuSelect);
                              }
                              </script>`;
        $("#tab1").append(temp_html);
      }
    },
  });
}
```
</details> 


### Save Userchoice
Save user's own combination in userchoice db. <br> 
+ Saving data list: sandwich, bread, sauce, cheese, comment, sandwich img<br> 


Can choose many sauces, bring user's choice in **list**. <br>
Except sauce, user just can choose one of each category.
<details><summary>Click Me(python)</summary>

```python
@app.route('/menu', methods=['POST'])
def menuPost():
    sandwich_receive = request.form['sandwich_give']
    bread_receive = request.form['bread_give']
    sauce_receive = request.form.getlist('sauce_give')
    cheese_receive = request.form['cheese_give']
    comment_receive = request.form['comment_give']
    img_find = request.form['find_give']
    user = db.a_sandwich.find_one({'name': img_find})['img']
    doc = {
        'sandwich': sandwich_receive,
        'bread': bread_receive,
        'sauce': sauce_receive,
        'cheese': cheese_receive,
        'comment': comment_receive,
        'img': user,
        'like': 0,
    }
    db.userchoice.insert_one(doc)
    return jsonify({'result': 'success'})
```
</details>

<details><summary>Click Me(ajax)</summary>

```js

const submitButton = document.querySelector(".total-btn");

function gogo() {
  let sauceArr = [];
  const sandwich = document.querySelector(".sandwich").innerText;
  const bread = document.querySelector(".bread").innerText;
  const cheese = document.querySelector(".cheese").innerText;
  const sauceAll = document.querySelectorAll(".sauce");
  let comment = $('#input-tip').val()


  for (let i = 0; i < sauceAll.length; i++) {
    let sauces = sauceAll[i].innerText;
    sauceArr.push(sauces);
  }

  console.log(sauceArr);

  $.ajax({
    type: "POST",
    url: "/menu",
    traditional: true,
    async: false,
    data: {
      find_give: sandwich,
      sandwich_give: sandwich,
      bread_give: bread,
      sauce_give: sauceArr,
      cheese_give: cheese,
      comment_give: comment
    },
    success: function (response) {
      // 성공하면
      if (response["result"] == "success") {

      }
    }
  });
location.replace('/check');
}

submitButton.addEventListener("click", gogo);
```
</details>



### Show my combination<br>
You can see your own combination.
<details><summary>Click Me</summary>

```python
@app.route('/check/check', methods=['GET'])
def last_page():
    mychoices = list(db.userchoice.find({}, {'_id': False}).sort("_id", -1).limit(1))
    return jsonify({'all_mychoices': mychoices})
```
</details>
