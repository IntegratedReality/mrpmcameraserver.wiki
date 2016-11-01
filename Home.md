## aruco と oF の統合(to build)
* arucoをダウンロードして `cmake`, dylibが出来たのを確認(要OpenCV)
* xcodeprojを開いて,  
Build settings→Header search path に追加  
Build settings→Library search path に追加  
Build phases→Link binary with librariesにdylibをドロップ  
* ofxOpenCvが入ってないならそれも path に入れる