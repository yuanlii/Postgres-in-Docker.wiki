### Using Faker and random
install Faker:
```
$ pip install Faker
```

can also specify different providers, for example, if you need to generate test data in Chinese:
```
(venv) Yuanlii:Docker-hw liyuan$ faker -l zh_CN address
河北省兰州市沈河汪街o座 514304
```
More general usage of specifying localized provider:
```
-l {bg_BG,cs_CZ,...,zh_CN,zh_TW}: allows use of a localized provider
```
Can also specify internet provider:
```python
## add different providers
fake = Faker()
fake.add_provider(internet)
print(fake.ipv4_private())
```
More usage and commands can be access via [Faker offical documentation](https://faker.readthedocs.io/en/master/)

More Facker usage can be seen in this [tutorial](https://semaphoreci.com/community/tutorials/generating-fake-data-for-python-unit-tests-with-faker)

### Bulk load data to Postgresql using Python
- can see this [tutorial](https://www.mydatahack.com/how-to-bulk-load-data-into-postgresql-with-python/)


### MISC
pip freeze requirements.txt, also to reinstall all the dependencies using the following commands:
```
$ env1/bin/pip freeze > requirements.txt
$ env2/bin/pip install -r requirements.txt
```

Reference: 
Bulk load data into MySQL tables: [link](https://github.com/yuanlii/SI664-scripts/blob/master/scripts/input/sql/unesco_heritage_sites.sql);
Python naming convention - [link](https://www.python.org/dev/peps/pep-0008/#source-file-encoding);


