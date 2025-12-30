# Troubleshooting Guide

Common issues and their solutions.

## Workflow Execution Issues

### Workflow Fails Immediately

**Symptom:** Workflow stops at the first node with an error.

**Solutions:**
1. Check that all credentials are properly configured
2. Verify the Google Sheet ID is correct
3. Ensure APIs are enabled in Google Cloud Console
4. Check n8n logs for detailed error messages

### "Execution Timed Out"

**Symptom:** Long-running workflows fail after the timeout period.

**Solutions:**
1. Increase n8n timeout settings (self-hosted)
2. Break large batches into smaller chunks
3. Add more wait nodes between API calls
4. Check if external APIs are responding slowly

### "Cannot Read Property of Undefined"

**Symptom:** JavaScript code nodes fail with this error.

**Solutions:**
1. Check if previous nodes returned empty data
2. Add null checks in your code:
   ```javascript
   const value = item.json?.property || 'default';
   ```
3. Use the "Always Output Data" option on previous nodes

---

## API-Specific Issues

### Apify Errors

#### "Actor run failed"
- Check your Apify account credits
- Verify the actor is still available
- Try running the actor manually in Apify console

#### "No data returned"
- LinkedIn profile might be private
- Rate limiting may have kicked in
- Wait and retry after some time

#### "Invalid input"
- Check the JSON body format
- Verify profile URLs are valid
- Ensure usernames don't include the full URL

### Google Sheets Errors

#### "Spreadsheet not found"
- Verify the Document ID is correct
- Check that the Google account has access
- Re-authorize the credential

#### "Sheet not found"
- Tab names are case-sensitive
- Check for extra spaces in tab names
- Create missing tabs manually

#### "Quota exceeded"
- Google Sheets has read/write limits
- Add delays between operations
- Consider batching writes

### Gmail Errors

#### "Mail delivery failed"
- Check recipient email is valid
- Verify sender account is not suspended
- Gmail may be blocking automated sends

#### "Daily limit exceeded"
- Gmail limits automated sends
- Spread sends across multiple days
- Consider using a transactional email service

### OpenAI Errors

#### "Rate limit reached"
- Wait and retry
- Reduce batch size
- Upgrade your OpenAI plan

#### "Context length exceeded"
- Reduce input text length
- Summarize long content before sending
- Use a model with larger context window

---

## Data Issues

### Duplicate Leads

**Symptom:** Same leads appearing multiple times.

**Solutions:**
1. Check the deduplication logic in Workflow 2
2. Verify profile URL normalization is working
3. Clear and rebuild the ProcessedLeads sheet

### Missing Email Addresses

**Symptom:** Most leads have no email.

**Solutions:**
1. Enable Apollo.io enrichment in Workflow 4
2. Accept that many LinkedIn profiles don't expose emails
3. Use LinkedIn DM for leads without email

### Incorrect Data Mapping

**Symptom:** Data appearing in wrong columns.

**Solutions:**
1. Check column mappings in Google Sheets nodes
2. Verify field names match between workflows
3. Use "Map Automatically" and verify mappings

---

## Scheduling Issues

### Workflow Not Running on Schedule

**Solutions:**
1. Ensure workflow is set to "Active"
2. Check the Schedule Trigger configuration
3. Verify n8n instance is running continuously
4. Check n8n execution logs

### Workflows Running Too Frequently

**Solutions:**
1. Adjust the schedule interval
2. Add conditions to prevent duplicate processing
3. Check for multiple trigger nodes

---

## Performance Issues

### Workflow Running Slowly

**Solutions:**
1. Reduce batch sizes
2. Add parallel processing where possible
3. Remove unnecessary nodes
4. Check API response times

### High API Costs

**Solutions:**
1. Reduce scraping frequency
2. Lower the number of posts/reactions to scrape
3. Cache results to avoid re-scraping
4. Use free tier limits effectively

---

## Debugging Tips

### Enable Workflow Logging

In self-hosted n8n, set:
```bash
N8N_LOG_LEVEL=debug
```

### Test Individual Nodes

1. Click on a node
2. Click "Execute Node"
3. Check the output data

### Use Sticky Notes

Add sticky notes to document:
- Expected data formats
- Known issues
- Configuration requirements

### Check Execution History

1. Go to "Executions" in n8n
2. Find failed executions
3. Click to see detailed error information

---

## Getting Help

If you're still stuck:

1. **Check n8n Community:** [community.n8n.io](https://community.n8n.io/)
2. **Apify Support:** [apify.com/contact](https://apify.com/contact)
3. **Open an Issue:** Create an issue in this repository with:
   - Error message
   - Workflow step that failed
   - What you've already tried
