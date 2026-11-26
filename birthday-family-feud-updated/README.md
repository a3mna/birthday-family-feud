# Birthday Family Feud

## Local testing
Install Node.js 20 or later. Run `npm install` then `npm start`. Open http://localhost:3000 in four separate tabs (or devices using the server's local network address). Each tab selects its own role.

## GitHub structure
```
package.json
server.js
questions.json
README.md
public/index.html
public/style.css
public/app.js
```
Upload all files preserving the public folder. Do not upload node_modules.

## Render
Create a Web Service from the GitHub repository. Runtime: Node. Build command: `npm install`. Start command: `npm start`. Health check path: `/health`. Open the deployed HTTPS URL on all devices. The server uses Render's PORT variable.

## Game
Host creates room, shares code or invitation links. Each team joins one slot, audience selects audience. Host starts, enables buzzers, reveals spoken answers, gives strikes, and awards the accumulated round points. After three strikes host may activate steal; a correct steal automatically awards the pool to the stealing team, a failed steal is settled manually using the original team's award button. All answers revealed automatically settles the round. Double rounds multiply the answer points. Host can undo gameplay changes. Enable sound on each screen with a click. Audience can use fullscreen.

## Questions
Edit questions.json and redeploy for permanent defaults, or edit JSON in the host lobby for that room only. Example questions are fictional placeholders. A question can have `double: true`. Scores are integers.

## Limitations
Room state is in server memory: restarting, redeploying, or scaling to multiple instances loses or separates rooms. Use one instance. The room code permits joining an available team slot or audience; host privileges require a separate secret stored in the host tab session. Do not share code publicly. Refresh normally preserves role in the same tab; closing the host tab may lose access. Free hosting may sleep or restart; test before the event. Buzzers are ordered by server receipt, not physical press time. Sound needs browser interaction. No external music or assets are used.
