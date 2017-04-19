## What does the error `expects import "go.uber.org/zap"` mean?
Either zap was installed incorrectly or you're referencing the wrong package name in your code.

Zap's source code happens to be hosted on GitHub, but the [import path](https://golang.org/cmd/go/#hdr-Remote_import_paths) is `go.uber.org/zap`. This gives us, the project maintainers, the freedom to move the source code if necessary. However, it means that you need to take a little care when installing and using the package.

The [[User Guide]] goes into more detail, but the short version is simple: install zap with `go get -u go.uber.org/zap`, and always import it in your code with `import "go.uber.org/zap"`. Your code shouldn't contain *any* references to `github.com/uber-go/zap`.

## Why aren't the Logger and SugaredLogger interfaces?
Go's interfaces are great, but they're not a good fit for zap's top-level `Logger` and `SugaredLogger` types.

First, making the loggers interfaces doesn't actually make it easy to swap implementations later. The `Logger` directly references many other zap types, such as `zapcore.Field` and `zapcore.CheckedEntry`. This means that any implementation of the interface must still take a direct dependency on zap. Since the `SugaredLogger` treats `zapcore.Field`, `zapcore.ObjectMarshaler`, and `zapcore.ArrayMarshaler` specially, it's also closely tied to zap. In general, interfaces are most useful when they're small and reference only types from the standard library.

Second, interfaces are rigid - *any* change requires releasing a new major version, since it breaks all third-party implementations. Keeping the `Logger` and `SugaredLogger` concrete types lets us add methods without introducing breaking changes.

Since we can implement (TODO - pick up here!)



## Does zap support rotating log files?