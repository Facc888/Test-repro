# Test-repro
repro
reprp test
for i in {1..100}; do
  echo "Изменение $i" >> commits.txt
  git add commits.txt
  git commit -m "Commit number $i"
done
git push
