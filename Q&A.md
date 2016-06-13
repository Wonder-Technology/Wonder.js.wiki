# Q:RPC failed when git clone
git clone https://github.com/yyc-git/Wonder.js.git

...
remote: Compressing objects: 100% (104/104), done.

error: RPC failed; result=56, HTTP code = 200| 20.00 KiB/s

fatal: The remote end hung up unexpectedlfy

fatal: early EOF

fatal: index-pack failed

## A: The reason is that the default value of posBuffer of curl too small.

solution:

run this command in your client side:

git config --global http.postBuffer 524288000

you can [read more reference](http://stackoverflow.com/questions/17683295/git-bash-error-rpc-failed-result-18-htp-code-200b-1kib-s).
