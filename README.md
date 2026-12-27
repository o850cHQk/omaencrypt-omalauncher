# omaencrypt

An [omalauncher](https://github.com/SimonSchubert/omalauncher) app that encrypts text with
[age](https://age-encryption.org) to a public key you keep in an address book — and puts the
armored ciphertext on the clipboard, ready to paste into a chat, a mail or a note.

Encrypt-only, on purpose: the private key never has to be on the phone.

![preview](preview.png)

## What it does

- Keeps an address book of recipients — a name and a public key each — that survives restarts.
- Takes plain text, encrypts it to the recipient you tapped with `age -a -r`, and copies the
  `-----BEGIN AGE ENCRYPTED FILE-----` block to the clipboard with one tap.
- Accepts age recipients (`age1…`, including age 1.4's post-quantum `age1pq1…` ones) and SSH
  public keys (`ssh-ed25519`, `ssh-rsa`, `sk-ssh-…`) — whatever `age -r` takes.
- Stores the key itself as the picked recipient, so renaming an entry in the book does not break
  the next encryption; a key already in the book is refused, and anything that is not an age or
  SSH public key is refused with a word about why.
- Keeps age's own messages *out* of the ciphertext: `age`'s stderr goes to its own file
  (`~/.cache/omaencrypt.err`) and is shown underneath the block as a footnote. Merging the two
  would corrupt the armor and make it undecryptable.
- Nothing else: no network, no account, no token, no file written on your behalf. The address book
  lives in the launcher's own `persist` store.

## What you need

- omalauncher with OWL **29** (the level `Input`'s `font` needs — the monospaced fields). The file
  says so itself: `meta { owl: 29 }`.
- The `age` command in the phone's Linux. The file declares it
  (`requires { pacman: ["age"] }`), so the launcher tells you if it is missing:

  ```sh
  pacman -S --needed age      # as root on the phone, or: sudo pacman -S age / yay -S age
  age --version
  ```

## Installing

Copy `omaencrypt.owl` into `~/.config/omalauncher/widgets/` (on Omarchy, import it with the
widgets app), then open **omaencrypt** in the app drawer. It appears in the drawer about a second
after the file is saved; nothing needs restarting.

Either download it straight to where it belongs:

```sh
curl -fLo ~/.config/omalauncher/widgets/omaencrypt.owl \
  https://raw.githubusercontent.com/o850cHQk/omaencrypt-omalauncher/main/omaencrypt.owl
```

or clone and copy it:

```sh
git clone https://github.com/o850cHQk/omaencrypt-omalauncher
cp omaencrypt-omalauncher/omaencrypt.owl ~/.config/omalauncher/widgets/
```

To check the copy you placed yourself:

```sh
owl-check ~/.config/omalauncher/widgets/omaencrypt.owl
```

`owl-check` prints the compile errors or problems it found, and the path of a preview PNG.

## Using it

1. Tap **+ add**, type a name (`laptop`) and paste that machine's public key
   (`age1…` or `ssh-ed25519 AAAA…`), then **add to address book**. The new key becomes the
   recipient.
2. Tap an entry to pick it — the one being encrypted to is highlighted.
3. Type or paste the text, tap **encrypt**.
4. Tap the ciphertext block (or **copy**) to put the whole armored block on the clipboard.

`✕` removes an entry from the book; `clear` empties the text and the last result.

## Reading it back

The ciphertext is only readable by whoever holds the matching private key, off the phone — the app
never decrypts:

```sh
# an age key pair made with age-keygen
age -d -i key.txt < ciphertext.txt

# an SSH key
age -d -i ~/.ssh/id_ed25519 < ciphertext.txt
```

Paste the `-----BEGIN AGE ENCRYPTED FILE-----` … `-----END AGE ENCRYPTED FILE-----` block exactly as
copied; the `age:` warning lines the app shows as a footnote are not part of it and must not be
pasted along with it.

## What it reads and sends

| Direction | What |
|---|---|
| runs | `age -a -r <recipient>` in the phone's Linux, with the text piped in on stdin |
| writes | `~/.cache/omaencrypt.err` — only `age`'s stderr, so it can be shown apart from the ciphertext |
| network | nothing at all: no request, no URL, no token, no server |
| phone data | nothing: no location, no calendar, no contacts, no notifications, no files |

The address book and the chosen recipient are `persist` states, i.e. part of the launcher's own
state for this file. Because that state (and any `secret`) is keyed by the file's **name**, renaming
`omaencrypt.owl` gives a fresh copy with an empty address book.

## Notes and limits

- **Encrypting only.** There is no decrypt view, no note storage and no key generation; make the key
  pair where the plaintext will be read (`age-keygen -o key.txt`), and put the phone on the
  encrypting side.
- **The clipboard is the only output** — nothing is written to a file, so a long ciphertext pasted
  into a chat stays whole but is not saved anywhere else.
- **age 1.4 warns about classic keys.** With an `ssh-…` or classic X25519 recipient, `age` prints
  *"the encrypted file could be decrypted by a future quantum computer"*. The app shows that under
  the block rather than hiding it. age 1.4's own default key pairs (`age1pq1…`, made by
  `age-keygen` without `-pq=false`) do not trigger it.
- The text field grows to five lines and then scrolls inside itself; it is plain text, not Markdown.

## License

MIT — see [LICENSE](LICENSE).
