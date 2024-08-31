    String encType = request.getParameter("encrypt_type");
    String nonce = request.getParameter("nonce");
    String timestamp = request.getParameter("timestamp");
    String msgSignature = request.getParameter("msg_signature");
    String signature = request.getParameter("signature");
    String openid = request.getParameter("openid");
    log.info("接收微信请求：[openid=[{}], [openid=[{}],[signature=[{}], encType=[{}], msgSignature=[{}],"
      + " timestamp=[{}], nonce=[{}], requestBody=[{}] ",
      appid, openid, signature, encType, msgSignature, timestamp, nonce, requestBody);

      // 请求里面没有对应信息。
 //   if (!this.wxMpService.switchover(appid)) { //appid 
 //       throw new IllegalArgumentException(String.format("未找到对应appid=[%s]的配置，请核实！", appid));
 //    }

    if (!wxMpService.checkSignature(timestamp, nonce, signature)) {
      throw new IllegalArgumentException("非法请求，可能属于伪造的请求！");
    }
    return ResponseEntity.ok("");