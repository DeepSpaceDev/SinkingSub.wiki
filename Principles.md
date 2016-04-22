Principles:
- On startup: Tutorial
- Menu: Lobby System, join with Nickname or [Play Games](https://developers.google.com/games/services/web/api/)
  - List matches / Create matches with a name (optional with password)
  - Host can start a match / edit settings
  - List online ( / offline) players
  - Chat

- In-Game (preparation):
  - max player count (p): 20
  - playing time (t): (by default) 3 mins
  - pitch metrics (m): `Math.pow(p, 1/1,1) + 10`
  - sub (blocks b) (24b) / player:
    - 1x (4 * 1) (4b)
    - 2x (3 * 1) (6b)
    - 4x (2 * 1) (8b)
    - 6x (1 * 1) (6b)
  - color per player ( / team )
  - 30 seconds placing time for subs (server 35 secs, for tolerance), accepting with OK
  
- In-Game (principles):
  - Firing rate (f): (((m² / (t * 60)) / p(active)) * ((b(remaining) * (s / s(active))) / 24) // Shot per player per sec
  - shot latency: 1 / f (round to whole seconds)
  - shot hit sub: Instant reload
  - Own sub was hit: 5 seconds idle
  - Score (staring score 1000):
    - 50  points per hit
    - 100 points additional for scuppering
    - -25 points own ship was hit
    - -50 points own ship was sunken
    - -5  poinsts per shot
  - rankings after LMS / LCS (Last Man Standing / Last Captain Standing) ( / in team match LTS (Last Team Standing) )
  
  - Log (+ Chat)
  - Show / Hide own ships
  - ( (comming soon) All 500 points player get's kamikaze mission which can destroy in range of 3x3 blocks)