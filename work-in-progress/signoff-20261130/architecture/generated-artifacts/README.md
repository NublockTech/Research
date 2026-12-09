# Generated artifact preservation

Historical PDF/ZIP artifacts are preserved losslessly, including older variants. Parse each part JSON, base64-decode contentBase64, verify partSha256, concatenate decoded parts by numeric part order, then verify artifactBytes and artifactSha256 against MANIFEST.json. Write only to an empty review directory. Do not execute extracted ZIP contents. These artifacts do not establish current implementation, security or runtime acceptance. ZIP text and extracted PDF text were scanned with zero gitleaks findings; no embedded code was executed.
