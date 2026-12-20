简单的 DNS 修改 Record 的包。 [https://DNSpod.cn](https://DNSpod.cn)。支持 callback & Promise & async/await。

> 本仓库为 wm-ddns 的修复维护仓库，与主仓库同步（含请求日志脱敏等安全修复）。

## 版本说明（3.x）

当前版本为 TypeScript 重写的 3.x，入口为 `target/index.js`（`npm run build` 由 `src/` 编译产出），导出 `DnsPod` / `DnsPodDomain` / `DnsPodRecord`，接口全部为 Promise/async-await 风格。下文「用法」及之后的 callback 风格 API 文档对应 2.x 旧版接口，仅作参考保留。

### 3.x 快速开始

```javascript
const { DnsPod } = require('wm-ddns');

// 使用 DNSPod API Token 鉴权（推荐，不要用账户密码）
const dns = DnsPod.auth(loginId, loginToken);

async function main () {
  const domain = dns.domain('example.com');
  await domain.sync();          // 同步域名信息
  await domain.syncRecords();   // 同步解析记录

  // 将指定子域名记录更新为本地公网 IP（DDNS）
  await domain.ddns('name', 'home');

  // 其他：createRecord / queryRecordByName / updateRecord / deleteRecord / setRemark / setStatus
}

main();
```

公网 IP 默认通过 HTTPS（icanhazip.com）获取，可用 `dns.setGetIpFunction(fn)` 自定义。

### 构建与测试

```bash
npm install
npm run build   # tsc 编译 src/ -> target/
```

`src/test.ts` 为接口联调脚本，凭据从 `src/test/account.json` 读取：复制 `src/test/account.json.default` 为 `account.json` 并填入自己的 `loginId` / `loginToken` / `domain`。`account.json` 已被 .gitignore 忽略，**严禁提交真实凭据**。

### 安全注意事项

- 请求日志中的 `login_token` 已做脱敏（打印为 `***`），避免凭据泄露到日志；请勿自行改回明文打印。
- 推荐使用 DNSPod API Token（loginId + loginToken）鉴权，token 仅在申请成功时显示一次，妥善保管。
- 任何真实账号、密码、token 只放在未跟踪的本地文件（如 `src/test/account.json`）中，不要写入被跟踪文件或提交到仓库。

## 用法（2.x 旧版接口）

```
const DDNS = require('wm-ddns');
const domain = new DDNS('email', 'passwd', 'domain.com'); // 旧版本鉴权
const newDomain = new DDNS('domain.com', { loginToken: '', loginId: '' });
```
> 目前 DNSpod 已经不推荐用账户密码进行鉴权，而是申请一套鉴权。
>
> 鉴权包含 token 和 id 两部分。 token 只有在申请成功显示一次。

### DNSDomain 对象

domai 对象

Examples:
```javascript
const DDns = require('wm-ddns');
const domain = new DDns('email', 'passwd', 'domain.com');

domain.create("@", "A", '127.0.0.1', function(err, record) {
	// ..
});

```


#### domain.createRecord(subDomain, recordType, value, [options], callback)

create record

* `subDomain` sub-domain, default `@`
* `recordType` record type.like `A`, `CANME`
* `value` record value.
* `options` optional params
	* `MX`
	* `recordLine` default `默认`
	* `recordLineId`
	* `ttl`
	* `status`
	* `weight`
* `callback`
	* `err`
	* `record` record object

#### domain.recordList([offset, length], callback)

get records by page

* `offset` default 0
* `length` defualt 300
* `callback`
	* `err` err
	* `record-list` records list

#### domain.recordByName(subDomain, callback, json)

get record by name

* `subDomain` sub-domain
* `callback`
	* `err`
	* `record` record object
* `json` default false.if true, callback json.

#### domain.recordById(recordId, callback, json)

get record by record id

* `recordId` record id
* `callback`
	* `err`
	* `record` record object
* `json` default false.if value is true, it will callback a json.

#### domain.recordByKeyword(keyword, [offset, length], callback)

get record by keyword.

* `keyword` keyword
* `callback`
	* `err`
	* `record` record object
* `json` default false.if true, callback json.
* `callback`
	* `err`
	* `record` record object
#### domain.updateRecord(recordId, subDomain, value, [options, ]callback)
update record by recordId

* `recordId` recordId
* `subDomain` subDomain
* `value` value
* `options`
	* `mx`
	* `recordLine` default `默认`
	* `recordLineId`
	* `ttl`
	* `status`
	* `weight`
* `callback`
	* `err`
	* `record` record object

#### domain.updateRecordByName(subDomain, recordType, value, [options, ]callback)
update record by subDomain

* `subDomain` subDomain
* `value` value
* `options`
	* `mx`
	* `recordLine` default `默认`
	* `recordLineId`
	* `ttl`
	* `status`
	* `weight`
* `callback`
	* `err`
	* `record` record object

#### domain.removeRecord(recordId, callback)
remove record

* `recordId` recordId

#### domain.ddns(value, callback)

* `value` value
* `callback`
	* `err`
	* `record` record object

#### domain.remark(remark, callback)

* `remark` remark value
* `callback`
	* `err`
	* `record` record object

#### domain.setStatus(status, callback)

* `status` status value
* `callback`
	* `err`
	* `record` record object

### Record

> DNS record
>
> DNS 记录

#### record.toJSON()

convert record object to json object;

#### record.clone(record)

clone record from another record

#### record.update(subDomain, recordType, value, options, callback)

update record info

* `subDomain` subDomain
* `recordType` `A`, `CNAME`, etc.
* `value` value
* `options`
	* `mx`
	* `recordLine` default `默认`
	* `recordLineId`
	* `ttl`
	* `status`
	* `weight`
* `callback`
	* `err`
	* `record` record object

#### record.setDns(value, callback)

update record dns

* `value` value
* `callback`
	* `err`
	* `record` record object

#### record.ddns(callback)

set value by local public ip.
get ip by `domain.getIP()`.

* `callback`
	* `err`
	* `record` record object

#### record.setRemark(remark, callback)

set remark.

* `remark` remark
* `callback`
	* `err`
	* `record` record object

#### record.setStatus(status, callback)

set status.

* `status` status
* `callback`
	* `err`
	* `record` record object



## Promise & async/await

> 支持 promise
>
> 通过 `util.promiseify()` 转换

```javascript
const DDNS = require('wm-ddns').DNSDomain;
const domain = new DDNS('email', 'passwd', 'domain.com'); // 旧版本鉴权
const newDomain = new DDNS('domain.com', { loginToken: '', loginId: '' }); //新版本鉴权

async done() {
    const record = await domain.createRecord('name', 'type', 'value');
    await domain.removeRecord(record.id);
}

done();
```

