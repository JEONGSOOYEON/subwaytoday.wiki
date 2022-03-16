## 🔗 Flask
***
### Scrawling data<br>
Saving each ingredients data in the different mongodb collection.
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
// All functions has the same structure. (except url)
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

***


### Save Userchoice
Save user's own combination in userchoice db. <br> 
+ Saving data list: sandwich, bread, sauce, cheese, comment, sandwich img<br> 

Can choose many sauces, bring user's choice in **list**. <br>
Except sauce, user just can choose one of each category.<br>
Have to bring just img element from sandwich category,
make another name for the same sandwich as img_find.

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

***

### Show my combination<br>
You can see your own combination.
<details><summary>Click Me(python)</summary>

```python
@app.route('/check/check', methods=['GET'])
def last_page():
    mychoices = list(db.userchoice.find({}, {'_id': False}).sort("_id", -1).limit(1))
    return jsonify({'all_mychoices': mychoices})
```
</details>

<details><summary>Click Me(ajax)</summary>

```js
$(document).ready(function () {
  showResult();
});

function showResult() {
  $.ajax({
    type: "GET",
    url: "/check/check",
    data: {},
    success: function (response) {
      let recipes = response["all_mychoices"];
      for (let i = 0; i < recipes.length; i++) {
        let sandwich = recipes[i]["sandwich"];
        let bread = recipes[i]["bread"];
        let sauce = recipes[i]["sauce"];
        let cheese = recipes[i]["cheese"];
        let comment = recipes[i]["comment"];
        let img = recipes[i]["img"];

        let temp_html = ` <div style="position: absolute; left: 23vw; top: 3vw">
            <img
              class="img-title"
              id="img-title"
              src="../static/img/resultpage/제목.png"
            />
          </div>
          <div style="position: absolute; left: 25vw; top: 7vw">
            <img
              class="bar-title"
              id="bar-title"
              src="../static/img/resultpage/bar_title.png"
            />
          </div>

          <!--   바 -->
          <div style="position: absolute; left: 33vw; top: 15vw">
            <img
              class="bar-bread"
              id="bar-bread"
              src="../static/img/resultpage/bar_bread.png"
            />
          </div>
          <div style="position: absolute; left: 34.5vw; top: 20.5vw">
            <img
              class="bar-sauce"
              id="bar-sauce"
              src="../static/img/resultpage/bar_sauce.png"
            />
          </div>
          <div style="position: absolute; left: 34vw; top: 25vw">
            <img
              class="bar-cheese"
              id="bar-cheese"
              src="../static/img/resultpage/bar_cheese.png"
            />
          </div>

          <!--   샌드위치 -->

          <div
            id="menu"
            class="name-div"
            style="position: absolute; left: 6.9vw; top: 13vw"
          >
            <span class="name">[${sandwich}]</span>
          </div>
          <div
            id="bread"
            style="
              position: absolute;
              left: 45vw;
              top: 14.4vw;
              font-size: 1.8vw;
              font-weight: bold;
            "
          >
            ${bread}
          </div>
          <div
            id="sauce"
            style="
              position: absolute;
              left: 47vw;
              top: 20vw;
              font-size: 1.8vw;
              font-weight: bold;
              width: 26vw;
            "
          >
            ${sauce}
          </div>
          <div
            id="cheese"
            style="
              position: absolute;
              left: 43.8vw;
              top: 25.5vw;
              font-size: 1.8vw;
              font-weight: bold;
            "
          >
            ${cheese}
          </div>
          <div style="position: absolute; left: 8vw; top: 12vw">
            <img
              class="img-sdw"
              id="img-sdw"
              src="${img}"
            />
          </div>


          <!--   팁박스 -->

          <div style="position: absolute; left: 6.8vw; top: 30vw; z-index: +1;">
            <img
                    class="img-tip"
                    src="../static/img/resultpage/팁뱃지.png"
            />
          </div>

          <div class="input-tip" style="position: absolute; left: 12vw; top: 32vw">
          </div>

          <div id="input-tip" class="input-tip2" style="position: absolute; left: 12vw; top: 32.7vw; z-index: +1">
            <span>${comment}</span> </div>

          <!--   데코 오브젝트 -->


          <div style="position: absolute; left: 2vw; top: 6.5vw; z-index: +1;">
            <img
                    class="img-tape"
                    src="../static/img/resultpage/tape.png"
            />
          </div>

          <div style="position: absolute; left: 65vw; top: 27vw; z-index: +1;">
            <img
                    class="img-tape"
                    src="../static/img/resultpage/tape.png"
            />
          </div>`;
        $(".result-box").append(temp_html);
      }
    },
  });
}
```
</details>

***
### Show Latest Combination
Show all latest sandwich combinations.
<details><summary>Click Me(python)</summary>

