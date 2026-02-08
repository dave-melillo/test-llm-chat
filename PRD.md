# Product Requirements Document: LLM Chat Test App

**Item ID:** XM-MLE5WRI4  
**Version:** 1.0  
**Date:** 2026-02-08  
**Author:** Beast (Hank McCoy)  
**Status:** TEST 3 of 3 - X-Men Validation

---

## 1. Summary

### What Are We Building?
A lightweight, ChatGPT-style web application that enables users to have conversations with an LLM through a clean, intuitive interface. This is the third validation test for the X-Men agent framework, focused on demonstrating simple LLM integration and deployment patterns.

### Why?
- Validate X-Men agent capability to build and deploy LLM-powered applications
- Establish reusable patterns for chat interfaces
- Test Vercel deployment workflow
- Create reference implementation for future chat-based tools

### Core Value Proposition
A zero-friction chat interface that "just works" - minimalist, fast, and demonstrably functional.

---

## 2. Research

### Chat Interface Patterns
**Key Findings:**
- Modern chat UIs use bottom-anchored input fields with auto-scrolling message lists
- Message bubbles differentiate user vs. assistant with visual styling (alignment, color)
- Loading states during API calls prevent user confusion
- Auto-focus on input field improves UX
- Keyboard shortcuts (Enter to send, Shift+Enter for newline) are expected

### OpenAI API Integration
**Technical Considerations:**
- OpenAI Chat Completions API is the standard endpoint
- Models: GPT-4 or GPT-3.5-turbo recommended for chat
- Streaming responses improve perceived performance but add complexity
- Rate limiting: 3 requests/min (free tier) to 3,500/min (paid)
- Token limits: Context window management required for long conversations

**Security:**
- API keys must NEVER be exposed client-side
- Server-side proxy or API routes required for secure key usage
- Environment variables for secrets (`.env.local` in Next.js)

### Technology Stack Options

| Stack | Pros | Cons | Recommendation |
|-------|------|------|----------------|
| **Next.js + React** | API routes for backend, optimized Vercel deployment, modern DX | Heavier bundle, more boilerplate | ✅ **RECOMMENDED** |
| **Vanilla JS + Node** | Minimal, educational, full control | Manual setup, no framework benefits | Alternative |
| **React + Vite + Express** | Fast dev server, flexible | Two deployment targets, more complex | Not recommended |

### Vercel Deployment
- Native Next.js support with zero-config deployment
- Environment variables managed via Vercel dashboard or CLI
- Automatic HTTPS, CDN, and serverless functions
- GitHub integration for continuous deployment

---

## 3. Definition of Done

### Functional Requirements
- ✅ User can type a message into a text input field
- ✅ User can submit message via button click or Enter key
- ✅ Conversation history displays all messages (user + assistant)
- ✅ User messages visually distinguished from assistant messages
- ✅ Loading indicator shown while waiting for LLM response
- ✅ Assistant response appears in conversation after API call completes
- ✅ New messages auto-scroll into view
- ✅ Conversation persists during session (resets on page reload acceptable for MVP)

### Technical Requirements
- ✅ OpenAI API integrated via secure backend endpoint
- ✅ API key loaded from environment variable (`OPENAI_API_KEY`)
- ✅ Error handling for API failures (network, rate limit, invalid key)
- ✅ Responsive design (works on mobile and desktop)
- ✅ Deployed to Vercel with public URL
- ✅ GitHub repo updated with source code

### Quality Gates
- ✅ Application loads without console errors
- ✅ Successful end-to-end test: send message → receive response
- ✅ API key not visible in client-side code or network requests
- ✅ No crashes on empty input or rapid successive messages

---

## 4. Tooling Choices

### Recommended Stack
**Framework:** Next.js 14+ (App Router)  
**Language:** TypeScript (optional but preferred) or JavaScript  
**Styling:** Tailwind CSS (fast, utility-first) or CSS Modules  
**LLM Provider:** OpenAI (GPT-3.5-turbo for speed/cost, GPT-4 for quality)  
**Deployment:** Vercel  
**Version Control:** GitHub (repo already created)

### Dependencies
```json
{
  "openai": "^4.x.x",
  "next": "^14.x.x",
  "react": "^18.x.x",
  "react-dom": "^18.x.x"
}
```

### API Key Management
- **Local Development:** `.env.local` file (not committed)
- **Production:** Vercel environment variables via dashboard or `vercel env`
- **Key Source:** `/Users/dave/clawd/keys.env` (OPENAI_API_KEY)

---

## 5. Current System Context

### Existing Assets
- **Workdir:** `/Users/dave/clawd/test-llm-chat`
- **GitHub Repo:** https://github.com/dave-melillo/test-llm-chat
- **API Key Location:** `/Users/dave/clawd/keys.env` (OPENAI_API_KEY)

### Assumptions
- Repo is initialized but may be empty
- Vercel account is available and linked
- OpenAI API key is valid and has available quota
- This is a test/validation project (not production-critical)

### Constraints
- Must use provided API key
- Must deploy to Vercel
- Must be web-based
- Must demonstrate LLM chat capability

