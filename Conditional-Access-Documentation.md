<p>Documenting things sucks. If it involves a lot of klick(edi klack klack) in portals and copying information around even more. But there's hope. And it's called automation. For the Intune part Thomas Kurt did already an awesome job with his <a href="https://github.com/ThomasKur/IntuneDocumentation">IntuneDocumentation</a>.  Now the <a href="https://mwconcierge.azurewebsites.net/">Modern Workplace Concierge</a> is ready to help you with documenting your Conditional Access configuration. I promise you: we will get through this within under 15 minutes! Afterwards you can make an impression on your fellow Enterprise Mobility teammates.</p><h3 id="what-s-inside">What's inside?</h3><p>A Conditional Access policy is returned by the Microsoft Graph API in the following JSON representation:</p><!--kg-card-begin: markdown--><pre>
{
  "id": "714b5737-5f13-415e-bf96-d659f3a5928e",
  "displayName": "PROD - Admin protection - Azure management: Require MFA",
  "createdDateTime": null,
  "modifiedDateTime": null,
  "state": "enabled",
  "grantControls": {
    "operator": "OR",
    "builtInControls": [
      "mfa"
    ],
    "customAuthenticationFactors": [],
    "termsOfUse": []
  },
  "conditions": {
    "signInRiskLevels": [],
    "clientAppTypes": [],
    "platforms": null,
    "locations": null,
    "deviceStates": null,
    "applications": {
      "includeApplications": [
        "797f4846-ba00-4fd7-ba43-dac1f8f63013"
      ],
      "excludeApplications": [],
      "includeUserActions": []
    },
    "users": {
      "includeUsers": [
        "All"
      ],
      "excludeUsers": [],
      "includeGroups": [],
      "excludeGroups": [
        "04988d96-ad01-4569-9aee-a199a1cb4f8e"
      ],
      "includeRoles": [],
      "excludeRoles": []
    }
  },
  "sessionControls": null
}
</pre><!--kg-card-end: markdown--><p>That's not really human readable. Especially the object id's  (32 character UUIDs) make it difficult to guess to which users or apps a policy is assigned. But an API has definitely other goals than showing pretty formatted reports. </p><h3 id="time-to-shine">Time to shine</h3><p>Now it's time to shine for the <a href="https://mwconcierge.azurewebsites.net/">Modern Workplace Concierge</a>. He will process your conditional access policies and convert all the Object ID's like from included / excluded users, groups, directory roles and applications.</p><p>In order to perform the conversion from the object id's to display names the concierge asks the Microsoft Graph API under the following endpoints:</p><ul><li>https://graph.microsoft.com:443/beta/directoryRoleTemplates</li><li>https://graph.microsoft.com:443/beta/servicePrincipals</li><li>https://graph.microsoft.com:443/beta/groups</li><li>https://graph.microsoft.com:443/beta/users</li></ul><p>Additionally he uses a mapping table for other well known (but unfortunately not really nice documented Microsoft apps like the Azure Portal which contains a Object ID's and the display names of the app).</p><p>After hitting the "Create Documentation" button you can watch the concierge doing his work by expanding the messages tab which included the requests sent to the Graph API.</p><figure class="kg-card kg-image-card"><img src="https://tech.nicolonsky.ch/content/images/2020/04/Document-Conditional-Access-Policies.png" class="kg-image"></figure><p>When finished you will receive a CSV file containing your documentation.</p><h3 id="comma-separated-not-semicolon-separated-">Comma separated - not semicolon separated!</h3><p>When opening your file in Excel gives you a file like this - don't put the blame on the concierge! He's not having a hiccup. It's (the) Windows (list separator).</p><figure class="kg-card kg-image-card kg-card-hascaption"><img src="https://tech.nicolonsky.ch/content/images/2020/04/image-2.png" class="kg-image"><figcaption>Make sure to replace the list separator</figcaption></figure><p>The concierge exports the csv with comma delimited (separated) values. But Excel uses the Windows list separator which might be a semicolon based on your regional settings. A nice explanation is available <a href="https://superuser.com/a/606274">here</a>.</p><p>An easy fix is to open the csv file in the windows notepad and replacing all commas "," with a semicolon ";". [ctrl] + [h] opens the replace dialogue.</p><figure class="kg-card kg-image-card"><img src="https://tech.nicolonsky.ch/content/images/2020/04/image-3.png" class="kg-image"></figure><h3 id="excel-time">Excel time</h3><p>Now we're ready to work on our documentation. We will transpose (rotate) our csv so the rows become columns and vice versa. This improves the readability of our documentation. Furthermore we will create a new Excel file to use formatting (which is not supported for csv files).</p><ol><li>Copy the CSV data to the clipboard</li></ol><figure class="kg-card kg-image-card"><img src="https://tech.nicolonsky.ch/content/images/2020/04/Annotation-2020-04-20-121447.png" class="kg-image"></figure><p>2. Create a new excel workbook</p><p>3. Right click &amp; paste the csv data with the transpose option</p><figure class="kg-card kg-image-card"><img src="https://tech.nicolonsky.ch/content/images/2020/04/Annotation-2020-04-20-121559.png" class="kg-image"></figure><p>4. Expand the rows and columns and ensure text wrap is turned on</p><figure class="kg-card kg-image-card"><img src="https://tech.nicolonsky.ch/content/images/2020/04/image-4.png" class="kg-image"></figure><p>5. Have you ever heard about the <a href="https://support.office.com/en-us/article/Excel-specifications-and-limits-1672b34d-7043-467e-8e27-269d656771c3">max row height of 409 points in excel</a>? To display all the included directory roles I replaced the line breaks with commas with this <a href="https://www.gillmeister-software.com/online-tools/text/remove-line-breaks.aspx">online tool</a>.</p><p>6. A few mouse klicks and formatting steps later I ended up with this report (<a href="https://tech.nicolonsky.ch/content/images/slides/ConditionalAccessPolicies.pdf">click here to see the pdf version</a> &amp; <a href="https://tech.nicolonsky.ch/content/images/slides/ConditionalAccessPolicies.xlsx">here if you prefer to have the excel file</a>):</p><figure class="kg-card kg-image-card"><img src="https://tech.nicolonsky.ch/content/images/2020/04/ConditionalAccessPolicies-1.png" class="kg-image"></figure><p>Guess that's not too shabby? I really like the spreadsheet format because it provides an overview about all configured policies in one place. It might be a nice way to show your fellow teammates a current Conditional Access configuration.</p><p>Happy documenting and thank you for using the Modern Workplace Concierge. Do you want to support this project? It's open source and on <a href="https://github.com/nicolonsky/ModernWorkplaceConcierge">GitHub</a> - any kind of feedback and contribution is welcome.</p>