#微信登录
wx:
  mp:
    appId: wx****
    secret: *
    config-storage:
      http-client-type: httpclient
      type: redistemplate
      key-prefix: wx
      redis:
        host: 127.0.0.1
        password: 123456
        port: 6379