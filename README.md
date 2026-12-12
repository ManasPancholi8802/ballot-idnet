# Proxy voting check on ID reader .NET

Verifies a proxy before they cast a vote on someone's behalf. This repo is the ID reader .NET version (C#).

The proxy records a short selfie that is matched to their registered photo before the vote opens.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Setup

1. Start the document service on port 8082.
2. Run `dotnet run` and open the address the console shows.
3. Use flat, evenly lit photos of documents when you test.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Worth knowing

The document service returns raw JSON, not a wrapper. Check `errorCode` first.

## Going further

If you'd rather not wire each step up by hand, FaceOnLive's [idv-agent](https://github.com/faceonlive/idv-agent) packages ID + face + liveness into one flow.

Small PRs welcome. Nothing here is set in stone.
