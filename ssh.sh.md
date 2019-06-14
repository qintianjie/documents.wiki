#/bin/bash    
echo "start ...$#"    

if [[ $# < 1 ]]; then    
  echo "must input pub file name"    
  exit 1   
fi    

file_name=$1   
echo $file_name   
ssh-keygen -t rsa -f $file_name   
echo "IdentityFile ~/.ssh/$file_name" >> ~/.ssh/config    
chmod 600 ~/.ssh/config   


for i in `seq 0  4`   
do    
  # remote hostname are qtj@qtj0X   
  # make sure add to /etc/hosts first    
  ssh-copy-id -i $file_name.pub qtj@qtj0$i   
  chmod 600 ~/.ssh/authorized_keys   
  ssh qtj0$i  
done   