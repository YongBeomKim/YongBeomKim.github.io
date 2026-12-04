---
layout: blog
title: (Obsidian) 동기화 설정
tags:
- obsidian
---

Obsidian 은 유료 동기화 서비스를 제공합니다. 때문에 많은 개발자 분들이 커뮤니티 plugin 을 활용하여 동기화를 활용하고 있습니다. 이번 페이지에서는 커뮤니티 Plugin 을 활용한 Obsidian 동기화 방법에 대해서 살펴보겠습니다.

# 동기화 관련한 개념들 (동기화 시스템의 세 층 구조)
동기화 작업은 항상 세 개의 독립적인 층으로 구성되어 있습니다.

- `엔진 계층`은 기기 안에서 무엇을 올리고 무엇을 받을지, 충돌을 어떻게 합칠지를 결정하는 로직이다. obsidian-git, Self-hosted LiveSync, Remotely Save, 그리고 2026년에 등장한 Gitless 계열 플러그인이 여기에 속한다.

- `전송 계층`은 데이터가 실제로 오가는 저장소로, GitHub private repository, CouchDB, S3/R2, WebDAV, 기기 간 P2P가 해당한다.

- `런타임 계층`은 각 기기가 실제로 git 명령을 실행하는 방식이다. 데스크톱의 네이티브 git 바이너리, 모바일의 isomorphic-git(JavaScript 재구현), 별도 Git 클라이언트 앱, 서버 측 푸시가 여기에 해당한다.

`Git` 을 주요한 엔진으로 활용하는 경우, `Android` 환경에서 문제가 발생한다.

`Android` 에서 동기화가 불안정한 원인은 런타임 계층에 있다. Android와 iOS에서는 앱이 네이티브 git을 실행할 수 없어 엔진이 isomorphic-git으로 대체되는데, Obsidian 의 라이브러리 에서는 Git 프로토콜의 일부만 재현한 것이라 `1) SSH 인증을 지원하지 않고`, `2) 저장소 크기가 메모리에 제한`되며, `3) rebase 병합 전략과 서브모듈을 지원하지 않는다`. 플러그인 문서는 이 사실을 감추지 않고 그대로 적고 있다. ("SSH authentication is not supported", "Repo size is limited, because of memory restrictions", "Rebase merge strategy is not supported", "Submodules are not supported")

여기에 Obsidian 의 Android 런타임 제약이 겹쳐서 문제가 발생한다. Android WebView 의 V8 힙 한계는 기기마다 대략 `900 MB` 수준인데, 2,000개 마크다운 파일(약 32MB)만 있는 vault도 커뮤니티 플러그인 없이 인덱싱 과정에서 렌더러가 `OO Mb`으로 죽는 사례가 2026년 11월 보고되었다.

<figure class="align-center">
  <p style="text-align: center">
  <img width="820px" src="{{site.baseurl}}/assets/linux/">
  </p>
</figure>

Git 과 동기화 문제를 해결해 주는 Android 어플인 [GitSync](https://play.google.com/store/apps/details?id=com.viscouspot.gitsync) 를 활용합니다.

> Termux 에서 Git 을 활용하는 방법과, GitSync 앱을 활용하는 방법, `nightfall-yl/obsidian-third-party-sync` 를 활용하는 방법, 그리고 F-droid 의 Syncthing-fork 를 활용하여 Obsidian 을 동기화 하는 방법 비교
