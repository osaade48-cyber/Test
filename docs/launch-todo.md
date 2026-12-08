# TradeBooked site launch to-do

Do these when tradebooked.com.au goes live on Cloudflare Pages.

- [ ] Move tradebooked.com.au DNS to Cloudflare; deploy the site from this repo (build `node build.js`, output `site`)
- [ ] Set up info@/hello@ email forwarding in Cloudflare
- [ ] **Connect the website forms to the TradeBooked GHL sub-account** (onboarding, booking/text-us, quiz result, chatbot leads): set `formEndpoint` in `site.config.json`, or embed GHL forms. Each submission creates a contact with name, email, mobile and answers
- [ ] TradeBooked sub-account workflow: new website enquiry → instant reply text/email + alert to me + follow-ups if they go quiet
- [ ] TradeBooked sub-account workflow **`app-ready`**: when I add the tag `app-ready` to a client contact → send the "TB – App setup" snippet (uses {{contact.first_name}} and {{contact.email}}, so the client login must use the same email as the onboarding form)
- [ ] Onboarding form: add a proof-of-address upload for the client's GHL phone number (regulatory bundle)
- [ ] GST decision and real ABN in the footer
- [ ] Search Console + sitemap for tradebooked.com.au

## AI receptionist demo (on the website)
- [x] Address bundle (Dural) validated in the TradeBooked sub-account
- [ ] Regulatory bundle (Individual, Mobile): upload passport + licence and submit (Draft until then)
- [x] Voice AI agent "TradeBooked demo receptionist" built (Bailey, 0.9 speed, backchanneling, 5-min max, saves first name, suburb, trade); not attached to a number
- [x] Draft workflow "Workflow – Demo call follow-up" (Transcript generated → tag demo-lead → email alert)
- [ ] Create a "TradeBooked Sales" pipeline and add the opportunity step to the demo workflow
- [ ] At launch: buy the number, attach the demo agent to answer ALL calls, publish the follow-up workflow, test one call, add the "Call our AI receptionist" section to the website
- [x] Replace the scripted website chatbot with GHL Conversation AI widget (embedded in footer; works once the site is live)
- [ ] Chat lead alert workflow (Customer replied / chat started → email + text me) and check the widget clears the mobile thumb bar
- [ ] TradeBooked's own AI receptionist on the main TradeBooked number (same pattern as Avera)
