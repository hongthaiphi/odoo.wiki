```bash
rm packpage.zip
rm -r packpage
mkdir packpage

cp *.py packpage/
```

```python
# Convert from CSV to pandas
    if flask.request.content_type == 'text/csv':
        raw_string = flask.request.data.decode('utf-8')
    else:
        return flask.Response(response='This predictor only supports CSV data', status=415, mimetype='text/plain')

    # print('Invoked with {} records'.format(raw_string))

    # Do the prediction

    result = predictor.predict(raw_string)
```