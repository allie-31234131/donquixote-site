# Discord Rich Presence 이미지

> 이 이미지와 버튼은 사용자의 PC에서 Rich Presence/Social SDK를 사용하는 앱에만 표시됩니다. 봇 계정 자체의 상태에는 이미지나 버튼이 표시되지 않고, 상태 유형과 한 줄 문구만 표시됩니다.

## 포털에 입력할 이미지 키

| 키 | 슬롯 | 올릴 파일 |
|---|---|---|
| donquixote_logo | Large Image | donquixote_logo.png |
| icon_music | Small Image · 음악 | icon_music.png |
| icon_shield | Small Image · 서버 관리 | icon_shield.png |
| icon_game | Small Image · 게임 | icon_game.png |
| icon_stats | Small Image · 출석·활동 | icon_stats.png |

키는 확장자 없이 소문자로 입력합니다. 파일은 포털의 Art Assets에 각각 등록하세요.

## Visualizer 추천값

- Activity type: Playing
- Details: 돈키호테와 함께
- State: Discord 커뮤니티 운영 중
- Large image: donquixote_logo · hover text: 돈키호테
- Small image: icon_music · hover text: 음악 재생 중
- Timestamps: 켜기 (시작 시각부터 경과 시간 표시)
- Button 1: 공식 사이트 · URL: https://example.com/ (사이트 주소로 교체)
- Button 2: 봇 초대 · URL: https://discord.com/oauth2/authorize?client_id=YOUR_CLIENT_ID&scope=bot%20applications.commands (초대 링크로 교체)

Small Image는 활동에 따라 icon_shield, icon_game, icon_stats로 바꿔 사용할 수 있습니다.