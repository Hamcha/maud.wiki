## Config related
- Passwords for admin.conf are basic SHA256. `echo -n YOUR_PASSWORD | sha256sum` should suffice

## Dev related
- `grunt watch` is your best friend
- `git config --global core.autocrlf true` on Windows  
  `git config --global core.autocrlf input` everywhere else