## CAID

### 获取CAID

开发者自己获取[CAID](https://www.china-caa.org/digital/caid/intro)。

### 配置SDK

配置SDK，SDK会自动上传CAID信息，整个生命周期只需设置一次即可。
建议开发者传入CAID更好的增加消耗。

```Objective-C
[[JyCAIDManager manager] configCAIDVersion:@"caid版本" andCAID:@"caid"];
```