# Credentials Reference

Quick reference for all credentials required by the workflows.

## Required Credentials

| Credential | Type | Used In | How to Get |
|------------|------|---------|------------|
| Google Sheets OAuth2 | OAuth2 | All workflows | [Google Cloud Console](https://console.cloud.google.com/) |
| Apify API Token | API Key | Workflows 1, 2, 4 | [Apify Settings](https://console.apify.com/account/integrations) |

## Optional Credentials

| Credential | Type | Used In | How to Get |
|------------|------|---------|------------|
| Gmail OAuth2 | OAuth2 | Workflow 3 | Same as Google Sheets |
| OpenAI API | API Key | Workflows 4, 5 | [OpenAI Platform](https://platform.openai.com/api-keys) |
| Apollo.io | API Key | Workflow 4 | [Apollo Settings](https://app.apollo.io/#/settings/integrations/api) |
| Lemlist | API Key | Workflow 5 | [Lemlist Integrations](https://app.lemlist.com/settings/integrations) |

## Credential Setup in n8n

### Adding a New Credential

1. Go to **Settings** → **Credentials**
2. Click **Add Credential**
3. Search for the credential type
4. Fill in the required fields
5. Click **Save**

### Updating Workflow Credentials

After importing a workflow:
1. Open the workflow
2. Click on any node with a red warning
3. Select your credential from the dropdown
4. Save the workflow

## Security Best Practices

1. **Never commit credentials** to version control
2. **Use environment variables** when self-hosting n8n
3. **Rotate API keys** periodically
4. **Use separate credentials** for development and production
5. **Limit API scopes** to only what's needed

## Environment Variables (Self-Hosted)

If running n8n self-hosted, you can use environment variables:

```bash
# .env file
N8N_ENCRYPTION_KEY=your-encryption-key

# Optional: Pre-configure credentials
APIFY_API_TOKEN=your_token
OPENAI_API_KEY=your_key
```

Then reference them in n8n using the expression:
```
{{ $env.APIFY_API_TOKEN }}
```

## Troubleshooting Credentials

### "Credentials not found"
- Re-add the credential in n8n
- Ensure the credential name matches

### "Authorization failed"
- Re-authorize OAuth2 credentials
- Check if tokens have expired

### "Rate limit exceeded"
- Check your API plan limits
- Add wait nodes between API calls

### "Invalid API key"
- Verify the key is copied correctly
- Check if the key has been revoked
- Ensure you're using the correct key type (test vs production)
