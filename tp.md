Question 1:
    mkdir ./tpLinux

Question 2:
    tree

Question 3:
    touch ./fic1.txt ./fic2.txt ./fichier.md ./image.jpg ./exos.md ./exoos.txt

Question 4:
    mkdir ./dosA
    cd ./dosA
    mkdir ./dosB ./dosC
    cd ../
    mkdir ./dosD
    tree

Question 5:
    cp ./fi* ./dosA
    cd ./dosA
    cp ./fi* ./dosB
    rm -r ./fi*
    cd ../
    rm -r ./fi*

Question 6:
    cp ./fi* ../ "on est dans dosB"
    rm -r ./fi*
    cd ../ "on arrive dans dosA"
    cp ./fi* ./dosC
    cp ./fi* ../
    cd ../ "on arrive dans tpLinux"
    cp ./fi* ./dosD
    rm -r ./fi*

Question 7:
    echo "bonjour tout le monde" > fic1.txt

Question 8:
    find ./***

Question 9:
    mv ./exoos.txt ./exos.txt

Question 10:
    chmod 754 ./supprimer.sh