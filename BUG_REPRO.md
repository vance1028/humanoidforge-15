# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

请修复以下问题：序列化失败和死锁错误被包装后有时不重试，而普通业务错误只要文本中出现 serialization/deadlock 又会被误重试。

期望行为：重试判定必须沿错误链读取 PostgreSQL SQLSTATE，仅 40001 和 40P01 可重试。

请只修改必要的生产代码，不得新增、删除或修改测试文件，不得跳过测试或放宽断言。

修复后请确保相关既有功能不受影响。

## 含 Bug 版本

- 仓库：vance1028/humanoidforge-15
- 仓库地址：https://github.com/vance1028/humanoidforge-15.git
- parent SHA：e19c6aabd6d1637e31b815b2970057885d981839

## 复现步骤

```bash
git clone -- https://github.com/vance1028/humanoidforge-15.git bug-repro
cd bug-repro
git checkout --detach e19c6aabd6d1637e31b815b2970057885d981839
go test ./internal/repository -run "^TestTransactionRetryClassificationUsesPostgresCodes$" -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/repository -run "^TestTransactionRetryClassificationUsesPostgresCodes$" -count=1 -v
=== RUN   TestTransactionRetryClassificationUsesPostgresCodes
    transaction_policy_test.go:14: code 40001 was not retryable
--- FAIL: TestTransactionRetryClassificationUsesPostgresCodes (0.00s)
FAIL
FAIL	personal-robot-control/internal/repository	0.003s
FAIL

```

stderr：

```text
warning: internal/repository/transaction_policy_test.go has type 100755, expected 100644
warning: internal/repository/transaction_policy_test.go has type 100755, expected 100644

```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/repository -run "^TestTransactionRetryClassificationUsesPostgresCodes$" -count=1 -v
=== RUN   TestTransactionRetryClassificationUsesPostgresCodes
    transaction_policy_test.go:14: code 40001 was not retryable
--- FAIL: TestTransactionRetryClassificationUsesPostgresCodes (0.01s)
FAIL
FAIL	personal-robot-control/internal/repository	0.203s
FAIL

```

stderr：

```text
warning: internal/repository/transaction_policy_test.go has type 100755, expected 100644
warning: internal/repository/transaction_policy_test.go has type 100755, expected 100644

```

## 通过条件

修复后，重试判定必须沿错误链读取 PostgreSQL SQLSTATE，仅 40001 和 40P01 可重试。
定向验证 go test ./internal/repository -run '^TestTransactionRetryClassificationUsesPostgresCodes$' -count=1 -v 必须通过，相关包测试、go test ./... -count=1、go vet ./... 和 go build ./... 必须通过。
不得删除或跳过公开测试、降低断言强度或绕过目标业务逻辑。
