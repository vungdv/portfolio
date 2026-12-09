# Portfolio
I'm a result-oriented engineer, who cares about end-user's problems before any fixed technical solution.

| Project | Year | Status | Most relevant to this role |
| --- | --- | --- | --- |
| 1. Coco: kitchen pre-orders | 2026 | Live demo, public repo | Supabase RLS, edge functions, LLM feature, TypeScript, Python |
| 2. Polaris Assistant | 2026 | Personal project, runs locally, public repo | MCP, AI agent with human confirmation, observability |
| 3. Career and Education Pathways | 2020 | Delivered | Architecture leadership, data migration |

## 1. Coco: pre-orders from chat to the kitchen

**What it is.** My friend runs a small kitchen. He loves going to a traditional market (there may be nothing similar in Australia) to choose random, fresh, original ingredients directly from fishers, and famers. Then he turns those ingredients into 50-80 portions of traditional Vietnamese lunch. People can preorder lunch by sending him a message, but he's a low-tech person and has trouble managing the pre-orders, and everyday some people arrive late to find no lunch left. By using this app, he is easily to know exactly how many pre-order are there? which are delivered? In additional he could use voice to give commands to record/cancel/note for a pre-order.

**My part.** I mostly focus on harnessing
- Document the institution in [AGENTS.md](https://github.com/vungdv/coco/blob/main/AGENTS.md)
- Define the [WRITING-RULES.md](https://github.com/vungdv/coco/blob/main/docs/WRITING-RULES.md)
- Use Claude to define [specs](https://github.com/vungdv/coco/blob/main/docs/specs/README.md)
- I designed [architecture](https://github.com/vungdv/coco/blob/main/docs/architecture/README.md) review the final results like UI, tests
- I defined the testing strategy with supabase local.

**Stack.** Vue 3, TypeScript, Vite; Supabase (Postgres, Auth, RLS, Realtime, Edge Functions on Deno); Python 3.12; Ollama with Qwen 2.5 7B; Zalo Web browser automation; GitHub Actions and Pages.

**Evidence.** [Repository](https://github.com/vungdv/coco) · [Live demo](https://vungdv.github.io/coco/) 

**Access control.** I use the staff role from the JWT app metadata.

**One hard problem.** 
I had to solve a couple of problems: free infrastructure and a simple architecture with a free LLM engine.
- I started with my normal design - a cloud native with docker, k8s, ... just to realize there is no **free infrastructure** for such a complex system. Then I think about a static host for front-end such as github page, and it can do a query-like against a backend that support standard authentication and I found supabase. 
- A big enough LLM model can be very powerful, however I want this project can be run free forever. I found Qwen model can run locally, however for a complex prompting & tool calls might lead to slow response time, and inaccurate results. In order to simplify the reasoning, I designed a set of operator like set, add, cancel,... by that the LLM model can extract it without memory and response time just in a few seconds [see the report](https://github.com/vungdv/coco/blob/main/apps/zalo-order-assistant/reports/extractor-accuracy-v2.md). 

## 2. Polaris Assistant: an AI agent that cannot buy by mistake

**What it is.** AI is a game changer, as a practitioner in softwar development beside reading article such as [this one](https://arxiv.org/html/2606.05608v1#bib.bib14) I'm very eager to put it into my practical way. So I set objectives to figure out: 
- What is spec-driven development?
- How does it impact on traditional software development like programming languages (c#, java, python), testing, document, review, ...
- My technical focus: stability design, observability with AI component
- AI agent as a supporter to human, how can a system control the intentions, decisions

There are still a lot of open questions I haven't touched on such as: 
- Evaluation & improvement for the AI agent.
- Use of existing coding framework (such as Spring AI, LangChain, Pydantic AI, LangGraph with embeđing store) to save effort in common works for agent workflow, tool-call, multi-agent orchestration

**My part.** Design and development. 
- I defined the high-level of the requirements
- I designed the high-level architecture and choosed technical stuffs such as k8s, kafka, redis, REST, CloudEvent
- I defined the components and how do they communication 
- I review, re-structure, code myself for the core components such as AssistantChatService which handles the agent flow.
- I defined test strategy, give out the guideline to agent to structure the tests not only by types (end-2-end, integration, unit-tets), also to clasify or label them by feature, core flows, or group by main-flow, input-validation, edge-cases. 

**Stack.** Java 21, Spring Boot, PostgreSQL, Kafka, Redis, Keycloak (OAuth2/OIDC), MCP, Gemini or Qwen, OpenTelemetry with Grafana, Docker Compose, local Kubernetes.

**Evidence.** [Repository](https://github.com/vungdv/polaris-assistant), including architecture decisions and an open risk register.

**One hard problem.** Figure out what the challenges are of adding an AI agent to an enterprise system. From my experience of working with enterprise systems, I know they're not as good as they promise in their brochures, especially in terms of stability & reliability. When an AI agent is involved, it makes the situation even worse. At first I just mixed my prompt with tools and sent it to an LLM for a reasoning loop; the success rate was terrible, and for multiple-intention requests the agent hallucinated and gave out weird actions. I designed intention map, and given each route specific tools, combining with TypeSafe to clasify the intent, finally the outcome reach a great result, the token usage is reduced. There are no officially evaluation so that I'm not able to provide a clear report.   

## 3. Career and Education Pathways (Startprofile)

**What it is.** A UK platform for teenagers' careers and education pathways. It builds each young person's profile of interests, strengths, goals and skills, then shows opportunities, pathways and progress towards them. The platform provided a limited customize solution by copying and modifying, and deploy into a dedicated instance. The goal was to rebuild the whole platform with location-based content and microservices.

**My part.** Full-stack engineer and technical architect. I analysed the old system, built a proof of concept, designed the new microservices and event store architecture, created the Azure delivery pipeline and wrote the data migration tool. I worked directly with client Product Manager.

**Stack.** ASP.NET Core, EF Core, Dapper, OAuth2, .NET Identity, Orchard Core, Angular, AKS.

**Evidence.** Client work; I can explain the architecture in detail.

**One hard problem.** They came with a request to rebuild the system into new technology so it can be easy to deploy, scale, ...
In the first month while we're in a knowledge transfer stage, I drafted a solution with an opensource headless content management system, implemented some use cases and discussed with client's technical leader. He liked it and moved it to product manager & CEO. I prepared a presentation to demonstrated their challenges, what a good solution look like to solve those challenges, and finally showed them the PoC. From the original approach I don't believe on the success of the project especially it run through covid pandamic, however we delivered it faster, cheaper, and beyond their expectation.

# Screening questions
1. Describe an AI or LLM feature you shipped. What broke, and how did you fix it?

In Coco, beside the design with a set of operator to simplify the reasoning, there were another problem with the date, user can pre-order for like "ngày mai" (tomorrow), "ngày kia" (day after tomorrow) so it lead to the LLM model halluciated the date. I built a measured test set, and dates were only 86% right: "Friday" came back as Sunday, and "31/11" was accepted as a real date. Each mistake looked like a valid order, so the cook would prepare the wrong number of meals with no warning.

I fixed it by providing a day word table of exactly those dates into the prompt so if user say "ngày mai" (tomorrow) the model know exactly the date. The result is very promise with 100% case passes [see the report](https://github.com/vungdv/coco/blob/main/apps/zalo-order-assistant/reports/extractor-accuracy-v2.md)

This is a very simple agent so I didn't focus much on the agent code, and just review and update the test cases in [messages.jsonl](https://github.com/vungdv/coco/blob/main/apps/zalo-order-assistant/tests/fixtures/messages.jsonl) and the accuracy report.

2. When an AI coding tool produces code that looks right but isn't, how do you catch it? Give a real example.

I believe in using spec-driven development would improve a lot the way we using AI in development. I use top-down approach to write the requirements, design, tasks then ask AI coding tool to generate a spike work. Reviewing the spike generated code should focus on: 
- Scope of the changes
- Code structure for maintainable 
- Verification (here is the tests)

If the change include a new UI, we can ask claude to provide a mockup, it's better to ask several options. We will review them and give out the description on what we want & why (like in coco it's for mobile first, use finger with swipe geture a lot)?

Example, when I was implementing [a micro-frontend with webcomponent](https://github.com/vungdv/micro-frontend-webcomponent/tree/main/apps), for some first spikes, the app was worked fine, all unit-tests are passed. But when I looked into the code, the structure is so hard to understand, when I wanted to add more components or apps, the changes look weird as it changed the places that are not intentional. So I deciđed to re-design it, the shell behavior look like an orchestrator so I hinted it with mediator pattern, I updated the description for each component. Finally, regenerated the code from re-define spec.

3. How would you set up row-level security in Supabase so staff only see their own division's records?

How the security work in supabase?
- User auth: for this case, each custom use their own database for data protection, limitation, and outages configuration. When any user login, their jwt will be shared at database level via auth. So we could check such as auth.uid() at database level. 
- Define membership data model of division and the relationship to other data like records: one-one, one-to-many or many-to-many. Only specific role has permision to change data in membership.  
- Use PostgreSQL POLICY feature to defines row-level access rules

For simple, given we have records table, and users belong to a single division so we have following tables:
- divisions
- user_profiles (has user_id, division_id, role)
- records (has division_id)

Then we create POLICY to
- Protect divisions and only accept admin role

```sql
-- the role can be stored in the app_metadata and available as a claim in auth.
-- we could use user_profiles with a hook to provide the same claim.
alter table public.divisions enable row level security;

-- Staff can see their own division; admins can see all of them
create policy "divisions_select" on public.divisions
  for select to authenticated
  using (id = public.current_division_id() or public.is_admin());

-- Only admins can create, rename or delete divisions
create policy "divisions_admin_write" on public.divisions
  for all to authenticated
  using (public.is_admin())
  with check (public.is_admin());

-- Membership: users read their own profile, only admins change it
-- (so staff can't move themselves into another division)
alter table public.user_profiles enable row level security;

create policy "profiles_select" on public.user_profiles
  for select to authenticated
  using (user_id = auth.uid() or public.is_admin());

create policy "profiles_admin_write" on public.user_profiles
  for all to authenticated
  using (public.is_admin())
  with check (public.is_admin());
```
- Protect records
```sql
alter table public.records enable row level security;

-- Read: only records of the caller's division
create policy "records_select" on public.records
  for select to authenticated
  using (division_id = public.current_division_id());

-- Insert: can only create records in their own division
create policy "records_insert" on public.records
  for insert to authenticated
  with check (division_id = public.current_division_id());

-- Update: can only touch their division's rows, and can't move a row
-- to another division
create policy "records_update" on public.records
  for update to authenticated
  using (division_id = public.current_division_id())
  with check (division_id = public.current_division_id());

-- Delete: own division only
create policy "records_delete" on public.records
  for delete to authenticated
  using (division_id = public.current_division_id());

-- Index the column every policy filters on
create index if not exists records_division_id_idx on public.records (division_id);
```

- For testing we could use pgTAP to validate
```sql
-- an example of a test to validate user can't change division_id into others.
begin;
select plan(1);

-- setup as postgres: staff user in division A, a record in A
insert into auth.users (id, email) values ('00000000-0000-0000-0000-0000000000a1', 'staff-a@test.local');
insert into public.divisions (id, name) values ('00000000-0000-0000-0000-00000000000a', 'A'), ('00000000-0000-0000-0000-00000000000b', 'B');
insert into public.user_profiles (user_id, division_id, role) values ('00000000-0000-0000-0000-0000000000a1', '00000000-0000-0000-0000-00000000000a', 'staff');
insert into public.records (id, division_id, title) values ('10000000-0000-0000-0000-00000000000a', '00000000-0000-0000-0000-00000000000a', 'A record');

-- act as that staff user
set local role authenticated;
select set_config('request.jwt.claims', '{"sub":"00000000-0000-0000-0000-0000000000a1"}', true);

-- moving the record to division B must fail the WITH CHECK (42501)
select throws_ok(
  $$ update public.records set division_id = '00000000-0000-0000-0000-00000000000b'
     where id = '10000000-0000-0000-0000-00000000000a' $$,
  '42501', null, 'staff cannot move a record into another division');

select * from finish();
rollback;
```

4. Which accounting, Microsoft 365 or other business APIs have you integrated, and what was the hardest part?

I haven't do any integration with those system, however I have several experience when integrate with the other enterprise system like
- M-Files for document management
- Strike: payment reconciliation integrations using webhooks with HMAC authentication.
- IBM FileNet &  ABBYY Flexicapture.

Integration points is the first stability anti-patterns mentioned in a book by Michael T. Nygard. 
- A failure in our application might propagate to third-party systems.
- An issue in a third-party service might propagate back to our application.

Example back in 2020, I built a rule engine service to notify customer about any delivery-problem of their order. Everything work perfectly until a day the number of email/sms suddently go up 1000 times. The orchestrator (Nifi) is down for three-day and the SRE just didn't manage to monitor that. The money was lost. 

After that incident, I learned a lot about design for such a situation like rate-limit, or we should use CloudEvent, and the app could check itself that the events are comming in correctly instead of relying fully on the infrastructure. 

There are also other problems like data model, api combatibility version, ...

