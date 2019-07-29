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