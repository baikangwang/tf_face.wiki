# Initial Machine

## clone codes from github

```bash
~$ git clone https://github.com/baikangwang/tf_face.git
```

## Install libs

```bash
~$ cd ~/tf_face/tf/face_extract
~$ sudo pip install -r requirements.txt
~$ cd ~/tf_face/tf/web
~$ pip install -t lib -r requirements.txt
```

## Convert CRLF to LF(options)

```bash
~$ cd ~/tf_face/tf/face_extract
~/tf_face/tf/face_extract$ find . -type f -print0 | xargs -0 dos2unix
~/tf_face/tf/face_extract$ cd ~/tf_face/tf/web
~/tf_face/tf/web$ find . -type f -print0 | xargs -0 dos2unix
```