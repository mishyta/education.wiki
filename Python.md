# Allure
***
* ## Config allure-result generate in code

```python
def pytest_configure(config):    
    config.option.allure_report_dir = ALLURE_RESULTS_DIR
    config.option.clean_alluredir = True/False
```