# Object Diagram
<img width="1289" alt="application architecture" src="https://user-images.githubusercontent.com/65349445/232500297-dd228118-4184-4a94-86f0-490edb1c2eb8.png">

# Documentation
- [과제기획서 1차](https://github.com/FreeDeveloper97/point-cloud-with-lidar/wiki/%EA%B3%BC%EC%A0%9C%EA%B8%B0%ED%9A%8D%EC%84%9C-1%EC%B0%A8)
- [과제기획서 2차](https://github.com/FreeDeveloper97/point-cloud-with-lidar/wiki/%EA%B3%BC%EC%A0%9C%EA%B8%B0%ED%9A%8D%EC%84%9C-2%EC%B0%A8)
- [상세요구사항명세서 1차](https://github.com/FreeDeveloper97/point-cloud-with-lidar/wiki/%EC%83%81%EC%84%B8%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD%EB%AA%85%EC%84%B8%EC%84%9C-1%EC%B0%A8)
- [상세요구사항명세서 2차](https://github.com/FreeDeveloper97/point-cloud-with-lidar/wiki/%EC%83%81%EC%84%B8%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD%EB%AA%85%EC%84%B8%EC%84%9C-2%EC%B0%A8)
- [상세설계서 1차](https://github.com/FreeDeveloper97/point-cloud-with-lidar/wiki/%EC%83%81%EC%84%B8%EC%84%A4%EA%B3%84%EC%84%9C-1%EC%B0%A8)
- [상세설계서 2차](https://github.com/FreeDeveloper97/point-cloud-with-lidar/wiki/%EC%83%81%EC%84%B8%EC%84%A4%EA%B3%84%EC%84%9C-2%EC%B0%A8)
- [Figma](https://github.com/FreeDeveloper97/point-cloud-with-lidar/wiki/Figma)

# References
- [Displaying a Point Cloud Using Scene Depth](https://developer.apple.com/documentation/arkit/environmental_analysis/displaying_a_point_cloud_using_scene_depth)
- [Explore ARKit 4](https://developer.apple.com/videos/play/wwdc2020/10611/)
- [Save iOS ARFrame and Point Cloud](https://github.com/Waley-Z/ios-depth-point-cloud)
- [Exporting Point Cloud as 3D PLY Model](https://developer.apple.com/forums/thread/658109?answerId=643549022#643549022)

# External Services
- [Kakao Local API](https://developers.kakao.com/docs/latest/ko/local/dev-guide)

# Requirements
## 시스템 기능 요구사항
- [SFR-001] iOS 앱에서 LiDAR 센서를 통해 실내를 point cloud 형식으로 M
측정하는 기능
- [SFR-002] iOS 앱에서 위치정보(GPS 등)을 측정하는 기능
- [SFR-003] iOS 앱에서 서버로 LiDAR 데이터와 위치정보(GPS 등)를 전송하는 기능
- [SFR-008] 뷰어(iOS 앱 및 웹 브라우저)에서 서버로부터 LiDAR 데이터를 수신받는 기능
- [SFR-009] 뷰어(iOS 앱 및 웹 브라우저)에서 2D 지도를 표시하는 기능
- [SFR-010] 뷰어(iOS 앱 및 웹 브라우저)에서 수집된 LiDAR 데이터를 위치정보(GPS 등)를 기반으로 표시하는 기능
- [SFR-017] 뷰어(iOS 앱 및 웹 브라우저)에서 주소 검색 API 와 연계하여 위치정보(GPS 등) 근처 건물 정보를 조회하는 기능
## 사용자 앱 기능 요구사항
- [UFR-APP-001] iOS 앱(이하 앱) 메인 화면에서 측정버튼을 눌러 LiDAR 측정
- [UFR-APP-002] 앱 메인 화면에서 측정중인 상태에서 종료 버튼을 M 눌러 LiDAR 측정을 종료
- [UFR-APP-003] LiDAR 측정종료 후 2D 지도상에서 사용자의 위치 확인 및 측정위치를 선택 후 표시된 건물리스트 중 측정건물 선택
- [UFR-APP-004] LiDAR 및 건물정보와 위치정보(GPS 등)를 전송
- [UFR-APP-005] 데이터전송및전송완료확인
- [UFR-APP-006] 앱메인화면에서측정이력확인버튼을눌러측정 M 이력 확인 창으로 이동
- [UFR-APP-007] 앱측정이력화면에서선택한기록의상세정보 M 보기 버튼을 눌러 LiDAR 데이터를 열람

# Interfaces
- [UI-A-001] MainVC LiDAR 측정 전 화면
- [UI-A-002] MainVC LiDAR 측정중 화면
- [UI-A-003] MainVC LiDAR 측정종료 및 데이터생성중 화면
- [UI-A-004] SelectLocationVC 측정위치 설정 화면
- [UI-A-005] SelectLocationVC 건물 선택 화면
- [UI-A-006] SelectLocationVC 실내 위치 설정 화면
- [UI-A-007] SelectLocationVC 업로드 준비 화면
- [UI-A-008] MainVC 업로드중 화면
- [UI-A-009] MainVC 업로드 성공 화면
- [UI-A-010] MainVC 업로드 실패 및 취소 화면
- [UI-A-011] ScansVC 다운로드중 화면
- [UI-A-012] ScansVC 측정이력표시 화면
- [UI-A-012] DetailVC 상세정보 화면