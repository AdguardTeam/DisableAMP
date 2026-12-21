<!--
This comment is used to simplify checking local copies of the file. Bump this
number every time a significant change is made to this file.

AdGuard-Project-Version: 1
-->

# Security Policy

## <a href="#scope" id="scope" name="scope">Scope</a>

Disable AMP by AdGuard is a userscript for userscript managers and AdGuard for
Android. It rewrites AMP and Yandex Turbo links, redirects to canonical pages,
and is not a security boundary.

We trust the browser and device the user controls, and the userscript host and
scripts they choose.

We design against websites or anyone controlling markup, links, or AMP and
Turbo metadata the script processes. Those inputs, including canonical and
redirect targets, are untrusted.

The closer a report matches the threat model above, the faster we act on it.
See [How we triage reports](#triage).

## <a href="#report" id="report" name="report">Reporting vulnerabilities</a>

Please report vulnerabilities through [GitHub Security Advisories][advisories].

> [!IMPORTANT]
> Please don’t open public issues for security vulnerabilities.

Please attach a minimal reproduction: a minimal HTML page, a URL that triggers
the rewrite or redirect, or short steps with the relevant DOM markup. Tell us
what the attacker controls and what they need.

### <a href="#report-email" id="report-email" name="report-email">Email</a>

You can also send a copy of your report by email to <security@adguard.com>. To
make sure that your report reaches us, please:

1. Include the words “Disable AMP by AdGuard” and “vulnerability” in the
   subject line as well as a short description of the vulnerability. For
   example:

   > Disable AMP by AdGuard vulnerability: possible unintended redirect

1. Make sure that the message body contains a clear description of the
   vulnerability.

1. Keep the report short: describe the problem and how to reproduce it.

If we have not replied within 7 days, send a follow-up to
<security@adguard.com> with the word “vulnerability” in the subject line.

> [!TIP]
> See also AdGuard’s [Responsible Disclosure Program (PDF)][rdp].

[advisories]: https://github.com/AdguardTeam/DisableAMP/security/advisories/new
[rdp]:        https://agrd.io/rdp

## <a href="#triage" id="triage" name="triage">How we triage reports</a>

We read every report and reply to each one that describes a concrete,
reproducible problem. If the report matches the threat model above, we aim for
a fix in a regular release and credit you in the advisory.

If a similar report has already been submitted, we will inform you about that.

Some reports only make sense with an attacker who already controls the browser,
the device, or another trusted component. For such reports, we may not publish
an advisory. If you are not sure where your report falls, write to
<security@adguard.com> and describe the issue.
