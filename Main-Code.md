## 🔗 Flask
***
### Scrawling data<br>
Using the same Flask GET grammar, saving each ingredients data in the different mongodb collection.
+ Collection name
  + a_sandwich
  + a_bread
  + a_sauce
  + a_sauce
<pre>
<code>
```python
@app.route('/api/list/sandwich', methods=['GET'])
def all_sandwich():
    sandwiches = list(db.a_sandwich.find({}, {'_id': False}))
    return jsonify({'all_sandwich': sandwiches})```
</code>
</pre>
<br>
### Save Userchoice