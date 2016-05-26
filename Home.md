parallelism=$1 #Input number of threads from user

eval $someComplexLinuxCommand & #<-This ampersand Parallelizes the process

#Parallelize malicious conversation filter
NPROC=$(($NPROC+1))
if [ "$NPROC" -ge "$parallelism" ]; then
  echo "Waiting for $parallelism tshark processes to finish..."
  wait
  NPROC=0
fi #Done parallelism 