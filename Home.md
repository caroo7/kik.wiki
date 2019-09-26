KolkoIKrzyzyk.java

for(int i=0; i<3; i++){
            for(int j=0; j<3; j++){

                **if(i==2 && j == 2) {**
                    **a[i][j].stan = 2;**
                    **wyniki[i][j] = 2;**
                **}**

                a[i][j].addActionListener(new ElementsListener(a, wyniki, plansza));
                plansza.add(a[i][j]);
            }
        }



ElementsListener.java


if(koniec){
            for(int i=0; i<3; i++){
                for(int j=0; j<3; j++){
                    elemenst[i][j].stan=0;
                    ints[i][j]=0;
                }
            }
            plansza.repaint();
        }


        **// computer will try to win condition**
        **// ...**
        **if(ints[0][0] == 2 && ints[0][1] == 2) {**
            **elemenst[0][2].stan = 2;**
            **ints[0][2] = 2;**
        **} else if(ints[0][0] == 2 && ints[0][2] == 2) {**
            **elemenst[0][1].stan = 2;**
            **ints[0][1] = 2;**
        **}else if(ints[0][0] == 2 && ints[0][2] == 2) {**
            **elemenst[0][1].stan = 2;**
            **ints[0][1] = 2;**
        **}**


        **// try to block opposite player**


        **// try to go on corners (need to remember last player move)**


        **// go random if didn't change anything**


        Random rn = new Random();
