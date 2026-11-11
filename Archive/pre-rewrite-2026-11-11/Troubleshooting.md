# Troubleshooting

## Purpose

This page lists common operational issues and practical checks.

## Connection and Authentication Issues

### Symptoms

- Publish Service cannot connect
- Authentication fails

### Checks

- Confirm server URL is correct and reachable.
- Confirm account has webmaster permissions.
- If using API key credentials, verify key ID and secret are entered in the correct fields.

## Albums Do Not Match Expected Structure

### Symptoms

- Missing imported albums
- Linking does not match expected parent/child relationships

### Checks

- Re-run Import Albums.
- Re-run Check and Link Piwigo Structure.
- Check for duplicate sibling album names on Piwigo.

## Sort Order Not Updating as Expected

### Symptoms

- Piwigo order remains manual/custom from a previous publish
- Automatic sort mode change in Lightroom is not reflected

### Checks

- Confirm Lightroom collection is in custom/manual order.
- Confirm Synchronise Photo Sort Order is enabled.
- If companion features are needed, confirm [Server-Side Companion Plugin](Server-Side-Companion-Plugin.md) is installed and active.
- Verify or set album sort mode to manual on Piwigo when needed.

## Comments Sync Is Slow or Incomplete

### Symptoms

- Publish takes longer than expected
- Not all comments appear immediately

### Checks

- Review comment settings in Publish Manager:
  - Synchronise comments as part of a Publish Process
  - Only include Published Photos
- Use Refresh in the Library Comments panel.
- Remember comments added on Piwigo appear in LrC on next sync event.

## Logging and Diagnostics

- On Windows, Lightroom logs may be UTF-16LE encoded.
- Use an editor that supports UTF-16LE when reviewing logs.

## Related Pages

- [Installation and Setup](Installation-and-Setup.md)
- [Compatibility and Requirements](Compatibility-and-Requirements.md)
- [Known Limitations](Known-Limitations.md)
- [Development Notes and Roadmap](Dev-Roadmap.md)

---
[⬆ Back to Home](Home.md)