```python
@app.route('/listing/list', methods=['GET'])
def mychoice_recent ():
    mychoices_recent = list(db.userchoice.find({}).sort("_id", -1))
    popular = json.loads(json_util.dumps(mychoices_recent))
    return jsonify({'all_mychoices': popular})
```
</details> 
<details><summary>Click Me(ajax)</summary>

```js
$(document).ready(function () {
  showRecent();
});

function showRecent() {
  $.ajax({
    type: "GET",
    url: "/listing/list",
    data: {},
    success: function (response) {
      let recent = response["all_mychoices"];
      for (let i = 0; i < recent.length; i++) {
        let id = recent[i]["_id"]["$oid"];
        let sandwich = recent[i]["sandwich"];
        let bread = recent[i]["bread"];
        let sauce = recent[i]["sauce"];
        let cheese = recent[i]["cheese"];
        let comment = recent[i]["comment"];
        let img = recent[i]["img"];
        let like = recent[i]["like"];

        // 여기에 최신순 탭 리스트에 들어갈 html뼈대 붙이면 됩니다
        let temp_html = `<div class="white-cards2">
        <div class="result-box" style="position: relative">
          <div style="position: absolute; left: 31vw; top: 5vw">
            <img
              class="bar-bread"
              id="bar-bread"
              src="../static/img/resultpage/bar_bread.png"
            />
          </div>
          <div style="position: absolute; left: 32vw; top: 11vw">
            <img
              class="bar-sauce"
              id="bar-sauce"
              src="../static/img/resultpage/bar_sauce.png"
            />
          </div>
          <div style="position: absolute; left: 31.5vw; top: 16vw">
            <img
              class="bar-cheese"
              id="bar-cheese"
              src="../static/img/resultpage/bar_cheese.png"
            />
          </div>

          <div
            id="menu"
            class="name-div"
            style="position: absolute; left: 4.5vw; top: 3vw"
          >
            <span class="name">${sandwich}</span>
          </div>
          <div
            id="bread"
            style="
              position: absolute;
              left: 43vw;
              top: 4.4vw;
              font-size: 2vw;
              font-weight: bold;
            "
          >
            ${bread}
          </div>
          <div
            id="sauce"
            style="
              position: absolute;
              left: 45vw;
              top: 11vw;
              font-size: 1.8vw;
              font-weight: bold;
            "
          >
            ${sauce}
          </div>
          <div
            id="cheese"
            style="
              position: absolute;
              left: 41vw;
              top: 16.5vw;
              font-size: 2vw;
              font-weight: bold;
            "
          >
            ${cheese}
          </div>
          <div style="position: absolute; left: 5vw; top: 2vw">
            <img
              class="img-sdw"
              id="img-sdw"
              src="${img}"
            />
          </div>

          <div style="position: absolute; left: 6vw; top: 19vw; z-index: +1;">
            <img
                    class="img-tip"
                    src="../static/img/resultpage/팁뱃지.png"
            />
          </div>

          <div class="input-tip" style="position: absolute; left: 8vw; top: 22vw">
          </div>
          <div id="input-tip" class="input-tip2" style="position: absolute; left: 8vw; top: 22.8vw">  
            <span>${comment}</span> 
          </div>

          <button onclick="likeSandwichRecent('${id}')"
                        style="position: absolute; top: 22vw; left: 66vw;"
                        class="btn-like"
                        id="btn-like"
                        type="submit"
                >
                    <img style="position: absolute; bottom: -2vw; left: -0.6vw;"
                            class="img-like"
                            src="../static/img/listpage/좋아요버튼2.png"/>
          </button>

          <div class="nb-like"
                    style="position: absolute; top: 23vw; left: 68.5vw; z-index: +1">
                    <span id="nb-like">${like}</span></div>
        </div>
      </div>`;

        $("#newSandwich").append(temp_html);
      }
    },
  });
}
```
</details> 

***
### Show the Best Sandwich Combination (TOP 10)
Show Top 10 sandwich combinations. (in the order of popularity)
<details><summary>Click Me(python)</summary>

```python
@app.route('/listing/popular', methods=['GET'])
def all_popular():
    popularchoices = list(db.userchoice.find({}).sort("like", -1).limit(10))
    popular = json.loads(json_util.dumps(popularchoices))
    return jsonify({'all_popularchoices': popular})
```
</details> 
<details><summary>Click Me(ajax)</summary>

