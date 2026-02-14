Developed for the AWS AI for Bharat Hackathon (2025-26)
Unnati AI: Empowering Bharat through Voice
Unnati AI is a "Bharat-first" digital companion designed to bridge the digital and economic divide for rural communities. By turning complex digital interfaces into simple, local-language conversations, it empowers citizens to access government resources and helps vocational students secure their future.

🚀 Problem Statement
Millions of rural Indians and vocational students are digitally excluded due to literacy barriers and a lack of English-language proficiency. This prevents families from accessing critical government benefits (like PM-Kisan) and hinders skilled students from passing job interviews and securing placements.

✨ Our Solution
Unnati AI provides a voice-first, multilingual assistant that serves two primary needs:

Civic Helper: A voice assistant that helps users discover, understand, and apply for government schemes in their mother tongue.

Career Coach: A placement-readiness tool for ITI/Diploma students that matches their technical skills with jobs and conducts AI-driven mock interviews in local languages.

🛠️ Key Features
Voice-to-Voice Interaction: Full support for 12+ Indian languages (Hindi, Marathi, Tamil, etc.) using Amazon Polly and Transcribe.

Scheme Matchmaker: Personalized suggestions for government grants based on user profiles.

Mock Interview Simulator: Trade-specific technical interview practice (Electrician, Fitter, etc.) with real-time AI feedback.

Smart Document Summarizer: Simplifies 50-page government PDFs into 30-second voice summaries.

Low-Bandwidth Optimization: Designed to function efficiently on 2G/3G rural networks.

🏗️ Technical Architecture
The system uses a serverless, RAG (Retrieval-Augmented Generation) architecture on AWS:

Ingestion: Government and vocational data are stored in Amazon S3.

Processing: AWS Lambda orchestrates the flow between voice services and the AI brain.

Intelligence: Amazon Bedrock (Claude 3.5 Sonnet) processes queries using factual data from Bedrock Knowledge Bases.

Safety: Amazon Bedrock Guardrails ensure all interactions are ethical and safe.

Output: Amazon Polly delivers the final response in a natural, local-language voice.

🌟 Unique Selling Proposition (USP)
Unlike traditional job portals or government websites, Unnati AI is completely voice-driven, removing the literacy barrier entirely. It ensures that a student’s career is defined by their technical skill, not their fluency in English.

🎯 Impact & Alignment
Unnati AI is directly aligned with the Seven Chakras of AI for Bharat:

Bhashini (Language): Breaking the language barrier for the next billion users.

Shiksha (Education): Improving employability through AI-driven vocational coaching.

Jan Vishwas (Trust): Using secure, factual AI to provide reliable civic information.

🛤️ Roadmap
Integration with the Bharat Skills national database.

Pilot testing in rural Industrial Training Institutes (ITIs).

Expansion to offline-first edge processing for extremely remote regions.
