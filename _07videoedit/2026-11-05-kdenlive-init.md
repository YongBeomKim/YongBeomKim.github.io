---
layout: blog
title: (Kdenlive) 시작하기 
tags:
- kdenlive
---

Kdenlive 는 windows & MAC & Ubuntu 대부분의 환경에서 실행 가능한 Open-Source 비디오 편집도구 입니다. 이번에는 Kdenlive 의 기능설명과 간단한 조작 방법에 대하여 살펴보겠습니다.

<br/>

# Install
[Download the latest version](https://kdenlive.org/download/) 페이지로 이동한 뒤 자신의 환경과 적합한 설치방법을 진행합니다.

<br/>

# QuicK Tutorial

## Kdenlive Layout

Kdenlive 를 실행하면 다음과 같은 화면을 볼 수 있습니다. 
1. 맨 왼쪽의 Project Bin 은 작업에 필요한 Clip 동영상 파일들을 관리하는 창 입니다.
2. 가운데는 Clip 동영상을 확인하는 창 입니다.
3. 맨 오른쪽은 효과들을 추가한 최종 동영상을 확인하는 창 입니다.

<figure class="align-center">
  <p style="text-align: center">
  <img width="820px" src="{{site.baseurl}}/assets/editing/gimp_init.jpg">
  </p>
  <figcaption></figcaption>
</figure>

---

<br/>

## Project Setting

프로젝트를 시작할 때 어떤 환경에서 (해당도, 프레임 수 등) 작업을 진행할지를 결정합니다. 아래의 화면은 작업 중의 내용으로 클립영상이 포함된 상대에서 작업환경을 변경하는 것은 추천하지 않습니다. 빈 화면에서 환경설정을 정의한 뒤 해당 프로젝트를 저장합니다.

<figure class="align-center">
  <p style="text-align: center">
  <img width="820px" src="{{site.baseurl}}/assets/editing/gimp_setting.jpg">
  </p>
  <figcaption></figcaption>
</figure>

---

<br/>

## Loading Source (Clip Videos)

영상편집에 사용할 Clip 영상 소스들을 가져 오는 방법 입니다. `Project Bin` 화면에서 관리용 폴더들을 정리한 뒤 작업에 활용할 동영상들을 `Drag & Drop` 형식으로 가져옵니다. `동영상 or 이미지 파일의 경로` 만 프로젝트에서 가져옵니다. 

때문에 원본 파일들은 불러올때 그대로 존재를 해야 편집작업이 가능합니다. `Project Bin` 화면에서 영상 Clip 을 `더블클릭`하면 해당 영상의 속성을 확인 할 수 있습니다. 그리고 작업이 지속되면 `Kdenlive` 에서는 `Cache` 파일들이 쌓이게 됩니다.

`Project Setting` 에서 해당 프로젝트 작업으로 생성된 부가적인 파일들을 확인하고 정리 할 수 있습니다.
 
<figure class="align-center">
  <p style="text-align: center">
  <img width="520px" src="{{site.baseurl}}/assets/editing/gimp_clip_property.png">
  </p>
  <figcaption></figcaption>
</figure>

---

<br/>

## [TimeLine Track 에서 편집하기](https://docs.kdenlive.org/en/user_interface/timeline.html)

1. TimeLine 에 추가한 Clip 영상이 여러개 인 경우에는 `<-`, `->` 방향키를 누르면 영상간의 이동이 가능합니다.
2. `Shift + ->` 와 `Shift + <-` 버튼을 클릭하면 1초씩 이동할 수 있습니다.

`Project Bin` 의 영상 소스 Clip 들을 `Timeline` 으로 가져오면 본격적으로 3번째 화면인 `Project Monitor` 에 영상이 표시되는 것을 확인 가능합니다. `TimeLine` 에서는 해당 영상들의 앞부분, 뒷부분을 Masking 하고 일부만 삽입하거다, 영상의 분할 및 Effect 추가등의 작업이 가능합니다.

TimeLine 에 추가한 Clip 영상이 여러개 인 경우에는 `<-`, `->` 방향키를 누르면 영상간의 이동이 가능합니다.

<figure class="align-center">
  <p style="text-align: center">
  <img width="820px" src="{{site.baseurl}}/assets/editing/kdenlive_timeline.png">
  </p>
  <figcaption></figcaption>
</figure>

영상의 앞부분에 Cursor 를 이동하면 <span style="color:darkgreen">녹색</span>, 영상의 맨 뒷부분에 Cursor 를 이동하면 <span style="color:red">빨간색</span> 라인이 표시됩니다.

<figure class="align-center">
  <p style="text-align: center">
  <img width="820px" src="{{site.baseurl}}/assets/editing/kdenlive_timeline_line.jpg">
  </p>
  <figcaption></figcaption>
</figure>

`Drag & Cut` 등의 편집을 완료한 뒤 `Fade IN / Fade Out` 의 효과를 쉽게 적용할 수 있습니다. 시작 Green Line 의 상단에 Cursor 를 이동하는 `녹색 Dot`, 끝 위치에는 `Red Dot` 이 표시됩니다. 해당 점을 아래와 같이 이동을 하면 `Fade In / Fade Out` 이 바로 적용됩니다.

`View` 메뉴의 `Effect / Composition Stack` 창을 활성화 하면 효과의 내용이 수치화된 창을 보실 수 있습니다. 해당 화면에서 Animation 효과를 `Cubic` 등으로 변경할 수 있습니다.

<figure class="align-center">
  <p style="text-align: center">
  <img width="820px" src="{{site.baseurl}}/assets/editing/kdenlive_timeline_fade_effect.jpg">
  </p>
  <figcaption></figcaption>
</figure>

`TimeLine` 의 `Track` 갯수는 기본적으로 2개만 제공됩니다. video , Audio, Video+Audio 트랙을 추가하는 방법은 아무 1개의 Timeline Track 의 왼쪽에서 마우스 오른쪽 버튼을 클릭합니다. 해당 Sub Menu 에서 `Insert Track` 을 누르고 상세 설정을 추가하는 방법은 아래의 사진과 같습니다.

이처럼 여러개의 Timeline Track 이 활성화 된 경우에는, 상단의 Track 이 최종화면에 Randering 되고 아래의 Track 들을 출력되지 않습니다.

<figure class="align-center">
  <p style="text-align: center">
  <img width="820px" src="{{site.baseurl}}/assets/editing/kdenlive_track_insert.jpg">
  </p>
  <figcaption></figcaption>
</figure>

Track Timeline 에서 사용자가 클릭한 TimeLine 까지 시작점, 끝점을 기준으로 삭제할 수 있습니다.
1. `Shift + (` : 시작점 부터 자르기
2. `Shift + )` : 종료점 까지 자르기

<figure class="align-center">
  <p style="text-align: center">
  <img width="820px" src="{{site.baseurl}}/assets/editing/kdenlive_track_cut.jpg">
  </p>
  <figcaption></figcaption>
</figure>

이와같이 `Block 까지 자르기` 를 실행하면 빈 공간이 발생합니다. 비어있는 구간에서 `오른쪽 버튼` 을 클릭한 뒤, `Remove Space` 를 클릭하면 자동으로 영상의 빈 구간을 삭제 합니다.

<figure class="align-center">
  <p style="text-align: center">
  <img width="820px" src="{{site.baseurl}}/assets/editing/kdenlive_track_cut_blank.jpg">
  </p>
  <figcaption></figcaption>
</figure>

---

<br/>

## Clip Monitor

Layout 에서 2번째 화면인 `Clip Monitor` 에서도 앞의 Timeline 작업을 유용하게 할 수 있습니다. `Clip Monitor` 화면에서 필요한 Timeline 에서 `I` 버튼과 `O` 버튼을 눌러서 시작과 끝부분을 Marking 한 뒤 불러오면 Block 을 지정한 구간의 영상만 Timeline 에 추가되는 것을 볼 수 있습니다. 

이렇게 `Block` 이 특정된 영상은, 원본 Clip 영상의 `>` 버튼을 클릭하면 원본 영상 옆에 목록으로 정리되어 있는 것을 확인할 수 있습니다.

<figure class="align-center">
  <p style="text-align: center">
  <img width="820px" src="{{site.baseurl}}/assets/editing/kdenlive_timeline-window.jpg">
  </p>
  <figcaption></figcaption>
</figure>

`Project Bin` 에는 `TimeLine` 에 활용중인 영상중 , 영상(필름) 과 오디오(스피커) 가 모두 활용중인지, 아니면 하나만 사용중인지 표시가 되어있다. Clip 영상의 video , Audio 중 하나를 삭제하려는 경우에는 `Ungroup Clip` 을 선택한 뒤 삭제를 진행합니다.

<figure class="align-center">
  <p style="text-align: center">
  <img width="820px" src="{{site.baseurl}}/assets/editing/kdenlive_timeline-ungroup.jpg">
  </p>
  <figcaption></figcaption>
</figure>

---

<br/>

## Insert Image
정지된 Image 파일도 영상에 추가 가능합니다. Timeline Track 에 이미지를 추가하면 `5초` 의 영상으로 자동 추가됩니다. 추가된 영상의 Transform 효과를 주려면 Timeline 위의 `별표 (Favorite Effect)` 를 Click 해서 나오는 메뉴 중, Transform 을 더블클릭하면 오른쪽의 상세 설정 화면을 볼 수 있습니다.

<figure class="align-center">
  <p style="text-align: center">
  <img width="820px" src="{{site.baseurl}}/assets/editing/kdenlive_track_image.jpg">
  </p>
  <figcaption></figcaption>
</figure>

---

<br/>

## 장면전환
1개의 Track 위에 바로 붙어있는 2개의 Clip 을 활성화 한 뒤, Timeline 바로 위의 `Mix Clips` 버튼을 활성화 합니다.

추천하는 방법은 2번째 방식으로 2개의 영상을 겹쳐진 상태에서 상단의 영상 끝부분의 하단에 Cursor 를 위치 합니다. 해당 위치에 놓이면 `보라색 원`이 화면에 표시됩니다. 해당 버튼을 클릭하면 위의 영상과 아래의 영상간의 Transition 효과가 적용되고, Timeline 의 오른쪽에서 보다 상세한 설정이 가능합니다.

2개의 영상이 겹쳐진 시간동안 Transition 시간이 적용되고, 효과만 변경하면 되는만큼 이 방식을 추천합니다.

<figure class="align-center">
  <p style="text-align: center">
  <img width="820px" src="{{site.baseurl}}/assets/editing/kdenlive_track_transition.jpg">
  </p>
  <figcaption></figcaption>
</figure>

---

<br/>

## Title 레이어 추가

`Project Bin` 의 폴더에서 `Effect` 효과를 추가할 Clip 들을 보관할 폴더를 생성합니다. 아래의 사진은 2개의 장면을 위 아래로 이어붙인 것으로, 상단을 보면 `Title Clip` 을 생성하는 창을 활성화 함으로써 영상위에 텍스트를 붙여놓을 수 있습니다. 예시에서는 `title/` 폴더를 생성한 뒤, 해당 폴더를 선택한 상태에서 `Title Clip` 을 생성하였습니다.

생성한 `Title Clip` 은 정지된 이미지와 동일한 `5 sec` 타임라인을 갖고 있습니다. 해당 Clip 을 작업용 `Timeline` 으로 이동한 뒤 앞에서 활용한 길이의 변경 및 효과적용이 가능합니다.

<figure class="align-center">
  <p style="text-align: center">
  <img width="820px" src="{{site.baseurl}}/assets/editing/kdenlive_track_title.jpg">
  </p>
  <figcaption></figcaption>
</figure>

---

<br/>

## Space Tool

Track 의 갯수가 많아지면서 timeline 을 기준으로 작업중인 모든 Track 의 Clip 을 한꺼번에 선택하고 이동하는 작업을 필요로 합니다. 이러한 경우 Timeline 의 `Space Tool` 버튼을 활성화 합니다.

<figure class="align-center">
  <p style="text-align: center">
  <img width="820px" src="{{site.baseurl}}/assets/editing/kdenlive_track_space.jpg">
  </p>
  <figcaption></figcaption>
</figure>

---

<br/>

## Clip Speed

영상 클립의 재생속도를 다르게 지정하고 싶은 경우에는 timeline Track 에서 `마우스 오른쪽 버튼` 을 클릭하고 `Clip Speed` 를 눌러서 원하는 속도로 변경을 하면 됩니다.

<figure class="align-center">
  <p style="text-align: center">
  <img width="820px" src="{{site.baseurl}}/assets/editing/kdenlive_track_speed.jpg">
  </p>
  <figcaption></figcaption>
</figure>



영상 12분 56초