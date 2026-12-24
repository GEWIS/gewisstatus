status: operational
title: All services operational
date: 2026-12-15T15:07:05Z

<!-- ## Most websites not reachable due to TLS/SSL certificate error
We are aware most websites are not reachable due to a certificate error. We hope this is resolved somewhere Friday morning. But we will update if this is not the case. -->

<!-- ## Websites no longer accessible outside of campus/EduVPN.
The university has decided that websites hosted on campus are no longer accesible outside of campus, due to a [php2shell vulnerability](https://cert.europa.eu/publications/security-advisories/2026-018/).This means that all websites from GEWIS are no longer available outside the campus. Please come to campus or use the EduVPN. 

### Update 00:09 22 Oct.
We have patched all of our systems, we have notified the university. We hope they will allow traffic from outside the campus again. -->

<!-- ## Maintenance Schedule

- **Next maintenance window**: October 21, 2026, 16:00 - 18:00 Eindhoven time
- **Expected impact**: Due to a [security vulnerability](https://cert.europa.eu/publications/security-advisories/2026-018/), we might take some services offline to remediate this. This impacts gewis.nl, the webmail, the wiki, the support system, and the simple webhosting. -->


<!-- ## Upcoming changes {icon=calendar color=blue}
-->
## Recent changes {icon=clock color=green}

### PDF tools at pdf.gewis.nl
We have replaced Stirling PDF with BentoPDF at [pdf.gewis.nl](https://pdf.gewis.nl). You can still merge, split, rearrange and edit PDFs at the same address, using your GEWIS account. PDFs are processed locally in your browser and are not uploaded to GEWIS servers. If you miss a tool or run into issues, please contact the [CBC](mailto:cbc@gewis.nl).

### Docking stations in the board room
PCs 1–6 in the board room have been replaced with docking stations. This means you can work on your own laptop, with your own tools and settings. All GEWIS data you might need is available through [GEWIS Cloud](https://cloud.gewis.nl) instead of the Windows shares.

- **What you need to do:** install the drivers your laptop needs for the docking stations. Instructions can be found on the wiki: [Docking stations](https://wiki.gewis.nl/books/digital/page/docking-stations).

### File server migration
All committee data has moved to a new file server. The "Shares (S:)" drive on the GEWIS PCs no longer works; your committee files are now available via Nextcloud at [cloud.gewis.nl](https://cloud.gewis.nl). FAQs and explanations can be found on the [wiki](https://wiki.gewis.nl/) under *GEWIS Cloud (Nextcloud)*.

### Corporate identity migration
Corporate identity has moved to the wiki (for a while now, with thanks to Maiko), and is no longer available via the Stijl website. You can find it [here](https://wiki.gewis.nl/books/corporate-identity).

### planka.gewis.nl -> kaneo.gewis.nl migration
As Planka recently [stopped supporting Single-Sign On](https://github.com/plankanban/planka/issues/1754) (our login via https://auth.gewis.nl/), we are forced to migrate to another project planning software. For this we decided https://kaneo.gewis.nl. The CBC is able to migrate cards, and will contact owners of the Planka boards about this. The only (relevant) thing that is not supported is multiple assignee's per card, [this might be coming in the future](https://github.com/usekaneo/kaneo/pull/1572).

### Simple webhosting
We are moving from https://webhost-mgmt.gewis.nl / https://webhost-auth.gewis.nl/ to a more simple webhosting setup, with a vscode browser interface. Committees will be migrated one-by-one, everything should keep working, except .htaccess files, if they are used.

### print.gewis.nl
We have moved away from printing via the desktops. Instead you can now print via https://print.gewis.nl, this is only available from desktops and netbird. This works very similar to https://print.tue.nl. Printing policy still applies.

### Netbird (https://nb.gewis.nl)
Netbird is a new overlay VPN that we use, and will use more often in the future. You can set it up via https://nb.gewis.nl/, if you need this.

## Short-term known issues {icon=warning color=amber}
- Nothing :)

## Longer-term known issues {icon=warning color=amber}
### gewisvdesktop.gewis.nl
The vdesktop environment has been very flakey. We are moving away from Windows, and the CBC does not have a lot of Windows knowledge anymore. Therefore, we will not be spending time into fixing this, and letting vdesktop slowly die out. Fixing this would take a lot of effort, time and frustration, which is not worth it.

### Cybercrisis aftermath
The following issues are known since the cybercrisis, please see [this GMM letter](https://gewis.nl/en/decision/document/2068) for more information. Since this letter, we have had more communication with LIS and are working on a full architecture change to allow this again. Hopefully before the next academic year. 

- **Mail not reachable off campus via mail clients:**
To access the email, either use the EduVPN, or use the [webmail client](https://webmail.gewis.nl/).

- **Various website might sometimes return "❌  Web page blocked!":**: This is known, but mostly out of our hands.

- **VPN/vdesktop for graduates not reachable:** Unfortunately, nothing we can do about this.

- **Receiving email on custom domains:** Besides @gewis.nl, @gehack.nl, and @barcommissie.nl, other custom email domain aliases - usually from fraternities and boards - do not work anymore. Again, there is nothing we can do about this.

## Contact {icon=mail color=red}

If you're experiencing issues not reflected here, please contact our support team at [cbc@gewis.nl](mailto:cbc@gewis.nl).
