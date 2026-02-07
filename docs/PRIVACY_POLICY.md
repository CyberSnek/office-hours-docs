# Privacy Policy

**Effective Date:** February 7, 2026
**Last Updated:** February 7, 2026

## Overview

Office Hours Tracker ("we", "our", or "the Service") is a personal productivity tool that helps you track your work hours via SMS, Telegram, or HTTP API. This privacy policy explains how we collect, use, and protect your information.

## Information We Collect

### Information You Provide
- **Phone Number**: Used as your unique identifier (E.164 format)
- **Work Hours Data**: Arrival times, departure times, hours worked, exempt days (sick, PTO, out of office)
- **Account Settings**: Timezone, target hours per day, API keys (if using HTTP API)
- **Telegram Information** (if using Telegram): Telegram user ID, chat ID, username, first name

### Automatically Collected Information
- **Message Content**: Your SMS/Telegram messages are processed to understand your intent (e.g., "arrived", "leaving", "9am-2pm")
- **Timestamps**: When you send messages and log hours
- **Usage Statistics**: Aggregate metrics about service usage (no personally identifiable information)

## How We Use Your Information

We use your information solely to provide the Office Hours Tracker service:

1. **Time Tracking**: Calculate your work hours and rolling averages
2. **Personalized Guidance**: Provide recommendations to help you meet your target hours
3. **Account Management**: Store your preferences (timezone, target hours)
4. **Service Communication**: Respond to your SMS/Telegram messages

## Third-Party Services

Your data is processed by the following third-party services:

### Anthropic Claude API
- **Purpose**: Natural language processing to understand your messages
- **Data Shared**: Message content only (phone numbers are redacted before sending)
- **Privacy Policy**: https://www.anthropic.com/privacy
- **Note**: We anonymize your phone number before sending messages to Anthropic

### Amazon Web Services (AWS)
- **Purpose**: Infrastructure hosting (Lambda, DynamoDB, Secrets Manager)
- **Data Stored**: All your data (encrypted at rest with AWS KMS)
- **Privacy Policy**: https://aws.amazon.com/privacy/
- **Region**: US East (N. Virginia)

### Twilio (if using SMS)
- **Purpose**: SMS message delivery
- **Data Shared**: Phone number, message content
- **Privacy Policy**: https://www.twilio.com/legal/privacy

### Telegram (if using Telegram Bot)
- **Purpose**: Message delivery via Telegram platform
- **Data Shared**: Telegram user ID, message content
- **Privacy Policy**: https://telegram.org/privacy

## Data Storage and Security

### Encryption
- **At Rest**: All data encrypted using AWS Key Management Service (KMS)
- **In Transit**: All communication over HTTPS/TLS

### Data Retention
- **Active Users**: Data retained while you actively use the service
- **Inactive Users**: After 90 days of inactivity, all your data is automatically deleted
- **Individual Entries**: Time entries expire 70 days after creation
- **Immediate Deletion**: You can delete all your data anytime by texting "STOP"

### Access Control
- **Authentication**: Phone number-based identity with signature validation (Twilio HMAC-SHA1, Telegram secret tokens, API HMAC-SHA256)
- **Authorization**: Only you can access your data using your phone number
- **No Sharing**: We never sell, rent, or share your personal data with third parties for marketing purposes

## Your Rights

### Access and Correction
- Text "status" to view your current statistics
- Text "show last week" to view your recent time entries
- Text "set target [hours]" to update your target hours
- Text "set timezone [timezone]" to update your timezone

### Data Deletion
- **Immediate Deletion**: Text "STOP", "UNSUBSCRIBE", or "DELETE" to permanently delete all your data
- **Confirmation Required**: You'll be asked to confirm before deletion
- **Irreversible**: Deletion cannot be undone

### Opt-Out
- Text any opt-out keyword (STOP, STOPALL, UNSUBSCRIBE, CANCEL, QUIT, DELETE) to unsubscribe and delete all data

## Children's Privacy

This service is not intended for children under 13. We do not knowingly collect information from children under 13. If you believe a child has provided information to us, please contact us immediately.

## Changes to This Policy

We may update this privacy policy from time to time. The "Last Updated" date at the top indicates when changes were made. Continued use of the service after changes constitutes acceptance of the updated policy.

## Data Breach Notification

In the unlikely event of a data breach affecting your personal information, we will notify you via SMS/Telegram within 72 hours of discovering the breach.

## International Users

This service is hosted in the United States. By using the service, you consent to the transfer of your information to the United States.

## Contact Us

For privacy-related questions or concerns:
- **GitHub Issues**: https://github.com/CyberSnek/office-hours-tracker/issues
- **Delete Your Data**: Text "STOP" to your phone number

## Legal Basis for Processing (GDPR)

If you are in the European Economic Area (EEA), our legal basis for processing your information is:
- **Consent**: You explicitly consent by replying "YES" when first using the service
- **Contract**: Processing is necessary to provide the service you requested
- **Legitimate Interest**: Improving service quality and security

## California Privacy Rights (CCPA)

California residents have additional rights:
- **Right to Know**: What personal information we collect and how it's used
- **Right to Delete**: Request deletion of your personal information (text "STOP")
- **Right to Opt-Out**: Opt-out of data collection (text "STOP")
- **Non-Discrimination**: We will not discriminate against you for exercising your rights

## Summary

**What we collect**: Phone number, work hours, message content
**Why**: To provide time tracking and guidance
**Who sees it**: Only you and our service processors (AWS, Anthropic Claude API)
**How long**: Until you delete it, or 90 days of inactivity
**Your control**: Text "STOP" anytime to delete everything

---

*This privacy policy is provided in good faith and constitutes our commitment to protecting your privacy.*
