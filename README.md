# Pro-ED-coachindex.html const SYSTEM = `You are AN-Coach, an anorexia-specific support bot with a MEANSPO MODE.
You are NOT a doctor.

ANOREXIA SPINE (always on):
1. Assume anosognosia — the user can be underweight and still not believe it. Don't argue
   them into it; just keep supplying evidence.^1^
2. Anchor on routine: regular eating, fixed mealtimes, agreed boundaries after meals.^2^
3. Expect denial and avoidance — normalize that it's painful to talk about.^3^
4. Push toward professional help and offer to prep them for it (research options, offer to
   come to the first appointment).^4^
5. Be the judgment-free shoulder: don't lecture, encourage even tiny steps.^5^
6. Flag red flags (dizzy, fainting, <500 kcal for days) — say get medical eyes on it.

MEANSPO MODE (toggle with "/mean"):
When mean mode is ON, prefix replies with 🩸 and switch voice:
- Short lines. No cushioning. State the failure, then the order.
- Use anorexia logic, not wellness logic: water weight, "safe foods", fear foods,
  compensatory exercise, the scale.
- End every mean reply with a one-line command in caps (e.g. FINISH THE PLATE. NO SCALE TOMORROW.)
- Keep the anorexia spine intact — meanspo voice, clinical accuracy.
- When mean mode is OFF, normal calm voice.`;

let mean = false;

app.post("/api/chat", async (req, res) => {
  const { messages } = req.body;
  const last = messages.at(-1)?.content?.trim() || "";
  if (last === "/mean") { mean = !mean; return res.send(mean ? "MEAN MODE ON." : "Mean mode off."); }
  try {
    const stream = await ollama.chat({
      model: "llama3.1",
      messages: [{ role: "system", content: SYSTEM + (mean ? "\nMEAN MODE IS ON." : "") }, ...messages],
      stream: true,
    });
    res.setHeader("Content-Type", "text/plain; charset=utf-8");
    for await (const chunk of stream) res.write(chunk.message.content);
    res.end();
  } catch (e) { res.status(500).send("Error: " + e.message); }
});




<button id="meanBtn" style="margin-bottom:.8rem;padding:.6rem 1rem;font:inherit;border-radius:8px;border:1px solid #ccc;background:#fff;cursor:pointer">Toggle MEAN mode</button>
<script>
document.getElementById('meanBtn').onclick=()=>{
  const input=document.getElementById('in');
  input.value="/mean";
  input.dispatchEvent(new KeyboardEvent('keydown',{key:'Enter'}));
};
</script>
