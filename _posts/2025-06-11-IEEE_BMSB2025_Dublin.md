---
layout: post
category: talk
title: "ATSC 3.0 STLTP Distribution over Multicast-Unsupported VPN @ IEEE BMSB 2025"
slides: "https://drive.google.com/file/d/1f_sEdeYaDRjJ31MLFfScdsL-Fcb8pIet/preview"
homepage: "https://www.eeng.dcu.ie/~bmsb2025/program.html"
info:
  학회: "The 20th IEEE International Symposium on Broadband Multimedia Systems and Broadcasting (IEEE BMSB 2025)"
  세션: "Session 1A: Next Generation TV"
  일시: "2025년 6월 11일(수) 10:30–12:30"
  장소: "Dublin City University (Polaris Building FTG13), Dublin, Ireland"
  발표: "제1저자 구두 발표"
---

멀티캐스트를 지원하지 않는 VPN 위에서 ATSC 3.0 STLTP를 안정적으로 분배하는 방법을 발표했다.

## 주요 내용

- 장거리 마이크로웨이브 STL 구간(전주-노고단 63km, 흑성-원효봉 55km)의 간헐 페이딩으로 인한 STLTP 분배 손실 문제 분석
- 멀티캐스트를 지원하지 않는 ISP VPN/공중망 위에서 ATSC 3.0 STLTP를 안정 전송하는 두 가지 기법 실증: SRT(Secure Reliable Transport)와 GRE 터널링(RFC 2784)
- SRT는 ARQ 버퍼로 최소 120ms 추가 지연(SFN 총지연 600ms 요건 내 수용), GRE는 추가 지연 없이 멀티캐스트 직접 수신 및 자동 절체 확인
- 전용 임대회선 대비 저비용 공중망 활용으로 M/W 보완 및 저전력 TVR 지역 확장 가능성 제시

## 공저 발표

- *Performance Comparison of Different Antenna Types for Diversity Reception in SFN Environments* (ETRI·KBS 공동)
- *Implementation and Field Verification of ATSC 3.0 Channel Bonding* (ETRI 공동)

![IEEE BMSB 2025 발표](/images/BMSB2025_Dublin.jpg)
