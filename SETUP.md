# How to make your signup page work (about 10 minutes)

## 1. Get your free key (this is what sends submissions to your email)
1. Go to https://web3forms.com
2. Type the email address where you want signups to arrive and click **Create Access Key**.
3. Check that inbox. You'll get an email with a long code (your "access key").

## 2. Put the key in the page
1. Open `index.html` in Notepad (right-click the file, then **Open with**, then **Notepad**).
2. Find `YOUR_ACCESS_KEY_HERE` and replace it with your key. Keep the quotes around it.
3. Save.

## 3. Test it on your computer
Double-click `index.html`. It opens in your browser. Fill in the form and press **Sign me up**.
Within a minute or so, the submission should land in your inbox (check spam the first time).

## 4. Put it online so anyone can use it (free)
Easiest option, GitHub Pages:
1. On github.com, click **+** (top right), then **New repository**. Name it e.g. `signup`, choose **Public**, click **Create repository**.
2. Click **uploading an existing file**, drag in `index.html`, click **Commit changes**.
3. Go to **Settings**, then **Pages**. Under "Branch" choose **main** and click **Save**.
4. After a minute or two your site is live at `https://YOUR-GITHUB-NAME.github.io/signup/`.

Note: the access key is visible in the page's code. That's normal and safe for Web3Forms; it can only send messages to you.
