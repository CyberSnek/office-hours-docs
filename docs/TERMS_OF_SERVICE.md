# Terms of Service

**Effective Date:** February 7, 2026
**Last Updated:** February 7, 2026

## Agreement to Terms

By using Office Hours Tracker ("the Service"), you agree to these Terms of Service. If you do not agree, do not use the Service.

## Description of Service

Office Hours Tracker is a personal productivity tool that helps you track work hours via SMS, Telegram, or HTTP API. The Service:
- Logs your arrival and departure times
- Calculates rolling averages over 8 weeks
- Provides personalized guidance to help you meet target hours
- Allows exempt day tracking (sick days, PTO, out of office)

## Eligibility

You must be:
- At least 13 years old
- Capable of entering into a binding contract
- Not prohibited from using the Service under applicable law

## User Consent and Registration

### Initial Consent
When you first text the Service, you will receive a consent request explaining:
- What data we collect
- How we use your data
- Third-party processors (Anthropic Claude API)
- Your right to opt-out

You must reply "YES" to explicitly consent before the Service begins tracking your hours.

### Phone Number as Identity
Your phone number (in E.164 format) serves as your unique identifier. Do not share your phone number with others who should not access your account.

## Acceptable Use

### You May
- Use the Service for personal work hour tracking
- Log arrival/departure times and time ranges
- Mark exempt days (sick, PTO, out of office)
- View your statistics and history
- Set personal targets and timezone preferences
- Delete your data at any time

### You May Not
- Use the Service for illegal purposes
- Attempt to gain unauthorized access to the system
- Send spam, malicious code, or harmful content
- Abuse the Service to generate excessive costs (API rate limits apply)
- Impersonate others or use phone numbers you don't own
- Reverse engineer, decompile, or disassemble the Service

## Service Availability

### Uptime
We strive for high availability but do not guarantee 100% uptime. The Service may be unavailable due to:
- Scheduled maintenance
- Technical issues with third-party services (AWS, Twilio, Telegram, Anthropic)
- Force majeure events

### No Warranty
The Service is provided "AS IS" without warranties of any kind, express or implied, including but not limited to:
- Merchantability
- Fitness for a particular purpose
- Accuracy of time calculations
- Uninterrupted access

## Costs and Fees

### Service Fees
- **Basic Service**: FREE (no charge from Office Hours Tracker)
- **SMS Messages**: Standard message and data rates from your carrier may apply
- **Telegram**: FREE
- **HTTP API**: FREE

### Your Responsibility
You are responsible for:
- Your mobile carrier's SMS fees (if using SMS)
- Internet/data charges (if using Telegram or HTTP API)
- Ensuring you have an active phone number

## Data and Privacy

### Data Collection
By using the Service, you consent to the collection and processing of:
- Your phone number
- Work hour data (arrival, departure, hours worked)
- Message content (for natural language processing)
- Account settings (timezone, target hours)

See our [Privacy Policy](PRIVACY_POLICY.md) for complete details.

### Data Deletion
You can delete all your data at any time by:
- Texting "STOP", "UNSUBSCRIBE", or "DELETE"
- Confirming deletion by replying "YES"

All data is permanently deleted within seconds and cannot be recovered.

### Automatic Deletion
Your data is automatically deleted after:
- 90 days of account inactivity (no messages sent)
- 70 days for individual time entries (TTL expiration)

## Third-Party Services

The Service relies on third-party providers:

### Anthropic Claude API
- Natural language processing for message understanding
- Your phone number is redacted before messages are sent to Anthropic
- Subject to Anthropic's Terms: https://www.anthropic.com/legal/consumer-terms

### Amazon Web Services (AWS)
- Infrastructure hosting (Lambda, DynamoDB, API Gateway, Secrets Manager)
- Subject to AWS Customer Agreement: https://aws.amazon.com/agreement/

### Twilio (SMS only)
- SMS message delivery
- Subject to Twilio Terms: https://www.twilio.com/legal/tos

### Telegram (Telegram bot only)
- Message delivery via Telegram platform
- Subject to Telegram Terms: https://telegram.org/tos

We are not responsible for third-party service outages, data breaches, or policy changes.

## Intellectual Property

