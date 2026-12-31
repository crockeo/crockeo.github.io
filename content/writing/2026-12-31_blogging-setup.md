+++
title = "Blogging Setup"
description = "how2blog.exe"
date = "2026-12-31"
draft = true
+++

# Intro

Hello from 2027.

In my [previous post](@/writing/2026-12-29_blogging-in-2027.md) I mentioned that my first post of the new year would be:

> - How to set up a blog.
> - How to make your blog RSS-friendly.
> - An opinionated guide on which RSS reader to use, and how to set it up.

Well! Here it is. We are doing a blog. Fair warning that I am a sicko who enjoys [Nix](https://nixos.org/). Some of this may not be applicable to you if you are not also a sicko. At a high level this blog works by:

- Writing posts in [Markdown](https://en.wikipedia.org/wiki/Markdown) using [Emacs](https://en.wikipedia.org/wiki/Emacs).
- Converting that Markdown into a website using [Zola](https://www.getzola.org/).
- Hosting it [GitHub Pages](https://docs.github.com/en/pages).
- Using my own domain (`crockeo.net`) with [some DNS config](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).
- Providing a feed [also with Zola](https://www.getzola.org/documentation/templates/feeds/).

And then I keep track of others' blogs by self-hosting [miniflux](https://miniflux.app/).

Before I start with any of that, though, I have to tell you a little bit about how I manage my devices with Nix, NixOS, and [nix-darwin](https://github.com/nix-darwin/nix-darwin).

# Managing my Devices

Nix is a cool and often frustrating piece of tech that lets you declare the configuration of your devices, rather than managing them statefully. I use it to manage every single computer I own.

I have a private GitHub repo named `home`, which contains a `flake.nix` that is the entrypoint of my Nix config for every single one of my hosts. Every host has an entry that looks like this:

```nix
{
  crockelith = nixpkgs.lib.nixosSystem {
    modules = [
      ./hosts/crockelith
      nix-minecraft.nixosModules.minecraft-servers
    ] ++ linux-modules;
    specialArgs = { inherit self; };
    system = "x86_64-linux";
  };
}
```

That is copied verbatim (whitespace adjusted) from my real `flake.nix` for my host (`crockelith`) which I'm writing this blog post on.

That `./hosts/crockelith` reference points to a file (`hosts/crockelith/default.nix`) which:

- Defines all of my device-level config.
- And sets up [home manager](https://github.com/nix-community/home-manager).

And then every single one of my devices shares the same home manager config.

# Writing With Emacs

I use [Emacs](https://www.gnu.org/software/emacs/) to edit my Markdown. I chose Emacs because:

- I wanted to have variable size fonts (which the other editors I tend to use, [Neovim](https://neovim.io) and [Mitos](https://mitos.computer), can't do).
- But I still wanted to have `vim`-ish keybinds.

I've also used [Obsidian](https://obsidian.md/) previously, which might be a better option for folks who don't have an unhealthy obsession with configuring software.

My Emacs config lives in the same `home` repo that contains all of my other configuration, under the path `modules/home/static/.emacs.d`. It is then hooked into my home manager setup by a module:

```nix
{ ... }:
{ config, pkgs, ... }:
{
  home.packages = [ pkgs.emacs ];

  home.file.".emacs.d".source =
    config.lib.file.mkOutOfStoreSymlink "${config.home.homeDirectory}/.home/modules/home/static/.emacs.d";
}
```

(NOTE: The double function at the top is because I didn't know about `specialArgs` until I made my own module calling system. I need to clean this up.)

For folks who don't speak Nix, that snippet just:

- Installs Emacs.
- Links my `.emacs.d` into my home directory, so that Emacs can find its config.

I link directly to the live copy in `home` so that I can edit it more easily, without having to do a `darwin-rebuild` or a `nixos-rebuild` every time I want to change a setting.

I'll just share my Emacs config here verbatim, in case it's useful to anyone else looking to set up a Markdown editor for themself.

<details>
<summary>Emacs config</summary>

Fair warning, this is about 50/50 hand-written vs. AI generated. I also have an [.emacs.d](https://github.com/crockeo/.emacs.d) repo, which is totally hand-authored, from ye olde days when I used Emacs as a daily driver. Feel free to check that out if you want more inspiration!

`early-init.el`:

```elisp
;;; early-init.el -*- lexical-binding: t; -*-

(setq frame-inhibit-implied-resize t
      menu-bar-mode nil
      package-enable-at-startup nil
      tool-bar-mode nil)
```

`init.el`:

```elisp
;;; init.el -*- lexical-binding: t; -*-

;;;;;;;;;;;;;;;;;;;
;; Bootstrapping ;;

;; Copied verbatim from the README.md in `straight.el` at
;; `3f727df3870d99e2a383a50393a3b1f9a76e86bc`.
(defvar bootstrap-version)
(let ((bootstrap-file
       (expand-file-name
        "straight/repos/straight.el/bootstrap.el"
        (or (bound-and-true-p straight-base-dir)
            user-emacs-directory)))
      (bootstrap-version 7))
  (unless (file-exists-p bootstrap-file)
    (with-current-buffer
        (url-retrieve-synchronously
         "https://raw.githubusercontent.com/radian-software/straight.el/develop/install.el"
         'silent 'inhibit-cookies)
      (goto-char (point-max))
      (eval-print-last-sexp)))
  (load bootstrap-file nil 'nomessage))

(straight-use-package 'use-package)

;;;;;;;;;;;;;;;;;;;
;; Global Config ;;
(setq ring-bell-function 'ignore)
(set-scroll-bar-mode nil)
(keymap-global-set "C-v" #'yank)
(keymap-set isearch-mode-map "C-v" #'isearch-yank-kill)
(keymap-set isearch-mode-map "s-v" #'isearch-yank-kill)

(let ((auto-save-directory (locate-user-emacs-file "auto-saves/"))
      (lock-directory (locate-user-emacs-file "locks/")))
  (make-directory auto-save-directory t)
  (make-directory lock-directory t)
  (setq auto-save-file-name-transforms `((".*" ,auto-save-directory t))
        backup-directory-alist `(("." . ,(locate-user-emacs-file "backups/")))
        lock-file-name-transforms `((".*" ,lock-directory t))))

;;;;;;;;;;;;;;
;; Packages ;;
(use-package catppuccin-theme
  :straight t
  :config
  (load-theme 'catppuccin :no-confirm)
  (setq catppuccin-flavor 'macchiato)
  (catppuccin-reload))

(use-package consult
  :straight t
  :defer t
  :config
  (setq consult-ripgrep-args
        (concat consult-ripgrep-args " --hidden --glob=!.git/")))

(use-package evil
  :straight t
  :init
  (setq evil-respect-visual-line-mode t
        evil-undo-system 'undo-redo)
  :config
  (evil-mode 1)
  (evil-set-leader '(normal visual) (kbd "SPC"))
  (evil-define-key 'insert 'global
    (kbd "C-a") #'back-to-indentation
    (kbd "C-e") #'end-of-line
    (kbd "C-f") #'evil-normal-state)
  (evil-define-key '(insert replace) 'global
    (kbd "C-v") #'yank)
  (dolist (map (list evil-command-line-map
                     evil-eval-map
                     evil-ex-completion-map
                     evil-ex-search-keymap))
    (define-key map (kbd "C-v") #'yank))
  (evil-define-key 'normal 'global
    (kbd "<leader>/") #'consult-ripgrep
    (kbd "<leader>b") #'consult-buffer
    (kbd "<leader>f") #'project-find-file
    (kbd "<leader>p") #'project-switch-project)
  (evil-define-key '(normal visual) 'global
    (kbd "C-a") #'evil-first-non-blank
    (kbd "C-e") #'evil-end-of-line)
  (evil-define-minor-mode-key 'insert 'visual-line-mode
    (kbd "C-a") #'evil-first-non-blank-of-visual-line
    (kbd "C-e") #'end-of-visual-line)
  (evil-define-minor-mode-key '(normal visual) 'visual-line-mode
    (kbd "C-a") #'evil-first-non-blank-of-visual-line
    (kbd "C-e") #'evil-end-of-visual-line)
  (evil-define-minor-mode-key 'motion 'visual-line-mode
    (kbd "<down>") #'evil-next-visual-line
    (kbd "<up>") #'evil-previous-visual-line))

(use-package markdown-ts-appear
  :straight t
  :hook (markdown-ts-mode . markdown-ts-appear-mode))

(use-package markdown-ts-mode
  :mode ("\\.md\\'" . markdown-ts-mode)
  :custom-face
  (markdown-ts-code-block-markup-hidden ((t (:inherit fixed-pitch :background "#1e2030" :extend t))))
  (markdown-ts-heading-1 ((t (:inherit font-lock-function-name-face :weight bold :height 1.6))))
  (markdown-ts-heading-2 ((t (:inherit font-lock-function-name-face :weight bold :height 1.4))))
  (markdown-ts-heading-3 ((t (:inherit font-lock-function-name-face :weight bold :height 1.25))))
  (markdown-ts-heading-4 ((t (:inherit font-lock-function-name-face :weight bold :height 1.15))))
  (markdown-ts-heading-5 ((t (:inherit font-lock-function-name-face :weight bold :height 1.05))))
  (markdown-ts-heading-6 ((t (:inherit font-lock-function-name-face :weight bold)))))

(use-package olivetti
  :straight t
  :hook ((markdown-ts-mode . olivetti-mode))
  :custom
  (olivetti-body-width 100)
  (olivetti-style 'fancy))

(use-package orderless
  :straight t
  :custom
  (completion-category-defaults nil)
  (completion-styles '(orderless basic))
  (completion-category-overrides '((file (styles basic partial-completion)))))

(use-package vertico
  :straight t
  :config
  (vertico-mode 1))
```
</details>

# Zola + GitHub Pages

I use [Zola](https://www.getzola.org/) and [GitHub Pages](https://docs.github.com/en/pages) to generate and host the blog, respectively. You can see how everything fits together in detail at my repo [crockeo.github.io](https://github.com/crockeo/crockeo.github.io).

There's no point repeating the reference documentation of each of them. Instead, some ✨ motivation ✨.

I chose Zola because it is simple, fast, and has all of the features I want.

- It is easy to install; I personally use a [flake.nix](https://github.com/crockeo/crockeo.github.io/blob/8eacbacced7d32e340521bb7bf5b5d61595338a5/flake.nix#L22-L27) to add `zola` to a dev shell, but you can install it from [every package manager](https://www.getzola.org/documentation/getting-started/installation/) in a single line.
  
- I use `zola serve` while writing to render my work into HTML on every save, which it typically does in ~200-250ms.
  
- And it can do awesome shit like [cross-linking](https://www.getzola.org/documentation/content/linking/), [tables of contents](https://www.getzola.org/documentation/content/table-of-contents/), and [syntax highlighting](https://www.getzola.org/documentation/content/syntax-highlighting/) (all of which I've used in this one post).

I use GitHub Pages because it's free, lets me do GitOps, and means I don't have to expose a public service to the internet.

- Free here just means "gratis," not "libre." See this [helpful Wikipedia article](https://en.wikipedia.org/wiki/Wikipedia:Gratis_versus_libre). Since the underlying data of the blog is portable (just a bunch of Markdown, plus a dual-licensed EUPL + MIT CLI tool), I'm not too worried. I can just move to another platform if GitHub stops giving away Pages.
  
- "Lets me do GitOps" = I have a [GitHub workflow](https://github.com/crockeo/crockeo.github.io/blob/8eacbacced7d32e340521bb7bf5b5d61595338a5/.github/workflows/publish.yml) that turns my site configuration from a bunch of templates + markdown into HTML. Every time I push to `master` this workflow runs, and then in ~2min, my changes are live.

- And finally, holy shit! It has never been scarier to punch a hole through your network, even to serve public files. 2026 has felt like an [eternal september](https://en.wikipedia.org/wiki/Eternal_September) of vulnerability discovery. I love my wife, my friends, and my dog too much to let strangers into my LAN. I don't want to spend my weekends patching! I will happily let daddy Microsoft host my static web page for me, so I don't have to think about my `nginx` version.

# Domains and DNS

By default GitHub Pages will be published to a URL like `https://<username>.github.io`. But you're reading this blog at `https://crockeo.net`. Very curious 🤨

You can do this by [following GitHub's documentation](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site), but tl;dr:

- You set a custom domain on your GH repo.
- You create some `A` and `AAAA` records on your DNS provider.
- ???
- Profit!

The theme of this blogpost is, of course, that I love to declare my configuration even when clicking is faster and easier. Instead of telling you how to click things, I'm going to tell you how I wrote a bunch of Terraform.

Inside of my `home` repo there is a secret second entrypoint: `infra`. I configure all of my everything-that-Nix-can't-manage here which is, at time of writing, [Cloudflare](https://search.opentofu.org/provider/cloudflare/cloudflare/latest) and [Vultr](https://search.opentofu.org/provider/vultr/vultr/latest), which I run with [OpenTofu](https://opentofu.org/).

Using the Cloudflare Terraform provider, I set up DNS entries for my root `crockeo.net` domain according to GitHub's documentation:

```terraform
module "github_dns" {
  source = "./dns_group"

  zone_id = local.cloudflare_zone_id
  root_domain = local.cloudflare_domain_name
  ipv4_addresses = {
    # These are the special IP addresses they tell you to use in their documentation!
    pages_1 = "185.199.108.153"
    pages_2 = "185.199.109.153"
    pages_3 = "185.199.110.153"
    pages_4 = "185.199.111.153"
  }
  ipv6_addresses = {
    # And of course, IPv6 🙂‍↕️
    pages_1 = "2606:50c0:8000::153"
    pages_2 = "2606:50c0:8001::153"
    pages_3 = "2606:50c0:8002::153"
    pages_4 = "2606:50c0:8003::153"
  }
}
```

This calls a Terraform module I created to help manage Cloudflare's Terraform provider. Cloudflare's [dns_record](https://search.opentofu.org/provider/cloudflare/cloudflare/v5.28.0/docs/resources/dns_record) resource can only manage a single entry at a time. `dns_group` just lets you pass in a bunch of addresses at once, and then it makes each of the entries for you. The relevant parts are...

Building a stable mapping, so edits don't delete DNS entries:

```terraform
locals {
  domains = (
    var.subdomains == null
    ? toset([var.root_domain])
    : toset([for subdomain in var.subdomains : "${subdomain}.${var.root_domain}"])
  )
  ipv4_records = merge([
    for domain in local.domains : {
      for key, address in var.ipv4_addresses :
      "${domain}-${key}" => { name = domain, content = address }
    }
  ]...)
}
```

And then that data to create the actual record resources:

```terraform
resource "cloudflare_dns_record" "ipv4_entries" {
  for_each = local.ipv4_records

  content = each.value.content
  name = each.value.name
  proxied = false
  ttl = 14400
  type = "A"
  zone_id = var.zone_id
}
```

By "stable mapping" I mean the fact that `ipv4_records` is a mapping from a stable identifier (the domain name and the mapping name, like `pages_1`) to the IP address. In Terraform, `for_each` is keyed off of the key in a key/value mapping. Deriving the key from something unstable (like the index of an element) is a realllllly good way to accidentally delete and recreate your DNS entries. That doesn't matter for my website (oh no! you can't read my shitty blog for 10s!), but it matters if you're configuring a production system.

Anyways, when all of this is configured (...and you've clicked the right boxes on GitHub) you can go to `https://crockeo.net` and it will point to the content of `https://crockeo.github.io`. Note that the latter URL will now actually just redirect to `https://crockeo.net` because of the config in the GitHub repo.

It strikes me while writing this post that you can actually also [manage your GitHub Pages config through Terraform](https://search.opentofu.org/provider/integrations/github/latest/docs/resources/repository_pages), which I may set up at some point.

# Miniflux + Self-Hosting

If you've gotten this far, you're probably wondering:

- "Is Cerek ok?"
- And "why does he insist on all of this declarative crap?"

And you know what? That's so fair! Up until this point I've shown you mostly cases where ClickOps would be faster than GitOps.

I decided I would use [Miniflux](https://miniflux.app/) before I started writing this blog post, but I haven't set it up yet. I'm going to do so now.

First, I say I want to have `miniflux` on my NAS (my normal server is having RAM problems).

```diff
diff --git a/hosts/crockedisk/default.nix b/hosts/crockedisk/default.nix
index b22162f0..5651a3b1 100644
--- a/hosts/crockedisk/default.nix
+++ b/hosts/crockedisk/default.nix
@@ -129,6 +129,7 @@
   };
 
   services = {
+    miniflux.enable = true;
     zfs.autoScrub.enable = true;
   };
 ```

Second, I deploy it:

```shell
just deploy-crockedisk
```

And now I can use Miniflux! 🎉

Compare that to their [official installation docs](https://miniflux.app/docs/installation.html). Let's say I'm self-hosting on Debian, which I would be doing if I weren't running NixOS. I would have to:

- SSH into the computer I want to run it on.
- Manually add the Miniflux apt repository to my sources list.
- Install `miniflux`.
- Write a `miniflux` configuration file.
- Install and configure a Postgres database.
- Manually run `miniflux` database migrations and create an admin user.

And then write all of this down, so that the next time I think about managing `miniflux` 8mo from now, I don't forget how I've done it.

This is already nice when it comes to configuring a single service on a single device, but I cannot overstate how useful Nix has been in enabling me to self-host. Like I said above, I don't want to spend my weekends patching! I have a real life dog! I don't need to [make my servers pets too](https://devops.stackexchange.com/questions/653/what-is-the-definition-of-cattle-not-pets). Sure it's a little frustrating if a server actually goes down, but I can just reimage it with the exact same configuration. No harm no foul!
