FOODWISE AI

Scan it. Investigate it. Verify it. Understand what you're eating.

Live Demo: https://foodwiseaideploy.vercel.app/

Overview

FOODWISE AI is an evidence-based food safety, product authenticity, ingredient intelligence, and consumer-trust web platform. It combines barcode and QR verification, packaging inspection, ingredient-label OCR, nutrition and allergen analysis, recall/fraud alerts, laboratory report interpretation, and supply-chain traceability in a responsive web application.

Scientific & Product Boundary

FOODWISE AI is a decision-support platform—not a laboratory and not a guarantee that food is safe. Standard retail barcodes (GTINs) identify a product type rather than proving an individual packet is genuine, and phone photos cannot detect invisible chemicals, pesticides, heavy metals, or microbial toxins. Missing records are reported as Not verified rather than assumed counterfeit.

Key Features

Welcome Page & Separate Auth Flow: Dedicated landing page, tabbed Login / Sign Up with validation, 1-click demo role logins, and logout support.

Four Color-Coded Role Dashboards:

Consumer Dashboard (Emerald): Live camera barcode/QR scanner, factory registry + live Open Food Facts API lookup, dual-code QR/serial verification, FSSAI licence & expiry validator, live in-browser OCR (Tesseract.js), interactive packaging comparison slider, INS additive & allergen explorer, freshness tracker, and SHA-256 Evidence Vault.

Food Business Portal (Indigo): Register factory products and batch lots, and generate printable/downloadable scannable GS1 Digital Link QR codes.

Investigator Workspace (Amber): Moderate community reports, interpret laboratory reports with strict unit-mismatch protection, and query the AI assistant.

Admin Governance (Purple): Full Product Catalogue CRUD, user role management, and live system audit log.

Smart Shopping Mode & Basket Risk Audit: Side-by-side product nutrition comparison and consolidated basket allergen/sodium/sugar audit.

Evaluation Benchmark Suite: Controlled test runner measuring Match Precision, Mismatch Recall, and False Alert Rate with Chart.js visualization.

Full 5-Language Support & AI Help Bot: Translates UI, outcomes, and the floating AI Help Bot across English, हिन्दी, ಕನ್ನಡ, తెలుగు, and தமிழ், with Light/Dark mode and voice read-aloud.

Tech Stack

Frontend: HTML5, Tailwind CSS, JavaScript (plus React + Vite + Tailwind starter in foodwise-ai-web.zip)

Libraries & APIs: Open Food Facts API v2, Tesseract.js (OCR), Chart.js, QRCode Generator, Web Speech & BarcodeDetector APIs

Hosting: Vercel & GitHub
