## 8/1/22
When visiting the planning page, the dates were not showing as expected. Refactored the code to pull the actual dates, not try to assign them on the day number with that other logic.

## 3/6/22

React Router Dom upgrade
https://www.youtube.com/watch?v=zEQiNFAwDGo

1 - now using Routes instead of switch, changed component to element
2 - removed exact, no longer needed
3 - replaced useHistory with useNavigate, updated navigate object structure to compensate
https://reactrouter.com/docs/en/v6/upgrading/v5