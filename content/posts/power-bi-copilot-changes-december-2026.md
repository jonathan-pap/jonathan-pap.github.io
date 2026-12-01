# Power BI Copilot changes on 8 December: what goes, what stays, what to check

The standalone Copilot in Power BI, the chat page you open from the left menu, is going away. A different one takes over in the left menu of Power BI and Fabric. From 8 December the new one is on by default, and it doesn't need capacity. So that day some users lose a Copilot, and some may get one for the first time.

This is what Microsoft Learn and Microsoft's November announcement say as of 1 December 2026. The replacement is in preview, so check the pages at the end before you act on it.

## The dates

| Date | What happens |
|---|---|
| **8 December 2026** | The standalone Power BI Copilot setting switches to **off** by default. **Make Microsoft Copilot available in Power BI and Fabric** switches to **on** by default. |
| **January 2027** | Standalone Power BI Copilot and App Copilot are due to go. Learn's transition page says **15 January**; the announcement says the official dates aren't out yet. |

On 8 December only the *defaults* change. The announcement says choices an admin has already made are kept. Learn says an admin can also turn the standalone Copilot back on, but that doesn't move its retirement.

The sources don't agree on the January day. Learn's transition page says both are fully retired on 15 January. The announcement plans to end standalone support by the end of January and says the official retirement dates haven't been announced; for App Copilot it just says January. I'd plan for the 15th, as the earliest date given, and check again before then.

## What goes and what stays

| Copilot | What it does | After January |
|---|---|---|
| **Standalone Copilot** | Chat about any report or model you can open: left menu, Home, Teams, mobile app | **Goes** |
| **App Copilot** | The same idea, limited to what's in one workspace app | **Goes** |
| **Copilot inside a report** | Questions and summaries about the report you have open, also in apps and on mobile | **Stays**, with the capacity requirement it already has |
| **Copilot in DAX query view and web modeling** | Help with writing DAX and editing models | **Stays** |

For App Copilot, Microsoft says the app's content, audiences and permissions don't change.

## What replaces it

**Microsoft Copilot**, opened from the left menu of Power BI or Fabric. It finds reports you have access to, and answers questions from the report and its semantic model through Fabric IQ.

- **No capacity needed.** The standalone Copilot needed access to a Copilot-supported capacity. This one doesn't need a Premium workspace or Fabric capacity, and the button can appear in tenants that only have Pro workspaces.
- **Your Microsoft Copilot licence decides what you get.** Basic licences can ask about Power BI data, but only from inside Power BI and Fabric. Copilot (Premium) adds your emails, meetings, chats and documents to the conversation, and works in the wider Microsoft Copilot app too.
- **Power BI licences still apply to the content.** Free, Pro or PPU doesn't change which Copilot you get, but you still need permission and licensed access to the report. Row-level and object-level security still apply.

On cost: for Copilot Chat, Microsoft says generating the DAX isn't charged to your Fabric capacity. Running it is treated like a query behind a report visual: if the model is on your Premium or Fabric capacity, it uses that capacity.

Microsoft also points to **Fabric IQ in Microsoft 365 Copilot Chat** as a replacement. That one needs Copilot (Premium).

## The settings behind it

They're in two admin centers.

**In the Fabric admin portal:**
- **Users can use Copilot and other features powered by Azure OpenAI** has to be on, as before.
- **Make Microsoft Copilot available in Power BI and Fabric** shows the button. (The announcement calls it "Users can access Microsoft Copilot in Power BI and Microsoft Fabric", so look for either.) You can limit it to security groups.
- Outside the United States and European Union, **Data sent to Azure OpenAI can be processed outside your capacity's geographic region, compliance boundary, or national cloud instance** has to be on too.

**In the Microsoft 365 admin center:**
- **Fabric data in Microsoft Copilot** (Learn also writes it as "Fabric data available in Microsoft Copilot") decides whether Copilot can use your Fabric data. The transition page lists it as something an admin must enable; other Learn pages say it's on by default. If it's off, the button may still show, but Copilot can't use Fabric data in its answers. So look rather than assume.