### Our Rights
The Service, including all code, design, and documentation, is owned by the Service provider and protected by copyright and other intellectual property laws.

### Open Source
The source code is available at https://github.com/CyberSnek/office-hours-tracker under the MIT License. You may use, modify, and distribute the code subject to the MIT License terms, but these Terms of Service still apply to use of the hosted Service.

### Your Data
You retain all rights to your personal data. By using the Service, you grant us a limited license to process your data solely for providing the Service.

## Limitation of Liability

TO THE MAXIMUM EXTENT PERMITTED BY LAW:

1. **No Liability for Damages**: We are not liable for any indirect, incidental, special, consequential, or punitive damages, including:
   - Lost profits or data
   - Business interruption
   - Missed work hours or targets
   - Inaccurate time calculations

2. **Maximum Liability**: Our total liability shall not exceed $100 USD or the amount you paid for the Service (which is $0), whichever is greater.

3. **Basis of Bargain**: These limitations apply regardless of the legal theory and even if we've been advised of the possibility of such damages. These limitations are fundamental elements of the agreement between you and us.

## Indemnification

You agree to indemnify and hold us harmless from any claims, damages, losses, liabilities, and expenses (including attorney fees) arising from:
- Your use or misuse of the Service
- Your violation of these Terms
- Your violation of any third-party rights
- Content you submit to the Service

## Termination

### By You
You may terminate your account at any time by texting "STOP" and confirming deletion.

### By Us
We may suspend or terminate your access if you:
- Violate these Terms
- Abuse the Service or generate excessive costs
- Engage in illegal activity
- Create security risks

We will provide notice when reasonably possible, but may terminate immediately for serious violations.

### Effect of Termination
Upon termination:
- Your access to the Service ends immediately
- All your data is deleted within 24 hours
- These Terms survive termination where applicable (e.g., indemnification, limitation of liability)

## Changes to Terms

We may modify these Terms at any time. Changes are effective when posted. Continued use after changes constitutes acceptance. Material changes will be communicated via SMS/Telegram when reasonably possible.

## Dispute Resolution

### Informal Resolution
Before filing a claim, you agree to contact us via GitHub Issues to attempt informal resolution.

### Arbitration
Any disputes shall be resolved through binding arbitration rather than in court, except you may assert claims in small claims court if they qualify.

### Class Action Waiver
You agree to bring claims only in your individual capacity, not as a plaintiff or class member in any class or representative action.

### Governing Law
These Terms are governed by the laws of the United States and the state where the Service is operated, without regard to conflict of law provisions.

## Miscellaneous

### Entire Agreement
These Terms, along with our Privacy Policy, constitute the entire agreement between you and us.

### Severability
If any provision is found invalid or unenforceable, the remaining provisions remain in effect.

### No Waiver
Our failure to enforce any right or provision does not constitute a waiver of that right or provision.

### Assignment
You may not assign these Terms. We may assign these Terms to any successor or acquirer.

### Force Majeure
We are not liable for delays or failures due to circumstances beyond our reasonable control (natural disasters, war, pandemics, government actions, third-party service outages).

## Contact

For questions about these Terms:
- **GitHub Issues**: https://github.com/CyberSnek/office-hours-tracker/issues
- **Service Issues**: Text "HELP" to the Service

## Acknowledgment

BY REPLYING "YES" TO THE CONSENT REQUEST, YOU ACKNOWLEDGE THAT YOU HAVE READ, UNDERSTOOD, AND AGREE TO BE BOUND BY THESE TERMS OF SERVICE.

---

## Quick Summary (Not Legally Binding)

**What you agree to:**
- Use the Service responsibly
- Accept that it's provided "as is"
- Let us process your data as described in Privacy Policy
- Allow us to use third-party services (AWS, Anthropic Claude API)

**What we promise:**
- Protect your data with encryption
- Delete your data when you ask (text "STOP")
- Auto-delete after 90 days of inactivity
- Process your data only for providing the Service

**What to know:**
- Standard SMS rates may apply
- We're not liable for missed hours or inaccurate calculations
- You can delete everything anytime
- Changes to Terms are effective when posted

*This summary is for convenience only. The full Terms above are the legally binding agreement.*
