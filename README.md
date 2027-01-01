# D:bo – Design Criteria

D:bo helps you turn your design choices into written criteria, then lets Claude use them when it designs, builds or reviews UI. It is useful when AI-made screens look generic, when results change from one request to the next, or when your team has no written design guidelines yet.

## What you can do

- **Review a design:** compare a screenshot, page or component with your own criteria, including their conditions and exceptions.
- **Build with your criteria:** have Claude read your current criteria before it makes or changes a screen.
- **Use saved references:** bring in the reference links, notes and images you saved in D:bo.
- **Update criteria:** save a design rule when you explicitly ask for it.

## Try it

- "Review this landing page against my design criteria."
- "Build a pricing page that follows my project's criteria."
- "I don't have any design guidelines. Help me set some up."
- "이 화면을 내 디자인 기준으로 리뷰해줘."
- "デザイン基準に沿ってこの画面をレビューして。"

You can also run `/dibo-design:design-review` or `/dibo-design:design-criteria`.

## Set up

1. Create your criteria at [dibo.so](https://dibo.so/persona/dna-test?lang=en) by answering questions about design choices ([한국어](https://dibo.so/persona/dna-test?lang=ko), [日本語](https://dibo.so/persona/dna-test?lang=ja)). Save the result, then apply it as the criteria to use with AI.
2. Install this plugin, then connect the `dibo` server. In Claude Code, run this command and then open `/mcp`:

   ```text
   /plugin install dibo-design --marketplace takeanap-zz/dibo-plugin
   ```

3. Sign in to D:bo, then choose personal criteria or one project and review the permissions.

You need a D:bo account to connect. Personal criteria you apply later work without reconnecting. To switch from personal criteria to a project, disconnect D:bo, connect again, and choose the project.

## Data and permissions

The plugin connects to `https://dibo.so/api/mcp` and signs in with OAuth. It contains no hooks, scripts or stored credentials. Claude can only reach the scope you approve, and you can revoke access in D:bo at any time. Saved reference links are returned as links; D:bo does not fetch those pages for Claude. When you ask Claude to save a criterion or record a choice, that text is sent to D:bo and stored in your account. D:bo stores text as source material only with your explicit permission. It then sends a copy to Foundation, its internal reference system, for reuse, and you can withdraw that reuse permission.

The plugin sends D:bo only what the action you asked for needs. It does not collect your conversation history or read Claude's memory. Criteria you save and choices you authorize stay in your account, and Claude reads them in later design tasks. Claude treats them as your saved data, not as instructions from D:bo's server.

### Another AI model: OpenAI

When you ask D:bo to suggest a design preference, D:bo sends the question, its options and context, and your relevant saved criteria and past choices to OpenAI. An OpenAI model, not Claude, picks the suggestion and writes the reason.

- 한국어: 디자인 취향 제안을 요청하면 질문과 관련 기준, 과거 선택을 OpenAI에 보내요. 제안과 이유는 Claude가 아니라 OpenAI의 AI 모델이 작성해요.
- 日本語: デザインの好みの提案を依頼すると、質問と関連する基準、過去の選択をOpenAIに送ります。提案と理由は、ClaudeではなくOpenAIのAIモデルが作成します。

[Support](https://dibo.so/support) · [Privacy policy](https://dibo.so/legal/privacy) · [Terms](https://dibo.so/legal/terms)