```js
$(document).ready(function () {
  showPopular();
});

function showPopular() {
  $.ajax({
    type: "GET",
    url: "/listing/popular",
    data: {},
    success: function (response) {
      let recipes = response["all_popularchoices"];
      for (let i = 0; i < recipes.length; i++) {
        let id = recipes[i]["_id"]["$oid"];
        let sandwich = recipes[i]["sandwich"];
        let bread = recipes[i]["bread"];
        let sauce = recipes[i]["sauce"];
        let cheese = recipes[i]["cheese"];
        let comment = recipes[i]["comment"];
        let img = recipes[i]["img"];
        let like = recipes[i]["like"];
        let temp_html = `<div class="white-cards">
        <div class="result-box" style="position: relative">
          <div style="position: absolute; left: 31vw; top: 5vw">
            <img
              class="bar-bread"
              id="bar-bread"
              src="../static/img/resultpage/bar_bread.png"
            />
          </div>
          <div style="position: absolute; left: 32vw; top: 11vw">
            <img
              class="bar-sauce"
              id="bar-sauce"
              src="../static/img/resultpage/bar_sauce.png"
            />
          </div>
          <div style="position: absolute; left: 31.5vw; top: 16vw">
            <img
              class="bar-cheese"
              id="bar-cheese"
              src="../static/img/resultpage/bar_cheese.png"
            />
          </div>

          <div
            id="menu"
            class="name-div"
            style="position: absolute; left: 4.5vw; top: 3vw"
          >
            <span class="name">${sandwich}</span>
          </div>
          <div
            id="bread"
            style="
              position: absolute;
              left: 43vw;
              top: 4.4vw;
              font-size: 2vw;
              font-weight: bold;
            "
          >
            ${bread}
          </div>
          <div
            id="sauce"
            style="
              position: absolute;
              left: 45vw;
              top: 11vw;
              font-size: 1.8vw;
              font-weight: bold;
            "
          >
            ${sauce}
          </div>
          <div
            id="cheese"
            style="
              position: absolute;
              left: 41vw;
              top: 16.5vw;
              font-size: 2vw;
              font-weight: bold;
            "
          >
            ${cheese}
          </div>
          <div style="position: absolute; left: 5vw; top: 2vw">
            <img
              class="img-sdw"
              id="img-sdw"
              src="${img}"
            />
          </div>

          


          <div style="position: absolute; left: 6vw; top: 19vw; z-index: +1;">
            <img
                    class="img-tip"
                    src="../static/img/resultpage/팁뱃지.png"
            />
          </div>

          <div class="input-tip" style="position: absolute; left: 8vw; top: 22vw">
          </div>

          <div id="input-tip" class="input-tip2" style="position: absolute; left: 8vw; top: 22.8vw">  
            <span>${comment}</span> 
          </div>

          
          <button onclick="likeSandwich('${id}')"
                        style="position: absolute; top: 22vw; left: 66vw;"
                        class="btn-like"
                        id="btn-like"
                        type="submit"
                >
                    <img style="position: absolute; bottom: -2vw; left: -0.6vw;"
                            class="img-like"
                            src="../static/img/listpage/좋아요버튼2.png"/>
          </button>

          <div class="nb-like"
                    style="position: absolute; top: 23vw; left: 68.5vw; z-index: +1">
                    <span id="nb-like">${like}</span></div>
        </div>
      </div>`;

        $("#popularSandwich").append(temp_html);
      }
    },
  });
}
```
</details> 


***
### Click Like Button in the Lastest page
Response preference clicking by Like Button in the Lastest page.
<details><summary>Click Me(python)</summary>

```python
@app.route('/listing/like', methods=['POST'])
def like_sandwich():
    like_receive = request.form['like_give']
    target_id = db.userchoice.find_one({'_id':ObjectId(like_receive)})
    current_like = target_id['like']

    new_like = current_like + 1
    db.userchoice.update_one({'_id': ObjectId(like_receive)}, {'$set': {'like': new_like}})

    return jsonify({'msg':'좋아요 완료!'})
```
</details> 
<details><summary>Click Me(ajax)</summary>

```js
function likeSandwich(id) {
  $.ajax({
    type: "POST",
    url: "/listing/like",
    data: { like_give: id },
    success: function (response) {
      alert(response["msg"]);
      window.location.reload();
    },
  });
}
```
</details> 

***
### Click Like Button in the Best Sandwich Combination page
Response preference clicking by Like Button in the Best Sandwich Combination page.
<details><summary>Click Me(python)</summary>

```python
@app.route('/listing/list/like', methods=['POST'])
def like_sandwich_recent():
    like_receive = request.form['like_give']
    target_id = db.userchoice.find_one({'_id':ObjectId(like_receive)})
    current_like = target_id['like']

    new_like = current_like + 1
    db.userchoice.update_one({'_id': ObjectId(like_receive)}, {'$set': {'like': new_like}})

    return jsonify({'msg':'좋아요 완료!'})
```
</details> 
<details><summary>Click Me(ajax)</summary>

```js
function likeSandwichRecent(id) {
  $.ajax({
    type: "POST",
    url: "/listing/list/like",
    data: { like_give: id },
    success: function (response) {
      alert(response["msg"]);
      window.location.reload();
    },
  });
}
```
</details> 


