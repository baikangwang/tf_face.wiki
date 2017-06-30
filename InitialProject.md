# Initial Machine

## clone codes from github

```bash
~$ git clone https://github.com/wwoo/tf_face.git
```

## Install libs

```bash
~$ cd ~/tf_face/tf/face_extract
~$ sudo pip install -r requirements.txt
~$ cd ~/tf_face/tf/web
~$ sudo pip install -t lib -r requirements.txt
~$ cd ~/tf_face/tf/web_cloudml
~$ sudo pip install -r requirements.txt
```

## Download data list

```bash
~$ curl http://www.cs.columbia.edu/CAVE/databases/pubfig/download/eval_urls.txt > ~/tf_face/tf/face_extract/eval_urls.txt
```

## Create IAM Service Accout key

```bash
~$ gcloud iam service-accounts keys create \
~$ ~/tf_face/tf/face_extract/vapi-acct.json \
--iam-account 1054409928217-compute@developer.gserviceaccount.com

~$ copy ~/tf_face/tf/face_extract/vapi-acct.json ~/tf_face/tf/web/resources/vapi-acct.json
```

## Convert CRLF to LF(options)

```bash
~$ cd ~/tf_face/tf/face_extract
~/tf_face/tf/face_extract$ find . -type f -print0 | xargs -0 dos2unix
~/tf_face/tf/face_extract$ cd ~/tf_face/tf/web
~/tf_face/tf/web$ find . -type f -print0 | xargs -0 dos2unix
```