```
$ ssh-keygen -C "andold@naver.com"
$ ssh-keygen -t rsa -b 4096 -C "andold@naver.com"
Generating public/private rsa key pair.
Enter file in which to save the key (/home/{계정 ID}/.ssh/id_rsa): /home/{계정 ID}/.ssh/test_rsa

$ ssh-add ~/.ssh/github_outofcoding_rsa

$ vi ~/.ssh/config

# First
Host outofcoding.github.com
    HostName github.com
    User git
    Port 22
    IdentityFile ~/.ssh/github_outofcoding_rsa

# Host {계정별로 사용할 host 이름}
#        HostName github.com
#        User {github 계정}
#        IdentityFile {github 계정에 대한 ssh key 파일 위치}

Host github.com-helper
        HostName github.com-helper
        User andold
        IdentityFile ~/.ssh/github_helper
$ ssh -T git@github.com-helper
$ git clone git@github.com-helper:andold/household-helper.git
```

- cf) https://blog.naver.com/pjt3591oo/222829633043
