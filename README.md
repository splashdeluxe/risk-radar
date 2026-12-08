# Risk Radar

An AI-assisted delivery-risk dashboard for Scrum and SAFe teams. It monitors backlog signals across Agile Release Trains, scores risks by Probability x Impact, and routes low-confidence AI flags to a human review queue.

The whole app is one file: open `index.html` in a browser. It includes a risk matrix, a register, dependency tracking, an audit trail and human-in-the-loop controls.

## Watch how it works

The walkthrough takes about 15 seconds, with the app's built-in example data.

<table>
  <tr>
    <td align="center" width="33%"><a href="https://github.com/splashdeluxe/risk-radar/blob/main/assets/demo.gif"><img src="assets/posters/run-signals.jpg" alt="Demo poster, signals in: backlog signals across ARTs"></a><br><code>signals in</code>: watched across ARTs</td>
    <td align="center" width="33%"><a href="https://github.com/splashdeluxe/risk-radar/blob/main/assets/demo.gif"><img src="assets/posters/run-matrix.jpg" alt="Demo poster, score: the probability by impact matrix"></a><br><code>score</code>: probability x impact</td>
    <td align="center" width="33%"><a href="https://github.com/splashdeluxe/risk-radar/blob/main/assets/demo.gif"><img src="assets/posters/run-review.jpg" alt="Demo poster, humans decide: low-confidence flags go to a review queue"></a><br><code>humans decide</code>: the review queue</td>
  </tr>
</table>

The docs are also available as [llms.txt](llms.txt) for coding agents.

## Inside the app

Four views, all in the one file:

- **Overview** - the confidence gate (AI flags above the confidence threshold land on the board, the rest wait), the probability x impact matrix, and the highest-exposure risks.
- **Register** - every risk with its owner, its score and its dependencies on other risks and teams.
- **Review queue** - the flags the gate held back. A human accepts or dismisses each one, and the decision is written to the audit trail.
- **Detection rules** - the signal rules that raise flags, and a plain-language page on how scoring works.

## Good to know

- It runs entirely in your browser: the file makes no network calls, and nothing you type leaves the page.
- It opens with a built-in demo data set, so you can click through the whole loop before trusting it with a real backlog.
- State lives in the page only. A reload resets to the demo set, so treat it as a working session, not a database.

## Support

Risk Radar is free and MIT-licensed. If it saved you time, a coffee helps: https://ko-fi.com/nils_effmert
