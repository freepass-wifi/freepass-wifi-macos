<p align="center"><img src="https://github.com/freepass-wifi/brand/raw/main/banner/freepass-wifi-banner.png" alt="freepass-wifi"></p>

[freepass-wifi](https://github.com/freepass-wifi/freepass-wifi)의 macOS 판입니다. 설치 방법과 동의 내용은 그곳에 있습니다.

## 동작

`KT_starbucks`와 `KT_starbucks_Secure`에 연결하면 macOS의 인증 페이지가 뜨지 않습니다. 그동안 버튼과 같은 요청을 보내 인터넷을 연결합니다.

처리에 실패하면 기본 브라우저로 인증 페이지를 엽니다.

다른 와이파이에서는 아무 요청도 보내지 않습니다.

로그는 `$(brew --prefix)/var/log/freepass-wifi.log`에 남습니다.

## 업데이트

```
brew upgrade freepass-wifi
freepass-wifi on
```

## 삭제

```
freepass-wifi off
brew uninstall freepass-wifi
```