---

## 6. Phases

### Phase 1: Foundation (MVP)
**Goal:** Working local chat interface with OpenAI integration

**Tasks:**
1. Initialize Next.js project with TypeScript/Tailwind
2. Create chat UI component (messages list + input field)
3. Build API route (`/api/chat`) to proxy OpenAI requests
4. Implement frontend-to-backend message flow
5. Add basic styling (bubbles, colors, layout)
6. Test locally with API key from `keys.env`

**Deliverable:** Functional chat app running on `localhost:3000`

---

### Phase 2: Polish & Deploy
**Goal:** Production-ready deployment with UX refinements

**Tasks:**
1. Add loading states and error messages
2. Implement auto-scroll on new messages
3. Add keyboard shortcuts (Enter to send)
4. Responsive design adjustments
5. Configure Vercel environment variables
6. Deploy to Vercel
7. Verify end-to-end functionality on live URL

**Deliverable:** Live URL with working chat interface

---

### Phase 3: Documentation (Optional)
**Goal:** Clear instructions for replication

**Tasks:**
1. Write README.md with setup instructions
2. Document API key configuration
3. Add screenshots
4. Note limitations and future improvements

**Deliverable:** Updated GitHub repo with documentation

---

## 7. Priority Score

**Score: 4/5** (High Priority)

**Rationale:**
- Critical for X-Men validation sequence (TEST 3 of 3)
- Demonstrates core LLM integration capability
- Blocks final validation assessment
- Relatively quick to implement (reduces opportunity cost)

---

## 8. Complexity Score

**Score: S (Small)**

**Rationale:**
- Well-defined scope with clear boundaries
- Standard patterns (chat UI, API proxy, deployment)
- Minimal backend logic required
- Single-page application
- No authentication or database
- Estimated effort: 2-4 hours for experienced developer

**Risk Factors:**
- API key configuration errors (mitigated by clear docs)
- Rate limiting if API key is free tier (mitigated by error handling)
- First-time Vercel deployment friction (mitigated by platform maturity)

---

## 9. Technical Architecture

### Component Structure
```
/app
  /api
    /chat
      route.ts          # OpenAI API proxy
  page.tsx              # Main chat interface
  layout.tsx            # Root layout
  globals.css           # Global styles

/components
  ChatMessage.tsx       # Individual message bubble
  ChatInput.tsx         # Input field + submit button
  ChatHistory.tsx       # Scrollable message list
```

### Data Flow
1. User types message in `ChatInput`
2. Frontend sends POST to `/api/chat` with message + conversation history
3. API route appends message to history, calls OpenAI API
4. OpenAI response streamed/returned to frontend
5. Frontend appends assistant message to state
6. `ChatHistory` re-renders with new message

### State Management
- **Local Component State:** React `useState` for messages array
- **Message Format:**
```typescript
type Message = {
  role: 'user' | 'assistant' | 'system';
  content: string;
  timestamp?: number;
};
```

---

## 10. Security Considerations

### Critical Requirements
- ❌ **NEVER** expose `OPENAI_API_KEY` in client-side code
- ✅ Use Next.js API routes to keep key server-side
- ✅ Validate/sanitize user input before sending to OpenAI
- ✅ Implement rate limiting to prevent abuse (optional for test)
- ✅ Set reasonable max token limits to control costs

### Vercel Environment Variables
```bash
# Set via Vercel CLI or dashboard
OPENAI_API_KEY=sk-...
```

---

## 11. Success Metrics

### Validation Criteria
- [ ] Application deploys successfully to Vercel
- [ ] User can send a message and receive an LLM response
- [ ] Conversation history persists across multiple exchanges
- [ ] UI is clean and usable on desktop and mobile
- [ ] No API key exposure in client-side code
- [ ] Error states handled gracefully

### Test Scenarios
1. **Happy Path:** Send "Hello" → Receive greeting
2. **Multi-turn:** Ask follow-up question → Context maintained
3. **Error Handling:** Invalid API key → User sees error message
4. **Mobile:** Open on phone → UI is usable
5. **Performance:** Response time < 5 seconds for typical query

---

## 12. Future Enhancements (Out of Scope)

- Conversation persistence (localStorage or database)
- User authentication
- Multiple conversation threads
- Model selection (GPT-4 vs GPT-3.5)
- Streaming responses (real-time token display)
- Markdown rendering in messages
- System prompt customization
- Token usage tracking
- Share conversation feature

---

## 13. References

- **OpenAI API Docs:** https://platform.openai.com/docs/api-reference/chat
- **Next.js API Routes:** https://nextjs.org/docs/app/building-your-application/routing/route-handlers
- **Vercel Deployment:** https://vercel.com/docs/deployments/overview
- **GitHub Repo:** https://github.com/dave-melillo/test-llm-chat

---

## 14. Sign-Off

**Ready for Implementation:** ✅  
**Assigned To:** [Agent TBD]  
**Estimated Completion:** 2-4 hours  
**Dependencies:** Valid OpenAI API key, Vercel account  

---

*"The question is not whether we can build it, but whether we can build it elegantly."*  
— Beast
