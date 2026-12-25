# tmate-r

Debug R problems on GitHub Actions via [upterm](https://github.com/owenthereal/action-upterm).

Add your SSH public key to your GitHub account, then trigger the Debug workflow
with `gh workflow run debug.yaml`. Connect using the SSH command in the live job
log. The session ends when you exit, or after the step times out.
