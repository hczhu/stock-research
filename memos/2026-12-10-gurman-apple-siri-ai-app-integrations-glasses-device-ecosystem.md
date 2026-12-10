tags:: [[$AAPL]], [[Apple]], [[Siri]], [[AI-agents]], [[App-Store]], [[smart-glasses]], [[N50]], [[Visual-Intelligence]], [[AirPods]], [[HomeView]], [[iPhone-Duo]], [[$META]], [[Muse]], [[$GOOGL]], [[Android-XR]], [[OpenAI]], [[Dots]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-10
file-updated-at:: 2026-12-10

- ## Apple's AI plan: Siri as the connective tissue of every device, with iPhone apps exposed to Siri as the edge over Meta and Google
	- **Source**: Mark Gurman, Bloomberg Power On newsletter, "Apple Bets on Siri AI Apps as the Main Draw for Its Smart Glasses," November 15, 2026 (user-provided text). It is based on Gurman's sources inside Apple; plans may change.
	- **Thesis (Gurman's reporting)**: Apple wants **Siri AI to become the connective tissue of its hardware lineup**, much as **iCloud** anchored the product family in the early 2010s.
		- **The idea**: each device learns from its surroundings, shares context and works with the others.
		- **The differentiator**: Siri control of the **apps people already use on their iPhones**. Apple's view: "while Meta has the increasingly popular Muse agent, Apple has the App Store."
		- **The first test**: **smart glasses (code-named N50)**, planned for WWDC in June 2027.
		- **The risk**: whether Siri is capable enough, and whether enough developers support it.

- ## Siri app control: the core capability
	- **What shipped**: the **iOS 27.3 beta** (November 2026) adds a Siri function first promised in **2024**: precise control of apps and their individual features by voice and through the chatbot interface, rebuilt on new AI models.
		- **Timing**: Apple's own apps get it in the **iOS 27.3 release in December 2026**. **Full third-party developer support arrives in 2027.**
	- **How it works for developers**: developers expose specific functions in their **existing iOS apps** to Siri. Users then complete tasks by voice without opening or navigating the app.
		- **No glasses-specific apps**: developers don't need to build separate apps for the glasses.
		- **Precedent**: Gurman compares the push to Apple encouraging AR iPhone apps before Vision Pro.
	- **Examples Apple has in mind**:
		- **Travel and dining**: restaurant reservations (OpenTable) and ride booking (Uber, Lyft).
		- **Shopping and tickets**: coffee orders (Starbucks), shopping (Amazon) and movie tickets (Fandango).
		- **Monetization**: Gurman calls this "Apple's big AI monetization opportunity."
	- **Apple's own agent**: separately, Apple is exploring its own AI agent system, along the lines of **Muse, Dots, Grok Bot and Claude Duet**, for more complex tasks, possibly as early as **late 2027**. It isn't specifically tied to the glasses.

- ## Siri across Apple's devices, existing and new
	- | Device | Status | Role of Siri AI |
	  | --- | --- | --- |
	  | **iPhone** | Existing | Hosts the third-party apps and Siri integrations. Visual Intelligence is built into the Camera app. Everything else depends on it |
	  | **Smart glasses (N50)** | Planned for WWDC June 2027, shipping by end-2027. Hardware largely final; **software running behind**; delays possible | Siri is the main interface; no augmented-reality display ("**AirPods for your face**") |
	  | **Camera-equipped AirPods** | Late 2027, on track | Sensors and cameras "see" the surroundings and feed information to Siri |
	  | **HomeView smart display** | On sale since mid-November 2026 | A Siri-centered home hub; Gurman sees it as "a HomePod with a screen" |
	  | **Tabletop HomeView with robotic arm**, in-home security sensor and system | In development; delayed by software | Part of the "Visual Intelligence devices" family |
	  | **Apple Watch** | A "major rethink" in the works | Not detailed; its older chips are the basis of the glasses' processor |
	- **Glasses details**:
		- **Apps**: third-party apps **don't run on the glasses**. They stay on a paired, **recent iPhone**, like the first Apple Watch. There is **no Android support**.
		- **Hardware**: a pared-down **visionOS 28**, a custom chip derived from Apple Watch chips, a real-time vision engine and custom wireless parts.
		- **Connectivity**: Wi-Fi allows limited independent use, such as audio.
		- **Apple's own apps** handle basic functions: identifying buildings, recipe ideas from what's in the fridge, maps, calls and messages, notifications, translation, calendar, visual reminders, music and smart home control.
		- **Differentiation**: in-house hardware, many styles and colors, premium materials, extra sensors, "industry-leading" audio, slightly thinner than Meta's second-generation Ray-Bans, and a three-pin magnetic charger usable while worn. The overall experience "won't be dramatically different" from Meta's or Google's.
	- **Competition**:
		- **Meta and OpenAI**: Meta (Muse) and OpenAI (Dots, plus Jony Ive-designed hardware) build agents with third-party connectors that don't require mobile apps.
		- **Google**: Gemini and Android XR glasses (launched with Warby Parker and Gentle Monster) can extend Android's own large developer base to eyewear.

- ## Other Apple roadmap details (2027)
	- **iPhone's 20th anniversary year**: redesigned iPhone Pro, iPhone Duo 2, iPhone Air 2, iPhone 18 and 18e.
	- **iPad and Mac**: refreshed iPad, iPad Air and iPad Pro; M7, M7 Pro and M7 Max MacBook Pros; MacBook Neo and MacBook Air updates.
	- **Other devices**: an Apple Watch rethink and the tabletop robot.
	- **iPhone Duo 2 (V78)**: **Face ID** is the top priority, followed by an Action button, a telephoto camera and a thinner, lighter design. Face ID on the outer display is "a toss-up" for the fall 2027 model given the hardware deadline. Feedback on the first Duo won't reach hardware until the Duo 3.

- ## Memo's reading
	- **Apple's bet keeps apps at the center**: Apple's agent strategy routes Siri **through iOS apps**, with developers exposing app functions to Siri. Meta, OpenAI and Google use **connectors that don't need apps**.
		- **If Apple is right**: the App Store, and its developer leverage and commission, stay in the loop for AI tasks. That is Gurman's "monetization opportunity."
		- **The owner's view points the other way**: it says agents will talk to services directly through headless protocols, making apps unnecessary ([[Apple-AAPL-thesis]], "What Can Go Wrong?"). If connectors win, the app-intent route becomes a bridge to a model Apple doesn't control.
	- **The iPhone stays the hub, for now**: the glasses need a recent iPhone and won't work with Android. That protects iPhone lock-in and could drive upgrades, but limits the glasses to Apple's installed base. It fits Gurman's view that the slab phone is "here to stay" while the OS must change ([[2026-12-09-gurman-apple-innovators-dilemma-ios-to-ai-centered-os]]).
	- **Software is the recurring bottleneck**: the glasses, the robotic HomeView and the camera AirPods have all waited on AI software, and Siri app control arrives **2.5 years** after it was first demonstrated. Meta's Muse already runs on glasses and the Muse Charm ([[2026-12-10-gurman-meta-muse-charm-review-ai-device-vs-phone]]). Apple's timeline depends on Siri catching up.
	- **The developer ecosystem as a moat test**: Apple's edge rests on developers adopting Siri integrations in 2027. That is the same question as whether agent plug-ins replace touch apps as the developer surface.
