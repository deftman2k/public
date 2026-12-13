# 개인정보처리방침 (Privacy Policy)

- **앱 이름 (App Name):** Time Now Alarm (지금 시간 알리미)
- **패키지명 (Package Name):** `com.sbscn.timenowalarm`
- **시행일 및 최종 수정일 (Effective & Last Updated):** 2026-12-13

**Time Now Alarm**(이하 "본 앱")은 사용자의 개인정보를 소중히 여기며, 개인정보 보호 관련 법령 및 Google Play 정책을 준수합니다.

---

## 1. 개인정보의 수집 및 제3자 제공
본 앱은 사용자의 어떠한 개인정보도 수집, 외부 서버 저장, 전송 또는 제3자와 공유하지 않습니다.  
본 앱은 회원가입 및 로그인 기능이 없으며, 광고 SDK 또는 외부 분석·추적 도구를 포함하지 않습니다.

## 2. 기기 내 로컬 데이터 저장
사용자가 앱 내에서 설정하는 모든 데이터는 오직 사용자의 기기 내부(Android DataStore)에만 저장되며, 외부 서버로 전송되지 않습니다.

- 알림 활성화 여부, 알림 주기, 깨어있는 시간대 및 요일 설정
- 사용자가 등록한 지정 시각 및 메모, 안내 문구(스크립트)
- 음성 페르소나, 말하기 속도/톤/음량, 차임벨 및 언어 설정
- 최근 음성 알림 실행 기록(시각, 안내 문구, 사용 음성 이름)

기기 내에 저장된 모든 데이터는 앱을 삭제하거나 기기 설정에서 앱 데이터를 지우면 즉시 삭제됩니다.

## 3. 앱 권한 사용 안내
본 앱은 시보 및 음성 안내 기능 제공을 위해서만 아래 권한을 사용합니다.

- **알림 (`POST_NOTIFICATIONS`)**: 음성 안내 재생 중 포그라운드 서비스 알림을 표시하기 위해 사용합니다.
- **정확한 알람 (`SCHEDULE_EXACT_ALARM`)**: 정각 및 사용자가 지정한 시각에 오차 없이 시보를 울리기 위해 사용합니다.
- **포그라운드 서비스 / 미디어 재생 (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK`)**: 예약된 시각에 차임벨과 기기 TTS(Text-to-Speech) 음성 안내를 안정적으로 재생하기 위해 사용합니다.
- **부팅 완료 수신 (`RECEIVE_BOOT_COMPLETED`)**: 기기 재시작 후 예약된 시보 알람을 자동으로 다시 등록하기 위해 사용합니다.
- **절전 모드 해제 방지 (`WAKE_LOCK`)**: 꺼진 화면 상태에서 시보 안내가 중단되지 않도록 짧은 시간 동안 기기를 깨우기 위해 사용합니다.

## 4. 아동의 개인정보 보호
본 앱은 만 13세 미만 아동을 대상으로 하지 않으며, 어떠한 아동의 개인정보도 수집하지 않습니다.

## 5. 문의처
본 개인정보처리방침에 대한 문의사항이 있으시면 아래 이메일로 연락해 주세요.  
- 이메일: deftman2k@gmail.com

---

# Privacy Policy (English)

**Time Now Alarm** respects your privacy and complies with applicable data protection laws and Google Play policies.

## 1. Data Collection and Sharing
This app does **not** collect, transmit, store on external servers, or share any personal or sensitive user data with third parties. The app requires no account or login and contains no advertising or third-party analytics SDKs.

## 2. Local-Only Storage
All preferences and schedule configurations are stored strictly locally on your device using Android DataStore and never leave your device:

- Alarm enable state, announcement intervals, active hours, and active days
- User-created custom reminder times, memos, and custom announcement scripts
- Selected voice persona, speech rate, pitch, volume, chime style, and language settings
- Recent local announcement history (timestamp, spoken text, and voice label)

All locally stored data is permanently removed when you uninstall the app or clear app storage.

## 3. Permissions Used
The app uses the following Android permissions solely to deliver scheduled voice time announcements:

- **Notifications (`POST_NOTIFICATIONS`)**: Displays the ongoing notification while playing a voice time announcement.
- **Exact Alarms (`SCHEDULE_EXACT_ALARM`)**: Schedules hourly, interval, and custom-time announcements accurately.
- **Foreground Service – Media Playback (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK`)**: Plays chimes and on-device Text-to-Speech (TTS) time announcements reliably.
- **Run at Startup (`RECEIVE_BOOT_COMPLETED`)**: Restores scheduled alarms automatically after the device restarts.
- **Prevent Device from Sleeping (`WAKE_LOCK`)**: Briefly keeps the device awake to complete chime and TTS playback when the screen is off.

## 4. Children's Privacy
This app is not directed to children under 13, and does not knowingly collect any data from children.

## 5. Contact
If you have any questions about this Privacy Policy, please contact:  
- Email: deftman2k@gmail.com
