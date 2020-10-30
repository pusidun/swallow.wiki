# How to use

First, use micro `SWALLOW_LOG_GET` to get or create swallow::Logger object.

A default Logger named "root" was created in LoggerManager.

eg.

`SWALLOW_LOG_GET("root")` to get root logger object

`SWALLOW_LOG_GET("example")` to create logger object which name is "example"

Second, set formatter and appender to logger object.One logger object only has **ONE** logger level and **ONE** formater,but can set **MULTIPLE** appender.

```
  // FORMATTER
  auto fmt =
      std::make_shared<swallow::LogFormatter>("%f%T%l%T%d%T%p%T%r%T%c %m%n");

  /* add stdout appender */
  auto stdoutappender = std::make_shared<swallow::StdoutLogAppender>();
  stdoutappender->setFormatter(fmt);
  stdoutappender->setLevel(swallow::LogLevel::DEBUG);
  logger->addAppender(stdoutappender);

  /* add file appender */
  auto file_appender =
      std::make_shared<swallow::AsyncFileLogAppender>("./log.txt");
  file_appender->setFormatter(fmt);
  file_appender->setLevel(swallow::LogLevel::DEBUG);
  logger->addAppender(file_appender);
```

OK,all things done.You would you logger through micros with streams.
```
SWALLOW_LOG_INFO(logger) << "Hello Logger!";
```
