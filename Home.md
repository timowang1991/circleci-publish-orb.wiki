Welcome to the circleci-publish-orb wiki!

# Useful Commands
```
 1093  circleci namespace create timowang1991 github timowang1991
 1095  circleci orb create timowang1991/eks-build-deploy --private
 1099  circleci orb validate aws-eks.yml

 1299  circleci orb publish aws-eks.yml timowang1991/eks-build-deploy@dev:first
 1301  circleci orb list --private timowang1991
 1303  circleci orb publish promote timowang1991/eks-build-deploy@dev:first patch
```