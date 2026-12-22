---
layout: post
category: article
title: "KBS1 UHD 채널 재난정보 부가서비스(IBB App) 개발 @ 방송과기술 2020년 5월호"
manuscript: "http://tech.kobeta.com/wp-content/uploads/2020/05/29305.pdf"
info:
  매체: "한국방송기술인연합회 [『방송과기술』 2020년 5월호(Vol. 293)](http://tech.kobeta.com/%EB%B0%A9%EC%86%A1%EA%B3%BC%EA%B8%B0%EC%88%A0-2020%EB%85%84-5%EC%9B%94%ED%98%B8vol-293/)"
  저자: "정다운, 남진솔, 이우형, 전성호, 이병호 (KBS 미디어송출부)"
---

국내 IBB 표준을 바탕으로 재난정보 앱을 개발해 본방송에 적용한 과정을 공유한 글이다.

KBS에서는 코로나19 확산 억제를 위해 정확한 정보를 신속하게 전파하기 위한 창구로 IBB 앱을 개발하고 수도권은 4월 6일, 광역시권은 4월 13일부터 서비스를 KBS 1TV를 통해 개시하였다. 지상파 UHD 방송은 IP(Internet Protocol) 기반의 ATSC 3.0 표준을 채택함으로써 ‘방송망(Broadcast)’과 ‘통신망(Broadband)’ 연동이 쉬운데, 특히 국내에서는 TTA ‘지상파 UHD IBB 서비스’ 표준에서 방송망과 통신망을 연동하는 기술을 규정하고 있다.  본 원고는 국내 IBB 표준을 기반으로 개발하고 실제 본방송에 적용한 서비스 개발 내용을 공유하고자 한다.

![그림 1](/images/KOBETA_202005_1.jpg)

![그림 2](/images/KOBETA_202005_2.jpg)

![그림 3](/images/KOBETA_202005_3.jpg)

※ IBB(Integrated Broadcast Broadband)는 사용자가 지상파 UHD 실시간 방송을 시청하면서, 방송망(Broadcast)과 브로드밴드(Broadband)를 통해 풍성한 부가 서비스를 제공하기 위한 서비스 표준임.

## 관련 글

- 월간 방송과기술 [[인터뷰] KBS UHD 양방향 IBB 부가서비스, 현황과 전망](http://tech.kobeta.com/%EC%9D%B8%ED%84%B0%EB%B7%B0-kbs-uhd-%EC%96%91%EB%B0%A9%ED%96%A5-ibb-%EB%B6%80%EA%B0%80%EC%84%9C%EB%B9%84%EC%8A%A4-%ED%98%84%ED%99%A9%EA%B3%BC-%EC%A0%84%EB%A7%9D/)

## 이 원고를 인용한 자료

- 월간 방송과기술 (2021.04.06.) [세컨드 스크린 서비스 현황과 활성화 방안](http://tech.kobeta.com/%ec%84%b8%ec%bb%a8%eb%93%9c-%ec%8a%a4%ed%81%ac%eb%a6%b0-%ec%84%9c%eb%b9%84%ec%8a%a4-%ed%98%84%ed%99%a9%ea%b3%bc-%ed%99%9c%ec%84%b1%ed%99%94-%eb%b0%a9%ec%95%88/)
