# Setting Up Wiki for Public Repository

Since you're making the Aether repository public, you can now use GitHub Wikis!

## Steps to Complete

### Step 1: Make Repository Public

1. Go to: https://github.com/aminlahbib/Aether/settings
2. Scroll down to the **Danger Zone** section
3. Click **Change visibility**
4. Select **Make public**
5. Type the repository name to confirm
6. Click **I understand, change repository visibility**

### Step 2: Enable Wiki

1. Go to: https://github.com/aminlahbib/Aether/settings
2. Scroll to **Features** section
3. Make sure **Wikis** checkbox is **enabled** ✅
4. Click **Save** (if you made changes)

### Step 3: Initialize Wiki on GitHub

1. Go to: https://github.com/aminlahbib/Aether
2. Click on the **Wiki** tab
3. Click **Create the first page**
4. Create any temporary page (you'll replace it)
5. Click **Save Page**

This creates the `Aether.wiki` repository automatically!

### Step 4: Push Your Wiki Content

After creating the first page, push your wiki files:

```bash
cd /Users/amine/Developer/Aether/aether-monorepo.wiki

# Add the wiki remote
git remote add origin git@github.com:aminlahbib/Aether.wiki.git

# Push your wiki content (this will merge with the temporary page)
git push -u origin main
```

If you want to replace the temporary page completely:

```bash
# Force push to replace
git push -u origin main --force
```

## Verify

After pushing, verify your wiki:
- Visit: https://github.com/aminlahbib/Aether/wiki
- You should see all your wiki pages!

## Note

The remote has been removed from your local wiki directory. After making the repo public and initializing the wiki, add the remote back and push.