Don't confuse that last one with **Share Fabric data with your Microsoft 365 services**. That affects whether Power BI content shows up in Microsoft 365 search and attachments, and users can still link to a report when it's off.

The new Copilot isn't available in regions that support only Power BI.

## What I'd check this week

1. **Who should see it on the 8th.** Leave it on, limit it to a group, or turn it off.
2. **The Microsoft 365 setting.** Ask your Microsoft 365 admin whether it's on, and for whom.
3. **Anything you've set by hand.** The announcement says existing admin choices are kept, so a setting someone turned on or off should stay that way. Learn's pages disagree on whether the standalone one is on or off by default today. Look at both settings now, and again on the 8th.
4. **Which models it can use.** Someone with write permission can turn off Copilot access to a model for read-only users. The model and its reports also drop out of Copilot search for everyone, but people with build or write permission can still open them directly.
5. **Your verified answers.** Learn says Copilot doesn't return them when Fabric IQ is enabled, and describes that for the report pane. Cowork, which comes with Copilot (Premium) where it's available, is listed as supporting them. I found nothing about chat behind the new button, so test yours once it's on.
6. **Your data agents.** In Microsoft 365 Copilot Chat they need to be published as a Microsoft 365 agent. The page for the new button doesn't mention them.
7. **What you tell people.** "The standalone one goes: left menu, Home, Teams and mobile. The one inside your reports stays."

Good names, descriptions and a clean model still matter to whichever Copilot asks. I wrote about that in [Conversational BI: an alternative to reports, not a replacement](./post.html?slug=conversational-bi-next-to-reports).

## What I couldn't find

- **Whether the new button comes to the Power BI mobile app or Power BI in Teams.** It's described for the left menu of Power BI and Fabric. On mobile, Copilot inside a report remains.
- **What happens to the Power BI agent in Microsoft 365.** Learn says the standalone setting also turns that agent on, and that setting goes off by default on the 8th.
- **When basic users stop seeing failures.** Some requests from basic licences can fail during the preview. Fixes are planned "shortly", with no date.

Is anyone in your organisation using the standalone one today, or will nobody notice?

## Sources

- [Microsoft Copilot in Power BI and Microsoft Fabric (preview)](https://learn.microsoft.com/fabric/iq/connectors/copilot-power-bi-fabric)
- [Fabric IQ in Microsoft 365 Copilot Chat](https://learn.microsoft.com/fabric/iq/connectors/microsoft-365-copilot-overview)
- [Use Power BI data in Microsoft Copilot](https://learn.microsoft.com/copilot/manage/copilot-powerbi-copilot-chat)
- [Copilot for Power BI overview](https://learn.microsoft.com/power-bi/create-reports/copilot-introduction)
- [Copilot for Power BI apps: Report and app-scoped AI features](https://learn.microsoft.com/power-bi/create-reports/copilot-apps-overview)
- [Control Copilot access for semantic models](https://learn.microsoft.com/power-bi/create-reports/copilot-semantic-models#control-copilot-access-for-semantic-models)
- [Ask data questions with Copilot and Fabric IQ](https://learn.microsoft.com/power-bi/create-reports/copilot-ask-data-question)
- [Copilot and Agent tenant settings](https://learn.microsoft.com/fabric/admin/service-admin-portal-copilot)
- [Enable Fabric Copilot for Power BI](https://learn.microsoft.com/power-bi/create-reports/copilot-enable-power-bi)
- [Prepare your data for AI: Verified answers](https://learn.microsoft.com/power-bi/create-reports/copilot-prepare-data-ai-verified-answers)
- [Fabric IQ in Copilot Cowork](https://learn.microsoft.com/fabric/iq/connectors/cowork-overview)
- [What's new in Power BI](https://learn.microsoft.com/power-bi/fundamentals/whats-new) (November 2026)
- [Power BI November 2026 feature summary](https://aka.ms/PBINov26), the announcement
