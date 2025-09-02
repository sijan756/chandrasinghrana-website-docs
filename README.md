# chandrasinghrana-website-docs
Files and Implementation of My Website
<H1>Steps To Host .com.np Website Using Github </H1> 
<ul style="list-style-type: square;">
  <li>First, we created a public repo "chandrasinghrana-website."</li>
  <li>
Then, in the local machine (in the Powshell- WSL), created a local directory <strong>chandrasinghrana-site </strong> with <mark>mkdir.</mark>
  </li>
  <li>
Inside the local directory <strong>chandrasinghrana-site </strong>, I created <mark>index.html</mark> file and a <mark>favicon.ico</mark> image.
  </li>
<li>
  The <mark>index.html</mark> file and a <mark>favicon.ico</mark> image were pushed into the GitHub repo with the following commands:
  <table border="1" style="margin-top: 10px; border-collapse: collapse;">
    <tr>
      <td>
        <mark>git init</mark><br>
        <mark>git add .</mark><br>
        <mark>git commit -m "Add portfolio website"</mark><br>
        <mark>git remote add origin https://github.com/my-github-username/repo-name</mark><br>
        <mark>git branch -M main</mark><br>
        <mark>git push -u origin main</mark>
      </td>
    </tr>
  </table>
</li>
</ul>
<h4>Enabling Hosting From Repo Branch and Adding Domain</h4>
<ul style="list-style-type: square;">
<li>
Went to the <strong>Settings</strong> of the Github repository where codes are placed, and navigated to the <strong>Pages</strong> section.
</li>
<li>
 Enabled Source → main branch → /root → Save
</li>
<li>In the <strong>Custom domain</strong> section, added my domain <strong>chandrasinghrana.com.np</strong>
</li>
</ul>
<h4>Tell GitHub about your custom domain</h4>
<ul style="list-style-type: square;">
<li>
   Created a file named <strong>CNAME </strong> in the root of local project directoroy (same folder as <mark>index.html</mark>). 
  </li>
  <li>
Inside the CNAME file, write exactly one line: <mark>chandrasinghrana.com.np</mark>
  </li>
  <li>
Save the file, then commit and push to GitHub:
 <table border="1" style="margin-top: 10px; border-collapse: collapse;">
    <tr>
      <td>
        <mark>git init</mark><br>
        <mark>git add . CNAME</mark><br>
        <mark>git commit -m "Add portfolio website"</mark><br>
        <mark>git remote add origin https://github.com/my-github-username/repo-name</mark><br>
        <mark>git branch -M main</mark><br>
        <mark>git push -u origin main</mark>
      </td>
    </tr>
  </table>
<strong>Note:</strong> Generally, Github creates the CNAME automatically.
    
  </li>
</ul>
<h4>Configure DNS (so your domain points to GitHub)</h4>
<ul style="list-style-type: square;">
<li>
Go to domain registrar (or Cloudflare) → DNS settings.
</li>
<li>
  Add CNAME records:
  <table border="1" cellpadding="8" cellspacing="0" style="border-collapse:collapse; font-family:Arial, sans-serif;">
  <caption style="caption-side:top; text-align:left; font-weight:bold; padding-bottom:6px;">
    DNS records for GitHub Pages
  </caption>
  <thead>
    <tr>
      <th>Type</th>
      <th>Name</th>
      <th>Target</th>
      <th>Proxy</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CNAME</td>
      <td>@</td>
      <td>YOUR-USERNAME.github.io</td>
      <td>DNS Only</td>
    </tr>
    <tr>
      <td>CNAME</td>
      <td>www</td>
      <td>YOUR-USERNAME.github.io</td>
      <td>DNS Only</td>
    </tr>
  </tbody>
</table>

</li>

  
</ul>
  

