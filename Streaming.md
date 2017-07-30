# Protocol

### RTP, RTCP, RTSP
- http://nenunena.tistory.com/94
- 라이브 스트리밍을 위한 전통적인 프로토콜로인 RTSP는 도입 비용이 높고 방화벽 환경에서 서비스가 원활하게 이루어지지 않는 단점이 있음.

### 기존 프로토콜의 문제점 
- 라이브 스트리밍을 위한 전통적인 프로토콜로는 RTSP(Real-Time Streaming Protocol)/RTP(Real-time Transport Protocol), RTMP(Real-Time Messaging Protocol) 등이 있다.
- 영상 데이터의 전송뿐만 아니라, 동영상에 대한 정보 분석이나 전송 규격에 맞도록 동영상 파일을 읽어서 변형하는 기능도 갖춰야 한다.    
  => 기능이 많은 만큼 웹 서버에 비해 도입 비용이 상대적으로 높다.
- 현재 가장 많이 사용하는 RTSP/RTP의 경우, RTSP와 RTP가 서로 다른 네트워크 연결을 통해 데이터를 교환하기 때문에 방화벽이나 NAT(Network Address Translator)를 많이 쓰고 있는 환경에서는 서비스가 원활하지 않은 문제가 있다.


### HLS (HTTP Live Streaming)
- http://d2.naver.com/helloworld/7122
- HLS는Apple에서 iOS 3.0과 QuickTime X를 위해 2009년에 내놓은 프로토콜
- HTTP를 이용해 원활한 스트리밍 서비스를 제공하고 방화벽 문제 등을 해결 -> Apple이 만든 HLS(HTTP Live Streaming)
- 이 프로토콜에서는 스트리밍 데이터를 MPEG-2 Transport Stream에 담아 시간 단위로 잘게 쪼개서 전송한다. 그리고 어떤 파일을 재생해야 하는 지에 대한 정보는 m3u8 파일을 이용하여 플레이어에 전달한다.


### 대안
- HTTP는 양방(full-duplex) 방식이 아니기 때문에 라이브 스트리밍을 위해서는 단점을 극복할 별도의 방식이 필요하지만, 방화벽에서 HTTP 서버로의 요청만 통과시키면 되기 때문에 방화벽의 설정이 단순해진다. 요청과 응답이 1:1로 대응되므로 NAT 환경에서도 서버와 통신하는 것이 쉽다.
- 비단 방화벽 문제때문이 아니라, 웹 서비스를 위한 캐시 구조를 그대로 사용할 수 있고, 기존에 구축되어 있는 CDN(Content Delivery Network)도 특별히 변경하지 않고 그대로 이용할 수 있다는 것이 장점이다.


### 그 외
HLS 이외에도 HTTP 를 이용한 Adaptive Bitrate Streaming을 지원하는 스트리밍 규격이 있다.     
Adobe의 HTTP Dynamic Streaming과 Microsoft의 Smooth Streaming도 HTTP를 이용한 스트리밍 규격이다.     
이 외에도 MPEG과 3GPP에서 동시에 규격을 정의하고 있는 Dynamic Adaptive Streaming over HTTP (DASH)도 있다.


### 참고 
- payload
<img src="https://user-images.githubusercontent.com/11355455/28750810-889f32bc-7530-11e7-9f25-0397bce7e6f1.jpeg" alt="alt text" width="360" height="480">



    
*** 
    


# HLS apple developer guide
apple hls 개요      
https://developer.apple.com/library/content/documentation/NetworkingInternet/Conceptual/StreamingMediaGuide/DeployingHTTPLiveStreaming/DeployingHTTPLiveStreaming.html#//apple_ref/doc/uid/TP40008332-CH2-DontLinkElementID_29 
2017 WWDC doc    
https://developer.apple.com/streaming/HLS-WWDC-2017-Preliminary-Spec.pdf
streaming ex    
https://developer.apple.com/streaming/examples/
safari for ios    
https://developer.jwplayer.com/articles/html5-report/adaptive-streaming/hls.html

### playing m4u8 on ios
- UIWebView
- MPMoviePlayerController
- AVPlayerItem

1. WebView : https://stackoverflow.com/questions/8291691/implementation-of-http-live-streaming-in-ios
```
<html>
<head>
    <title>HTTP Live Streaming Example</title>
</head>
<body>
    <video
        src="http://devimages.apple.com/iphone/samples/bipbop/bipbopall.m3u8"
        height="300" width="400"
    >
    </video>
</body>
</html>
```

2. Player_swift : 
https://stackoverflow.com/questions/8291691/implementation-of-http-live-streaming-in-ios
MPMoviePlayerController is deprecated in iOS 9, but you can use AVPlayerViewController instead

```
import UIKit
import MediaPlayer

class ViewController: UIViewController {

     var streamPlayer : MPMoviePlayerController =  MPMoviePlayerController(contentURL: NSURL(string:"http://qthttp.apple.com.edgesuite.net/1010qwoeiuryfg/sl.m3u8"))

     //Let's play
     override func viewDidLoad() {
         super.viewDidLoad()
         // Do any additional setup after loading the view, typically from a nib.
         streamPlayer.view.frame = self.view.bounds
         self.view.addSubview(streamPlayer.view)

         streamPlayer.fullscreen = true
         // Play the movie!
         streamPlayer.play()
    }

}
```
참고 : https://gist.github.com/chrislavender/cad26500c9655627544f


### 참고 이슈
- m3u8 파일을 AVPlayer(<-MPMoviePlayer)로 재생하는데 보안상의 이유로 문제가 있음
- info.plist 도메인 만지라는 의견 있음  

